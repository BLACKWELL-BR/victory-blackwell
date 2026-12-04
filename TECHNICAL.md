# Blackwell-0.0.1 — Documentação técnica

**Revisão documental: 04/12/2026 | Estado: experimental**

Esta documentação sintetiza os relatórios de desenvolvimento local fornecidos. Não substitui a revisão do código, contratos das APIs reais ou auditoria dos CSVs. Os caminhos locais abaixo são referências relatadas, não arquivos contidos neste pacote.

## 1. Arquitetura e fronteiras

```mermaid
flowchart LR
    UI[Launcher planejado] -.-> APP[Demonstrador D3D12 P3/P4]
    APP --> BIMM[BIMM 7d55820]
    APP --> BPM[BPM 135a408]
    BIMM --> MEM[Heaps / regiões / leases]
    BPM --> PSO[Identidade / cache / compilação]
    MEM --> Q[Graphics / Compute / Copy]
    PSO --> Q
    Q --> F[Fences e retirement]
    Q --> R[Readback e validação CPU]
    F --> MEM
```

O demonstrador integra bibliotecas independentes, não um runtime de compatibilidade completo. O diagrama descreve responsabilidades, não nomes de classes ou assinaturas de APIs confirmados no fonte.

## 2. BIMM — Blackwell Intelligent Memory Manager

| Responsabilidade | Contrato de projeto | Estado |
|---|---|---|
| Pool de heaps | Alinhamento, capacidade, fragmentação e contabilidade de recursos vivos | Laboratório validado |
| Retirement | Aposentar somente após conclusão de todos os consumidores e fences relevantes | Testado em três filas |
| Handles e leases | Rejeitar geração obsoleta; preservar leitores ativos | Testado |
| Dirty regions | Preservar cobertura e coerência de regiões modificadas | Opção experimental |
| Deduplicação | Identidade exata e fonte imutável; sem compartilhamento inseguro | Opção experimental |
| Retenção | Teto configurável e trade-off entre backing ocioso e custo de recriação | Não há política universal aprovada |
| Residência | Orçamentos DXGI local/não local e proteção de pressão | Política experimental |
| Catálogo Shadow | Cobertura, desalinhamento, invalidação e leitores | Protótipo separado |

A RTX 5060 confirmou suporte a GPU Upload Heaps e ReBAR no relatório P1. Compare UPLOAD, DEFAULT com staging, GPU_UPLOAD e CUSTOM segundo padrão de acesso; suporte não implica vantagem universal. ReBAR amplia a janela de acesso CPU à memória da GPU, mas não cria UMA. A memória reservada, comprometida, residente e viva deve ser contabilizada separadamente. Um handle lógico deduplicado não significa necessariamente redução de heaps físicos.

A política agressiva de liberação pode aumentar recriações e latência. Na P1.3 a reabertura esparsa grande passou de 1,87 a 2,74 ms entre P1 e P1.2; 0,61 ms foram atribuídos a criação física adicional. Na P1.4, retenção de 8 MiB versus 32 MiB no WARP adicionou três recriações e 1,38 ms de P50. O braço E24 apresentou regressões frias de 8,18% e 12,80%; não foi aprovado para runtime.

## 3. BPM — Blackwell Pipeline Manager

| Responsabilidade | Contrato de projeto | Estado |
|---|---|---|
| Identidade de PSO | Comparação completa dos elementos semanticamente relevantes; hash não basta | Consolidado no laboratório |
| Single-flight | Uma criação por chave válida em voo; falhas compartilhadas e retry controlado | Consolidado |
| Fast Path | Aquisição de pipeline pronto sem perder lifetime, identidade ou invalidação | Consolidado |
| Broker | Capacidade fixa, FIFO ou prioridade ponderada | Consolidado |
| Cache persistente | Local, opcional, versionado e invalidado quando incompatível | Opcional |
| Prewarming | Opt-in por perfil, respeitando orçamento | Opcional |
| Scheduler adaptativo | Política de workers variável | Excluído da API consolidada |
| Shader vetorizado | Cargas vetorizadas no shader de laboratório, com equivalência byte a byte | Padrão no demonstrador de teste conforme relato |

### Segurança e invalidação

A P2.2 identificou o custo de consulta nativa de remoção do dispositivo no caminho aquecido. Não se deve tratar uma fence como substituição universal da verificação de estado do dispositivo. A invalidação deve considerar geração, falha durante ociosidade e concorrência, sem publicar recursos obsoletos. Preserve referências de consumidores ativos e mantenha os caminhos de falha explícitos. Remoção/recriação controlada foi validada em WARP, não na GPU física.

O cache persistente passou em corrupção, incompatibilidade, escrita atômica e recuperação de temporário; a reidratação foi mais lenta que recriação em 11/12 configurações P2.2 (limiar de 3%). Não force blobs incompatíveis. Pré-compilação pode deslocar trabalho para fora do caminho crítico e ainda aumentar o total de criações.

### Wave32 e Wave64

A sonda P2.4 verificou operações em grupos lógicos de 64 lanes contra CPU em RTX 5060 Wave32 e WARP com quatro lanes. O DXIL Wave64 foi compilado, mas não executado nos backends disponíveis. Não há prova de equivalência com Wave64 nativa nem com shaders de aplicações externas. A pressão de registradores físicos da P2.5 não foi medida.

## 4. Integração P3/P4

O demonstrador Release integra BIMM e BPM, reutiliza descritores e pares allocator/list e agrupa submissões Compute e Copy. O shader está embutido no executável. Não extrapolar esses resultados para aplicações externas.

| Métrica P3, WARP | Referência | Integrada |
|---|---:|---:|
| P50 frametime | 3,243 ms | 1,214 ms |
| P50 preparação/submissão CPU | 1,780 ms | 0,254 ms |
| Criações de PSO por rodada | 64 | 1 |
| Submissões por rodada | 128 | 33 |
| Uso local reportado DXGI | 5,25 MiB | 17,81 MiB |
| Commit privado máximo | ~26 MiB | ~26 MiB |

48 pares de frames conferidos byte a byte com CPU. WARP é um backend de software; seus orçamentos e tempos não equivalem a VRAM e desempenho físicos da RTX. O commit P4 `39daa80` registrou build com SHA-256 igual ao da P3 conforme relato, mas a admissão interrompeu a execução física antes do primeiro frame (0,98 GiB RAM disponível). Não há benchmark físico integrado nem soak concluído.

## 5. Launcher V1 — especificação, não implementação confirmada

Interface desktop leve em português, com identidade visual preta/grafite e verde. Rust/egui é preferência proposta, não dependência confirmada.

| Página | Escopo funcional planejado |
|---|---|
| Início | Seleção de demonstradores autorizados, iniciar/parar, versão e status |
| Configurações | Perfis e opções realmente suportadas pelo backend |
| BIMM / BPM | Heaps, orçamento, cache, workers e demais controles expostos por APIs reais |
| Controles | Entrada quando suportada pela aplicação |
| Requisitos | Hardware, driver, capacidades D3D12, RAM disponível |
| Ferramentas | Executar validações existentes, exportar diagnósticos, limpar caches próprios com confirmação |
| Monitoramento / Logs | Métricas reais, saída em tempo real, histórico de benchmarks |
| Novidades / Sobre | Changelog local, versão, créditos |

Critérios: detecção de capacidades efetivas; configuração persistente; restauração de padrões; execução/encerramento seguro; erro de admissão explicado; nenhuma opção decorativa ou métrica inventada. Desabilitar recursos não implementados (incluindo DLSS, FG ou RT quando ausentes). Manter proteção de memória obrigatória. Não afirmar que o launcher amplia compatibilidade do backend.

## 6. Referências e reprodução local

| Fase | Relatório local relativo à raiz | Script relatado |
|---|---|---|
| P1 | `docs/BIMM-P1-RESULTS.md` | `scripts/run.ps1` |
| P1.2 | `docs/BIMM-P1.2-RESULTS.md` | `scripts/run-p1.2.ps1` |
| P1.3 | `docs/BIMM-P1.3-RESULTS.md` | `scripts/run-p1.3.ps1` |
| P1.4 | `docs/BIMM-CONSOLIDATED-V1.md`, `docs/BIMM-API.md` | `scripts/run-p1.4.ps1` |
| P2.1 | `docs/BLACKWELL-P2.1-RESULTS.md`, `docs/PIPELINE-MANAGER-API.md` | `scripts/run-p2.1.ps1` |
| P2.2 | `docs/BLACKWELL-P2.2-RESULTS.md`, `docs/PIPELINE-CACHE-API.md` | `scripts/run-p2.2.ps1` |
| P2.3 | `docs/BLACKWELL-P2.3-RESULTS.md`, `docs/COMPUTE-SCHEDULER-API.md`, `docs/LOCK-DEPENDENCY-GRAPH.md` | `scripts/run-p2.3.ps1` |
| P2.4–P2.6 | Sondas e testes direcionados | `scripts/run-p2.4.ps1` a `scripts/run-p2.6.ps1` |
| P3 | `results/p3/summary.csv` | `scripts/run-p3.ps1` |
| P4 | `results/p4/tests.log` | `scripts/run-p4.ps1` |

Build relatada: `build/p4/Release/blackwell-demo.exe`. As medições detalhadas ficam em `results/` no checkout local. Não foram anexadas a esta atualização. Antes de redistribuir, revisar direitos, licenças e dados sensíveis.

### Protocolo de validação prioritário

1. Salvar trabalhos, fechar aplicações pesadas e verificar RAM disponível; manter a admissão original.
2. Reutilizar o script P4, sem recompilar componentes desnecessariamente. Registrar commit, SHA-256 efetivo, hardware, driver e backend.
3. Comparar referência e integrada na RTX 5060 com entradas equivalentes; conferir saídas, P50/P95/P99, CPU/GPU, RAM, DXGI local/não local e retenção. Não misturar cache frio/aquecido nem resultados WARP/RTX.
4. Se a admissão permitir, executar soak de 15 minutos e registrar tempo efetivamente concluído. Interromper com segurança em caso de pressão; marcar amostras incompletas separadamente.
5. Somente após resultados físicos, revisar regressões e decidir a promoção seletiva. Reservar validação extensa para a candidata final; reaproveitar scripts e testes existentes.

## 7. Limitações e critérios de lançamento

- Pressão física sustentada e soak de P1.4 não concluídos; P4 bloqueada na admissão.
- Wave64 nativa e recuperação física do dispositivo não demonstradas.
- Integração em runtime de compatibilidade e integridade gráfica em execução real autorizada pendentes.
- Não há prova de redução total de memória de 25–40%, 30 FPS nativos ou 60 FPS com FG 2×. Esses valores são objetivos experimentais.
- Não há release público confirmado. Uma build Release não equivale a versão estável.
- Toda promoção exige equivalência, lifetime seguro, ausência de regressões relevantes ou justificativa quantitativa e reprodução documentada.
- Preservar watchdog, TDR, diagnósticos, mecanismos de proteção e autorização de redistribuição. Não alterar executáveis proprietários nem mascarar trabalho necessário para melhorar números.

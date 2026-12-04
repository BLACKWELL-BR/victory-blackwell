# VIctory Blackwell Optimized

**Blackwell-0.0.1 — pesquisa experimental em eficiência de memória, shaders e submissão Direct3D 12 no Windows.**

![Status](https://img.shields.io/badge/status-experimental-orange) ![API](https://img.shields.io/badge/API-Direct3D%2012-blue) ![GPU](https://img.shields.io/badge/alvo-RTX%205060%208GB-76b900) ![RAM](https://img.shields.io/badge/RAM-16GB-555555)

> Atualizado em 04/12/2026. BIMM e BPM foram consolidados como bibliotecas experimentais e integrados a um demonstrador independente. A validação física da build integrada está bloqueada pela RAM disponível. Não existe lançamento estável nem desempenho de gameplay comprovado.

## Visão geral

O projeto investiga gerenciamento de memória para GPUs dedicadas, redução de trabalho redundante na compilação de pipelines e diminuição do custo de submissão D3D12, preservando a integridade dos resultados. O desenvolvimento usa workloads próprios e autorizados, testes comparativos e promoção seletiva de alterações.

```mermaid
flowchart TD
    L[Blackwell Launcher — planejado] -.-> D[Demonstrador D3D12]
    D --> M[BIMM — memória]
    D --> P[BPM — pipelines]
    M --> Q[Heaps e retirement por fences]
    P --> C[Single-flight e Fast Path]
    Q --> G[Graphics / Compute / Copy]
    C --> G
    G --> T[Telemetria e validação]
```

## Hardware de referência

| Componente | Ambiente |
|---|---|
| GPU | NVIDIA GeForce RTX 5060, 8 GB GDDR7 |
| CPU | AMD Ryzen 7 5700X, 8 núcleos / 16 threads |
| RAM | 16 GB DDR4 3600 MHz |
| Placa-mãe | Gigabyte B550M AORUS ELITE |
| Sistema | Windows 11, D3D12 |
| Resizable BAR / GPU Upload Heaps | Confirmados nos testes P1 relatados |
| Backend de referência por software | WARP |

## Estado do desenvolvimento

| Fase | Referência local | Estado |
|---|---|---|
| P1 — BIMM Consolidated V1 | `7d55820` | Biblioteca experimental; não promovida ao runtime |
| P2 — BPM Consolidated V1 | `135a408` | Integração da biblioteca testada na RTX 5060 |
| P3 — Integração D3D12 | `232e83e` | Demonstrador validado no WARP |
| P4 — Validação física | `39daa80` | Release compilada; execução física bloqueada na admissão |
| P5 — Launcher | — | Especificação definida; implementação não confirmada |
| P6 — Integração em runtime autorizado | — | Pendente |
| P7 — Estabilidade e lançamento | — | Pendente |

Os hashes são referências locais relatadas. Não implicam disponibilidade no repositório público. A build P4 foi relatada como idêntica à P3 em SHA-256; o hash completo não foi fornecido.

## Resultados selecionados

| Experimento | Referência → candidata | Resultado |
|---|---|---|
| P1, RTX 5060, DEFAULT + staging, lote de 16 buffers | 29,30 → 7,55 ms P50 | −74,2% |
| P1.3, RTX 5060, cópia esparsa grande aquecida | 1,56 → 0,88 ms P50 | −43,6% |
| P1.4, WARP, publicação de regiões esparsas | 3 MiB → 3 KiB | −99,90% no volume publicado |
| P2.1, PSOs a frio | 445 → 245 criações | −44,9% |
| P2.2, RTX 5060, 16 solicitantes, uma chave aquecida | 464,5 → 1,2 µs P50 | −99,74% |
| P2.5, RTX 5060, shader vetorizado | 257 / 4.096 grupos | −31,9% / −22,3% de latência mediana |
| P3, WARP, frametime | 3,243 → 1,214 ms P50 | −62,6% |
| P3, WARP, preparação e submissão CPU | 1,780 → 0,254 ms P50 | −85,7% |
| P3, WARP, criações PSO por rodada | 64 → 1 | −98,4% |
| P3, WARP, submissões por rodada | 128 → 33 | −74,2% |

Os valores são resultados de testes locais relatados, não auditados independentemente nesta atualização. São específicos de cada workload e backend; não se somam e não equivalem a ganhos de FPS ou economia total de RAM/VRAM. No P3, o uso local DXGI no WARP aumentou de 5,25 para 17,81 MiB devido à retenção do pool; o commit privado máximo ficou próximo de 26 MiB nos dois modos.

## Componentes

- **BIMM:** reutilização de heaps, contabilidade de alocações, fragmentação, retirement por três fences, cópia parcial e deduplicação exata de fontes imutáveis (opcionais). Retenção configurável; catálogo Shadow, retenção adaptativa e recuperação completa permanecem experimentais.
- **BPM:** single-flight, identidade completa, Fast Path, broker fixo FIFO/prioridade ponderada e shader vetorizado. Cache persistente e prewarming opcionais; scheduler adaptativo excluído da API consolidada.
- **Demonstrador:** integra as bibliotecas, reutiliza descritores e pares allocator/list, agrupa submissões Compute e Copy. Validado byte a byte em 48 pares de frames no WARP.
- **Launcher:** interface desktop leve planejada, com perfis, execução, requisitos, monitoramento, logs e ferramentas. Nenhum executável ou teste funcional do launcher foi confirmado.

## Validação local

No checkout autorizado que contém os scripts já relatados, salve seu trabalho e feche aplicações pesadas antes de executar:

```powershell
Set-Location 'D:\Blackwell-0.0.1'
.\scripts\run-p4.ps1
```

O script e o binário `build/p4/Release/blackwell-demo.exe` pertencem ao ambiente local relatado, não a este pacote de documentação. Não reduza o piso de segurança de memória para forçar o teste. Se a política de execução impedir o script, revise o arquivo e use a política autorizada do ambiente.

## Roadmap

- [x] Consolidar BIMM experimental e BPM experimental.
- [x] Integrar ambos em demonstrador D3D12 independente.
- [x] Validar referência e integrada no WARP; registrar Release P4.
- [ ] Completar comparação física na RTX 5060 e soak de 15 minutos.
- [ ] Validar pressão física sustentada, residência e estabilidade prolongada.
- [ ] Implementar e validar Blackwell Launcher V1.
- [ ] Integrar seletivamente em runtime autorizado após validação física.
- [ ] Investigar perda de progresso, stuttering e integridade gráfica em cargas autorizadas.
- [ ] Validar Wave64 nativa em adaptador compatível e recuperação física de dispositivo.
- [ ] Publicar benchmarks reproduzíveis e versão estável após aprovação técnica e de redistribuição.

**Metas experimentais:** reduzir memória em 25–40%, alcançar 30 FPS base e 60 FPS com FG 2× em workload compatível, e sustentar 60 minutos de estabilidade. Nenhuma dessas metas gerais foi demonstrada. UMA não está resolvida; GPU Upload Heaps e ReBAR não transformam uma GPU dedicada em arquitetura UMA.

## Documentação

- [CHANGELOG](CHANGELOG.md) — histórico por fase e decisões de promoção.
- [Documentação técnica](docs/TECHNICAL.md) — arquitetura, contratos, evidências e validação.
- [Histórico anterior](docs/HISTORY-PRE-P1.md) — registro arquivado da documentação de 03/12/2026, preservado para referência histórica.

## Contribuições e publicação responsável

Somente código, dados e aplicações autorizados. Preserve testes, mecanismos de proteção, diagnósticos e possibilidade de rollback. Não publique recursos proprietários, credenciais, caches de terceiros ou componentes sem autorização de redistribuição. A licença e atribuições devem ser verificadas antes da publicação de código e binários. Este projeto não é afiliado ou endossado por NVIDIA, Microsoft ou AMD.

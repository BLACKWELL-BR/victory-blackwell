# VIctory Blackwell Optimized

**Runtime experimental de compatibilidade gráfica, com foco em NVIDIA Blackwell, eficiência de memória e estabilidade no Windows.**

![Status](https://img.shields.io/badge/status-experimental-orange)
![Platform](https://img.shields.io/badge/plataforma-Windows-blue)
![Graphics](https://img.shields.io/badge/gr%C3%A1ficos-Direct3D%2012-blue)
![Target](https://img.shields.io/badge/alvo-RTX%205060%208GB-76b900)
![Memory](https://img.shields.io/badge/RAM-16%20GB-555555)

> **Estado do projeto:** pesquisa e desenvolvimento experimental. A inicialização e diversos subsistemas foram testados, mas a entrada no mundo 3D e a estabilidade em gameplay ainda não foram validadas. Os resultados abaixo são provenientes de testes locais relatados durante o desenvolvimento, não de benchmarks independentes de gameplay.

> **Atualização: 03/12/2026 — Blackwell-0.0.1 / BIMM.** A consolidação local `aeedd51` mantém somente a otimização BCPack aprovada; o BIMM é um laboratório independente, não uma nova build integrada do runtime.

## Visão geral

O Blackwell Optimized é um esforço de integração seletiva de melhorias de gerenciamento de memória, sincronização, compilação de pipelines e compatibilidade gráfica. A proposta é adaptar o runtime às limitações de computadores com 16 GB de RAM e GPUs com 8 GB de VRAM, sem obter desempenho artificial pela omissão de operações gráficas necessárias.

Em vez de combinar integralmente implementações de diferentes arquiteturas, o projeto avalia cada alteração separadamente, com testes de regressão, evidências reproduzíveis e possibilidade de rollback.

### Hardware de referência

| Componente | Configuração de desenvolvimento |
|---|---|
| GPU | NVIDIA GeForce RTX 5060, Blackwell, 8 GB GDDR7 |
| CPU | AMD Ryzen 7 5700X, 8 núcleos / 16 threads |
| RAM | 16 GB DDR4, 3600 MHz |
| Placa-mãe | Gigabyte B550M AORUS ELITE |
| Sistema | Windows 11 |
| API gráfica | Direct3D 12 |
| Armazenamento | SSD; paginação adicional em SSD SATA |
| Limite de commit observado | 98,9 GiB após ajuste da paginação; não equivale à RAM física |
| Driver registrado | NVIDIA 621.40 |
| Streamline registrado | 2.14.16 nos testes sintéticos anteriores |

Essas configurações descrevem o ambiente avaliado; não constituem requisitos mínimos certificados nem garantia de compatibilidade com outras máquinas.

## Melhorias desenvolvidas

### 1. Segurança de sincronização e lifetime

A build híbrida incorpora correções em caminhos de apresentação e conclusão de submissões D3D12:

- Tratamento do fallback de apresentação que podia tentar readquirir um mutex já retido pela própria thread.
- Verificação de conclusão de fences antes de publicar o estado de conclusão e permitir reciclagem de recursos nos caminhos alterados.
- Testes isolados de falhas de sincronização e preservação da validade de recursos.

As correções foram validadas por testes isolados. Ainda não demonstraram eliminar a perda de progresso durante o carregamento.

### 2. Fracionamento opcional de alocações XMem

A implementação experimental permite dividir grandes alocações em seções de 64 ou 256 MiB, preservando as regiões que exigem continuidade. A finalidade é reduzir contenção durante mapeamentos e desmapeamentos de memória no Windows.

Foram testados aliasing, fronteiras entre seções e validade de referências após a liberação de identificadores. O fracionamento permanece desligado por padrão.

**Matriz de inicialização — aproximadamente 100 segundos por configuração:**

| Métrica | Referência | Híbrida sem divisão | 64 MiB | 256 MiB |
|---|---:|---:|---:|---:|
| Tempo acumulado de mapeamento | 546 ms | 576 ms | 432 ms | 442 ms |
| Tempo acumulado de desmapeamento | 2.958 ms | 3.516 ms | 3.140 ms | 3.097 ms |
| Maior remapeamento | 30 ms | 35 ms | 25 ms | 25 ms |
| Pico de commit privado | 6.813 MiB | 7.040 MiB | 6.837 MiB | 6.825 MiB |
| P99 entre presents | 34,46 ms | 34,56 ms | 34,53 ms | 34,51 ms |

Comparada ao mesmo executável híbrido sem fracionamento, a opção de 256 MiB apresentou **23,3% menos tempo acumulado de mapeamento**, **11,9% menos tempo acumulado de desmapeamento**, **28,6% menos no maior remapeamento observado** e **3,1% menos pico de commit privado**. O P99 praticamente não mudou.

Os quatro braços terminaram a coleta curta. Uma sessão posterior de carregamento com 256 MiB terminou no watchdog após aproximadamente 112 segundos. Portanto, esses dados não demonstram estabilidade prolongada.

### 3. Reutilização de scratch no decoder BCPack

A otimização promovida à build Release experimental `63fcedd` reutiliza memória temporária do decoder existente, eliminando uma alocação por decode após o aquecimento.

| Métrica sintética | Sem reutilização | Com reutilização | Diferença |
|---|---:|---:|---:|
| Bytes alocados por chamada BC7, 4.096 blocos | 160.768 | 29.696 | −81,5% |
| Commit privado mediano no soak | 11,08 MiB | 9,15 MiB | −17,4% |
| Duração do soak | 55,15 s | 54,96 s | Sem ganho consistente |

Em cada braço do soak, 16 threads verificaram **864.000 decodes byte a byte** e rejeitaram **864.000 entradas truncadas**. O scratch reutilizado reteve 2 MiB nesse workload. Trinta casos sintéticos de decodificação produziram resultados idênticos em três rodadas.

O benefício comprovado está na redução de alocações e de commit do processo de teste. Não representa redução equivalente de RAM no runtime inteiro nem aumento comprovado de FPS.

### 4. Deduplicação concorrente de PSOs (single-flight)

Experimentos independentes investigaram a criação redundante de pipelines compute quando várias threads solicitam a mesma chave.

| Solicitantes concorrentes | Criações reais por chave nos testes |
|---:|---:|
| 2 | 1 |
| 4 | 1 |
| 8 | 1 |
| 16 | 1 |

Os testes de compartilhamento de falhas, retry e recursão cruzada passaram. A cobertura atual é limitada aos PSOs compute elegíveis à biblioteca e ao dispositivo host da geração atual.

**Status:** candidata experimental, ainda não integrada à build Release BCPack. A validação adicional de identidade, invalidação, lifetime e memória permanece necessária.

### 5. Shadow buffers e pressão de memória

A instrumentação diagnóstica identificou uma concentração de commits no caminho `buffer_srv → shadow::lookup → shadow::loose → Host::shared_buffer_own`.

Em uma janela de 3,80 segundos, o commit privado cresceu 4.017,5 MiB. A coleta ETW atribuiu 3.060,2 MiB de commits brutos a `shadow::loose`, com 513 eventos em bases virtuais distintas, incluindo 490 eventos de 6 MiB.

A classe de 6 MiB corresponde a uma célula de 4 MiB acrescida de extensão de 2 MiB. A investigação confirmou reutilização da mesma chave e sobreposição possível entre chaves distintas. A extensão não pode ser removida arbitrariamente: um teste demonstrou perda de 960 KiB de cobertura quando ela foi eliminada.

Uma variante de pool atendeu 10 de 32 pedidos, mas aumentou o commit sintético de 200,29 para 204,34 MiB. Por isso, não foi incorporada.

A coleta ETW perdeu eventos. Os commits brutos não equivalem à retenção líquida nem comprovam vazamento. O objetivo atual é medir lifetime, sobreposição e reutilização antes de alterar a política de memória.

### 6. Compilação compute e controle de concorrência

Foram identificados bloqueios de threads no caminho síncrono de compute antes da submissão de um novo frame. As últimas fences host observadas estavam concluídas nas duas capturas diagnósticas.

Experimentos incluem compilação antecipada, deduplicação de PSOs e admissão adaptativa de compilações. Em uma carga sintética de 32 PSOs, quatro pares alternados registraram mediana de 7,96 ms com quatro workers e 8,93 ms com oito. O pico incremental mediano de commit foi 20,14 MiB e 17,86 MiB, respectivamente.

Essas diferenças não determinam a melhor quantidade de workers para o runtime real. Uma variante de admissão foi mantida separada porque a espera pode ocorrer com um mutex adquirido, e o modelo reproduziu uma possível dependência circular. Não há garantia de ausência de deadlock, starvation ou inversão de prioridades.

### 7. DLSS, Frame Generation e compatibilidade Wave64

| Funcionalidade | Evidência atual |
|---|---|
| DLSS Quality, Balanced e Performance | Aprovados em probes sintéticos anteriores |
| Frame Generation 2× | Probe isolado: 50 presents base e 50 frames adicionais reportados pelo SDK |
| Wave64 → Wave32 | Três shaders anteriormente recusados emitiram DXIL e criaram PSOs D3D12 no hardware em configuração experimental |
| Equivalência computacional e visual dos três shaders | Pendente |
| DLSS e FG em gameplay | Não validados |

A contagem do SDK não comprova a quantidade de frames fisicamente exibidos pelo monitor. A criação de PSOs não comprova equivalência computacional ou gráfica. A opção experimental de LDS permanece fora do perfil principal.

## Consolidação local — rodada 3 e Consolidated V1

Resultados informados pelo desenvolvedor local; testes direcionados na rodada 3 e regressão completa na consolidação. A integração principal permanece em `96a0cc6`.

| Experimento | Revisão local | Evidência e decisão |
|---|---|---|
| Shadow accounting | `4c3e8d4` | 12 MiB de spans, 10 MiB de cobertura única, 2 MiB de sobreposição; dois commits de 6 MiB observados por ETW sem eventos perdidos na sonda. 51 testes aprovados. Reutilização no runtime pendente. |
| Pressão adaptativa | `0eb524d` | Quatro estados; 7 testes de residência e 22 de DirectStorage aprovados. Amostragem em repouso de cerca de 15,8 µs; sob carga sintética posterior, P95 de 339 µs e P99 de 517 µs. Calibração e integração pendentes. |
| Retirement | `428f169` | Sonda com Graphics, Compute e Copy verificou 196.608 bytes; fences atrasadas e referências vivas impediram liberação. Ticket antigo rejeitado após recriação em WARP isolado. Integração pendente. |
| Single-flight | `2e49b74` | Chaves completas e colisões forçadas testadas; uma criação por chave com 2–16 solicitantes. Em validação posterior, 65.536 pedidos terminaram sem entradas pendentes. Recriação do Host e invalidação persistente pendentes. |
| Admissão compute | `12fbdbe` | Broker não bloqueante e reserva para trabalho obrigatório; 1.000 pedidos obrigatórios reenfileirados em FIFO em modelo sintético. Justiça e progresso no runtime não demonstrados. |
| XMem Planner | `b152f46` | 4.096 pedidos agrupados em 16 grupos no modelo. Em sonda Windows posterior, 256 maps e 256 unmaps passaram a 16 de cada (−93,75%); views sem endereço fixo. Integração pendente. |
| Consolidated V1 | `aeedd51` | Release e Diag locais sobre `63fcedd`; apenas scratch BCPack promovido nesta consolidação. 1.311 testes aprovados, 59 ignorados e uma falha preexistente de política de tamanho de arquivo. |

Na comparação BCPack de cinco repetições, a referência realizou 512 alocações e ambas as candidatas com scratch realizaram 256, com checksum idêntico e sem redução correspondente de commit privado nessa carga. Não confundir a redução de quantidade de alocações com a redução de bytes alocados observada em outro benchmark.

## Blackwell-0.0.1 — BIMM (Blackwell Intelligent Memory Manager)

O BIMM é uma frente independente de pesquisa de gerenciamento de memória para GPUs discretas. A arquitetura não pretende transformar fisicamente RAM e VRAM em UMA. Seu objetivo é reduzir duplicações, fragmentação, transferências e retenção desnecessárias, preservando integridade dos dados e lifetime dos recursos.

```mermaid
flowchart TD
    A[Aplicação D3D12 autorizada] --> B[Classificação de recursos e orçamento]
    B --> C[Heap e subalocação]
    B --> D[Residência local e não local]
    C --> E[Coerência e lifetime]
    D --> E
    E --> F[Transferências e filas D3D12]
    F --> G[GPU dedicada e RAM do sistema]
    G --> H[Telemetria de pressão e fragmentação]
    H --> B
```

O diagrama representa a arquitetura planejada, não um runtime integrado.

### Núcleo independente: revisão 01

| Componente | Estado |
|---|---|
| Arena best-fit, alinhamento e coalescência | Testado em modelo C++17 |
| Contabilidade de bytes vivos, pendentes, pico e volume histórico | Testada em modelo |
| Retirement por geração, referências e três fences | Testado em modelo; integração GPU pendente |
| Controle adaptativo de pressão e histerese | Testado em modelo; não executa eviction |
| Consulta de orçamentos DXGI e cópias D3D12 | Sonda Windows criada; validação física pendente |
| Residência dinâmica, coerência e reutilização GPU | Planejadas; não demonstradas |

O registro `logs/bimm-linux-tests.txt` do pacote independente documenta 20.000 operações determinísticas aprovadas, 19.370 MiB de solicitações lógicas acumuladas, pico de 62 MiB vivos + pendentes e zero bytes vivos ao final, com 64 MiB livres. Esses valores descrevem uma arena simulada, não memória física economizada.

A sonda Windows usa uma fila DIRECT; seus braços executam quantidades diferentes de cópias e não constituem comparação equivalente de largura de banda. O modelo de três fences é independente. Reutilização real de offsets na GPU, barreiras de aliasing, residência explícita e recuperação após falha ainda exigem validação. Nenhum código de snapshots de terceiros foi incorporado ao BIMM.

### Evidências externas e prioridades

Os relatos e logs de outros runtimes motivam a investigação de pressão local/não local, retenção de buffers e compilação durante renderização. Não são benchmarks da Blackwell. Em um teste externo, a memória não local cresceu cerca de 4 GiB em poucos segundos enquanto a VRAM permanecia aproximadamente estável; havia margem de commit, mas pouca RAM física. A causa raiz e a retenção líquida não foram demonstradas. Os comunicados de terceiros sobre UMA são hipóteses de pesquisa, não prova de uma solução universal.

Referências de APIs e bibliotecas públicas para workloads próprios: [D3D12 Residency](https://learn.microsoft.com/en-us/windows/win32/direct3d12/residency), [CreateHeap](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nf-d3d12-id3d12device-createheap), [GetCompletedValue](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nf-d3d12-id3d12fence-getcompletedvalue) e [D3D12 Memory Allocator](https://github.com/GPUOpen-LibrariesAndSDKs/D3D12MemoryAllocator). Verificar licenças antes de reutilizar componentes.

## Estado das builds

| Revisão local registrada | Descrição | Estado |
|---|---|---|
| `b719269` | Referência preservada | Comparação e rollback |
| `cfe8319` | Release híbrida inicial | Experimental |
| `96a0cc6` | Integração, documentação e protocolo XMem | Referência da integração |
| `63fcedd` | Release experimental com scratch BCPack | Última candidata relatada |
| `aeedd51` | Consolidated V1, sobre `63fcedd` | Release/Diag locais, apenas BCPack promovido |
| Blackwell-0.0.1 / BIMM | Laboratório independente C++17 e Rust | Modelo testado; sonda Windows pendente |
| Single-flight | Experimentos `2984a85`, `f008226` e `2e49b74` | Não integrado |
| Pool de shadow buffers | Experimentos `a232ecc` e `b9d5559` | Não promovido |
| Admissão de compilação | Experimento `df1664a` | Bloqueado por validação de sincronização |

Os identificadores acima são referências do histórico local de desenvolvimento relatado. Sua inclusão neste documento não significa que os commits, código-fonte ou executáveis estejam disponíveis no repositório público.

### Testes automatizados

Na promoção do BCPack:

| Resultado | Referência da rodada | Candidata BCPack |
|---|---:|---:|
| Aprovados | 1.309 | 1.311 |
| Ignorados | 59 | 59 |
| Falha preexistente de limite de tamanho em `lower.rs` | 1 | 1 |

A mesma falha preexistente foi reproduzida com o mesmo valor em ambas as suítes. Não foi alegada uma suíte integralmente aprovada.

## Limitações e problemas conhecidos

- A entrada no mundo 3D ainda não foi validada; não há sessão de controle efetivo do personagem confirmada.
- O watchdog permanece ativo e já encerrou múltiplas sessões de carregamento. As capturas diagnósticas localizaram bloqueios no caminho síncrono de compute, mas a cadeia causal completa permanece aberta.
- O crescimento abrupto de commit tem atribuição parcial a buffers compartilhados. A retenção líquida e a origem de cada recurso ainda precisam ser caracterizadas.
- Há traduções de shaders e caminhos gráficos incompletos; a equivalência visual das alternativas experimentais não está comprovada.
- Benchmarks de inicialização e probes não equivalem a FPS em gameplay. Nenhuma meta de desempenho de gameplay foi alcançada ou certificada.
- A build e as opções experimentais podem introduzir regressões. Não são recomendadas como versão estável para uso geral.

## Roadmap

### Marcos experimentais concluídos

- [x] Preservar a referência e produzir build híbrida experimental.
- [x] Testar correções isoladas de sincronização e conclusão de fences.
- [x] Medir fracionamento opcional XMem em inicialização.
- [x] Validar probes sintéticos DLSS e FG 2×.
- [x] Promover scratch BCPack à build experimental.
- [x] Consolidar Release/Diag local em `aeedd51`.
- [x] Criar e testar o núcleo independente BIMM em modelo C++17.

### Fase 1 — BIMM e gerenciamento de memória (P0)

- [ ] Validar driver-backed heaps em sondas D3D12 próprias.
- [ ] Implementar classificação inteligente de alocações.
- [ ] Controlar o orçamento de memória local e não local da GPU.
- [ ] Contabilizar alocações vivas e fragmentação no runtime autorizado.
- [ ] Reduzir duplicação de shadow buffers preservando coerência e cobertura.
- [ ] Integrar liberação segura de recursos por fences e referências.
- [ ] Validar janelas de memória e transferências CPU/GPU.
- [ ] Integrar controle adaptativo de pressão de memória.

### Fase 2 — Shaders e pipelines

- [ ] Validar e promover single-flight.
- [ ] Validar lifetime e invalidação do cache de PSOs, incluindo recriação do dispositivo.
- [ ] Investigar compilações redundantes durante a renderização.
- [ ] Validar pré-compilação seletiva em cargas autorizadas.
- [ ] Resolver dependências circulares na admissão compute.
- [ ] Validar equivalência computacional e visual dos shaders Wave64 experimentais em cargas próprias.

### Fase 3 — Desempenho e estabilidade

- [ ] Investigar perda de progresso durante carregamento com workloads autorizados.
- [ ] Otimizar descritores, caches e submissões D3D12.
- [ ] Reduzir transferências PCIe redundantes.
- [ ] Avaliar Resizable BAR e GPU Upload Heaps conforme suporte reportado pelo dispositivo.
- [ ] Validar estabilidade e integridade gráfica em workloads autorizados.
- [ ] Otimizar residência para GPUs de 8 GB e sistemas de 16 GB de RAM.

### Fase 4 — Publicação

- [ ] Consolidar exclusivamente melhorias aprovadas.
- [ ] Executar regressão completa.
- [ ] Publicar benchmarks reproduzíveis.
- [ ] Atualizar README, CHANGELOG e documentação técnica.
- [ ] Publicar versão estável quando houver evidência suficiente e autorização de redistribuição.

### Metas experimentais — não resultados comprovados

| Indicador | Meta |
|---|---|
| Redução de memória | 25–40%, com métrica e referência explicitadas |
| RAM física em uso sustentado | Abaixo de 85% |
| VRAM | Dentro do orçamento dinâmico DXGI |
| FPS base | 30 FPS (33,33 ms/frame) |
| FPS com FG 2× | 60 FPS, distinguir renderizados, gerados e exibidos |
| Criação redundante de PSOs | Zero por chave válida e geração |
| Falhas de memória | Zero nas regressões |
| Integridade computacional | 100% nos casos validados |
| Estabilidade contínua | 60 minutos em workload autorizado |

Nenhum desses objetivos de desempenho geral foi demonstrado. As caixas em aberto representam metas de integração; testes isolados anteriores não são suficientes para marcá-las como concluídas.

## Metodologia de desenvolvimento

Cada melhoria é avaliada em uma branch independente. A integração exige revisão de código, testes de regressão, preservação da correção dos resultados e comparação de métricas sob condições equivalentes.

São diferenciados explicitamente:

- Working set privado, commit privado, commit do sistema e VRAM.
- Alocações brutas, memória retida e vazamentos comprovados.
- Capturas Release e Diag.
- Cache frio e cache aquecido.
- Resultados de microbenchmark, inicialização e execução real.
- Presents submetidos, frames gerados e frames efetivamente exibidos, quando observáveis.

Nenhuma otimização deve mascarar erros, desabilitar mecanismos de diagnóstico ou descartar trabalho necessário para melhorar artificialmente os números.

## Contribuições e publicação responsável

Contribuições devem incluir descrição da mudança, justificativa técnica, testes reproduzíveis com dados autorizados, riscos conhecidos e instruções de rollback.

O fluxo de desenvolvimento previsto utiliza commits descritivos, branches de experimentação e sincronização das alterações aprovadas. A publicação inicial e futuras sincronizações dependem de permissão de escrita e verificação dos direitos de redistribuição de todos os componentes.

Este projeto não é afiliado, patrocinado ou endossado por NVIDIA, Microsoft, AMD ou pelos titulares de direitos dos softwares avaliados. Os nomes e marcas pertencem aos respectivos titulares.

O desenvolvimento se restringe a código e materiais autorizados. Não devem ser publicados arquivos de jogos, recursos proprietários, dumps sensíveis, credenciais, caches contendo material de terceiros nem componentes cuja redistribuição não esteja autorizada. Restrições de acesso e notificações de remoção devem ser respeitadas.

**Licença:** a licença e as atribuições dos componentes devem ser verificadas antes da distribuição. Este README não concede direitos de redistribuição sobre código ou materiais de terceiros. Instruções de compilação e artefatos públicos só devem ser disponibilizados após a confirmação dessa auditoria.

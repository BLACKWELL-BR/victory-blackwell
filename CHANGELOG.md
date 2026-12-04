# Changelog — Blackwell-0.0.1

Registro de desenvolvimento local até 04/12/2026. Todas as fases abaixo são experimentais; nenhuma constitui um release público confirmado. As métricas provêm dos relatórios locais fornecidos.

## [Unreleased] — P5: Blackwell Launcher V1

- Especificação de interface escura, sidebar, perfis, configurações BIMM/BPM, requisitos, ferramentas, monitoramento, logs e histórico.
- Controles devem refletir capacidades efetivas do backend. DLSS, FG, RT e demais recursos não implementados devem permanecer indisponíveis.
- Pendente: implementação, build, testes funcionais e consumo de RAM. Nenhum commit de launcher confirmado.

## P4 — Validação física (`39daa80`)

- Release consolidada relatada com o mesmo SHA-256 da P3; bibliotecas preservadas.
- RTX 5060 detectada; admissão bloqueada antes do primeiro frame com 0,98 GiB de RAM disponível.
- Comparação física e soak de 15 minutos pendentes; nenhuma regressão física aferida.

## P3 — Demonstrador integrado (`232e83e`)

- BIMM e BPM integrados; descritores e pares allocator/list reutilizados; Compute/Copy agrupados; shader embutido.
- WARP: 48 pares de frames com saídas idênticas à referência CPU. P50 3,243 → 1,214 ms; CPU 1,780 → 0,254 ms.
- PSOs 64 → 1; submissões 128 → 33 por rodada. Uso local DXGI WARP 5,25 → 17,81 MiB; commit privado máximo ~26 MiB em ambos.
- RTX 5060 bloqueada na admissão por RAM insuficiente.

## P2.6 — BPM Consolidated V1 (`135a408`)

- Consolidação seletiva de single-flight, identidade completa, Fast Path, broker fixo FIFO/prioridade ponderada e shader vetorizado.
- Cache persistente e prewarming opcionais; scheduler adaptativo excluído.
- Integração na RTX 5060 com verificação byte a byte, rejeição de handles obsoletos e reidratação. Remoção/recriação somente WARP.

## P2.5 — Shader Optimization (`3d88f64`)

- Cargas vetorizadas padrão do shader de laboratório: −31,9% (257 grupos) e −22,3% (4.096 grupos), 12 pares vencidos em cada tamanho, quatro variantes equivalentes à CPU.
- Redução por wave experimental; pressão física de registradores não medida.

## P2.4 — Wave32 / Wave64 lógico (`e1aa157`)

- Redução, ballot, shuffle, máscaras e sincronização verificadas contra CPU; RTX 5060 Wave32 automática/forçada e WARP com quatro lanes, grupos lógicos de 64 lanes.
- DXIL Wave64 compilado, mas execução nativa não admitida nos backends disponíveis.

## P2.3 — Compute Admission (`1feacfe`)

- WARP: 11.200 tarefas em 700 rodadas, cinco repetições, zero divergências, descartes obrigatórios ou pendências após drenagem.
- Broker fixo: redução mediana de P99 de 87,8% frente a ondas diretas (inclui reutilização de threads).
- Prioridade/fairness: espera máxima obrigatória 35,8 → 16,6 µs na rajada aquecida com oito workers.
- Scheduler adaptativo: P99 mediana +20,2% frente à prioridade fixa; não promovido. Telemetria adiou 210 tarefas opcionais, mas DAG frio sob pressão injetada chegou a P99 de 64,3 ms.
- RTX: contratos de publicação/invalidação aprovados; matriz física incompleta por RAM. Métricas pareadas publicadas são WARP.

## P2.2 — Fast Path e cache (`ad1fc5b`)

- RTX 5060: 12.015 solicitações; sem divergências, handles obsoletos aceitos ou entradas pendentes.
- P50 aquecida 464,5 → 48,8 µs com substituição da consulta nativa por leitura de fence no cenário medido; snapshot/Fast Path chegou a 1,2 µs. Melhora nas 12 configurações aquecidas.
- Três configurações frias ainda >3% piores que single-flight simples. Reidratação >3% mais lenta que recriação em 11/12; cache opcional.
- Prewarming por perfil: cinco PSOs preparados eliminaram cinco criações obrigatórias no traço; com 200 KiB, dois preparados reduziram cinco para três. Total de criações aumentou na matriz completa.
- Repetição física interrompida refeita integralmente; amostras parciais excluídas. Remoção controlada somente WARP.

## P2.1 — Single-flight (`fa578b3`)

- 3.560 solicitações em cada backend RTX 5060 e WARP. Criações a frio 445 → 245; uma por chave nos braços single-flight; zero entradas pendentes.
- RTX, 16 solicitantes/uma chave: frio 3.579,8 → 754,1 µs frente ao cache convencional; quente 381,6 µs no completo versus 49,4 µs no simples.
- Colisão, falha/retry, cancelamento, recursão e handles obsoletos testados. Remoção/recriação somente WARP. Cache persistente local opcional; compatibilidade entre drivers não demonstrada.

## P1.4 — BIMM Consolidated V1 (`7d55820`)

- WARP: 1.320 lotes, cinco repetições, 9,60 GB verificados. RTX: leases, três fences, liberação fora de ordem e handles obsoletos aprovados.
- Cópia parcial 3 MiB → 3 KiB no lote esparso; deduplicação exata 12 → 6 regiões e 120 → 96 alocações lógicas.
- Retenção 8 MiB vs 32 MiB: três recriações adicionais e +1,38 ms P50 de reabertura no WARP.
- E24: regressões frias +8,18% e +12,80% frente à P1.3 no WARP. Candidata completa não promovida ao runtime.
- Pressão física final limitada a 64 MiB RAM tocada e 8 MiB backing DEFAULT adicional; matriz e soak de 5 minutos bloqueados, 15/30 minutos não iniciados.

## P1.3 — Coerência e deduplicação (`experiment/bimm-p1.3`)

- Quatro commits locais (hashes não informados). RTX: 960 lotes, 6,98 GB verificados, sem divergências ou reutilização prematura nos testes.
- Reabertura esparsa grande P1 1,87 → P1.2 2,74 ms; 0,61 ms em criação física adicional. Das 26 configurações históricas reexecutadas, cinco pioraram >3% com calor e trim ativos; critérios históricos distintos.
- Cópia parcial P50 1,56 → 0,88 ms; deduplicação imutável 12 → 6 fontes, 120 → 96 alocações lógicas, mesmo número de heaps físicos.
- Catálogo Shadow e retenção adaptativa mantidos experimentais. Pressão física limitada; repetição final completa bloqueada por RAM.

## P1.2 — Residência e concorrência (`2b54014`, `97d641f`, `7f72b79`)

- RTX: 3.000 lotes, 12,17 GB verificados; sobreposição de três filas em 830 lotes; sem erros de integridade/timeouts.
- Retenção 16–32 → 8 MiB, porém P50 pior em 26/60 configurações. Candidata mantida no laboratório.
- Pressão injetada, correção de fixture orçamento/uso e recuperação WARP aprovadas. Equivalência com referência anterior em 196.608 bytes, não comparação geral de desempenho.

## P1 — BIMM físico (`fa8baa1`, `91e99d5`)

- RTX: 960 lotes, cinco repetições, 2,84 GB verificados em 480 pares. GPU Upload Heaps e ReBAR confirmados segundo relatório.
- P50 de lotes de 16 buffers: UPLOAD 25,29 → 7,37 ms; DEFAULT/staging 29,30 → 7,55; GPU_UPLOAD 23,83 → 7,21; CUSTOM 24,30 → 7,33.
- Pool reteve 16–24 MiB; referência comprometida liberou todo backing. Laboratório original, não comparação direta com runtime anterior.

## Histórico anterior a P1

Referências locais `b719269`, `cfe8319`, `96a0cc6`, `63fcedd`, `aeedd51` preservadas conforme os relatos. A consolidação anterior `aeedd51` é distinta da BIMM Consolidated V1 `7d55820`. Consulte [histórico arquivado](docs/HISTORY-PRE-P1.md) para resultados de XMem, BCPack, shadow buffers e experimentos anteriores.

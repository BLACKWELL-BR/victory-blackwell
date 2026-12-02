# Benchmarks sintéticos

O laboratório mede quantos buffers de scratch precisam crescer, os bytes solicitados para esse crescimento e a capacidade mantida entre chamadas. A ordem é fixa. O checksum permite comparar a saída dos dois braços. A tabela não mede RAM residente ou commit privado do processo.

Na execução de revisão em Windows x64, os dois braços produziram o checksum 16.601.988. O controle observou 400 crescimentos de scratch e solicitou 52.428.800 bytes ao longo da série. O braço aquecido observou zero crescimentos dentro da medição e reteve 131.072 bytes. A pré-alocação do braço aquecido ficou fora da medição.

## Resultados históricos agregados

| Experimento sintético | Resultado observado |
| --- | --- |
| Scratch em BC7 com 4.096 blocos | 160.768 → 29.696 bytes alocados por chamada |
| Soak de decodificação com 16 threads | 864.000 saídas idênticas e 864.000 truncamentos rejeitados em cada braço |
| Commit privado mediano do soak | 11,08 → 9,15 MiB no processo sintético, com 2 MiB de scratch retido |
| Single-flight compute | Uma criação de PSO por chave elegível com 2, 4, 8 e 16 solicitantes |

Os resultados históricos vêm de outras cargas locais. O laboratório incluído reproduz a comparação de scratch com uma transformação genérica. A equivalência visual, a estabilidade e o desempenho em gameplay permanecem sem validação.

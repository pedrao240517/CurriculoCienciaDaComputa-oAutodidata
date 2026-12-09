# Arquitetura de Computadores (MC404 + MO601 — IC-UNICAMP / Prof. Rodolfo Jardim de Azevedo)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Circuitos Digitais e Programação de Baixo Nível / Linguagens de Programação
- **Referências Oficiais:** [MC404 — Organização Básica de Computadores e Linguagem de Montagem (YouTube)](https://www.youtube.com/playlist?list=PLEUHFTHcrJmswfeq7QEHskgkT6HER3gK6) | [MO601 — Arquitetura de Computadores II (YouTube)](https://www.youtube.com/playlist?list=PLEUHFTHcrJmsqKX-GDD-hBvkF8h2_BfKJ)
- **Status:** ⬜ Não iniciada
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Dominar desde a organização básica de computadores e programação em linguagem de montagem até tópicos avançados de microarquitetura, desempenho e paralelismo, compreendendo representação de dados, conjunto de instruções, memória, entrada/saída, *pipeline*, hierarquia de caches e arquiteturas paralelas.

### Cronograma da Disciplina (Tópicos Principais)
1. **Representação de Dados e Organização Básica (MC404):** Representação numérica e de informações na memória, arquitetura básica de processadores, estrutura de arquivos objeto/executáveis e organização de programas em baixo nível.
2. **Conjunto de Instruções e Linguagem de Montagem (MC404):** Conjunto de instruções, modos de endereçamento, controle de fluxo, convenções de chamada de funções/procedimentos e programação em linguagem de montagem.
3. **Entrada/Saída, Interrupções e Memória Virtual (MC404):** Mapeamento de dispositivos, tratamento de exceções e interrupções, acesso a periféricos e fundamentos de memória e memória virtual.
4. **Avaliação de Desempenho e *Pipeline* (MO601):** Métricas de desempenho, *datapath*, *pipeline* de instruções, *hazards* (estruturais, de dados e de controle), *forwarding* e predição de desvios.
5. **Hierarquia de Memória e *Caches* (MO601):** Localidade espacial e temporal, organização de memórias *cache*, políticas de escrita e substituição, cálculo de tempo médio de acesso e interação com memória virtual.
6. **Paralelismo em Nível de Instruções e Multiprocessadores (MO601):** Execução fora de ordem/superescalaridade, paralelismo ao nível de thread/processador, coerência de *cache*, modelos de memória compartilhada e arquiteturas paralelas.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Base — Organização Básica e Assembly:** [MC404 (2021s1) — Prof. Rodolfo Jardim de Azevedo (YouTube)](https://www.youtube.com/playlist?list=PLEUHFTHcrJmswfeq7QEHskgkT6HER3gK6)
- [ ] **Continuação — Arquitetura Avançada:** [MO601 (2020s2) — Prof. Rodolfo Jardim de Azevedo (YouTube)](https://www.youtube.com/playlist?list=PLEUHFTHcrJmsqKX-GDD-hBvkF8h2_BfKJ)
- [ ] **Leitura Complementar 1:** *Organização e Projeto de Computadores* — David A. Patterson & John L. Hennessy *(Elsevier / LTC)*
- [ ] **Leitura Complementar 2:** *Arquitetura de Computadores: Uma Abordagem Quantitativa* — John L. Hennessy & David A. Patterson *(Elsevier / LTC)*
- [ ] **Leitura Complementar 3:** *Organização Estruturada de Computadores* — Andrew S. Tanenbaum & Todd Austin *(Pearson)*

---

## 📝 Anotações & Resumos
- [01 - Representação de Dados, Conjunto de Instruções e Assembly](./anotacoes/01-instrucoes-e-assembly.md)
- [02 - Controle de Fluxo, Convenções de Chamada e Rotinas](./anotacoes/02-controle-fluxo-e-rotinas.md)
- [03 - Entrada/Saída, Interrupções, Exceções e Memória](./anotacoes/03-es-interrupcoes-e-memoria.md)
- [04 - Desempenho, Datapath e Pipeline de Instruções](./anotacoes/04-desempenho-e-pipeline.md)
- [05 - Hierarquia de Memória, Caches e Coerência](./anotacoes/05-hierarquia-memoria-e-cache.md)
- [06 - Paralelismo, Execução Avançada e Multiprocessadores](./anotacoes/06-paralelismo-e-multiprocessadores.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Linguagem de Montagem e Baixo Nível):** Conversão de programas/laços/funções para Assembly, manipulação de registradores e pilha (`./exercicios/lista-01-assembly-baixo-nivel/`)
- [ ] **Lista 02 (E/S, Interrupções e Memória):** Tratamento de interrupções/exceções, endereçamento e tradução/gerência de memória (`./exercicios/lista-02-es-interrupcoes-memoria/`)
- [ ] **Lista 03 (Pipeline e Desempenho):** Cálculo de CPI/tempo de execução, análise de *hazards*/*forwarding* e predição de desvios (`./exercicios/lista-03-pipeline-desempenho/`)
- [ ] **Lista 04 (Caches e Paralelismo):** Análise de acertos/faltas de *cache*, políticas de substituição, coerência e escalabilidade (`./exercicios/lista-04-caches-paralelismo/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Avaliação 1 (MC404) | Representação de Dados, Conjunto de Instruções, Assembly e Controle de Fluxo | `--/--/----` | `-` | `./provas/av1-assembly-organizacao.md` |
| Avaliação 2 (MC404) | Rotinas, Pilha, Entrada/Saída, Interrupções e Memória | `--/--/----` | `-` | `./provas/av2-es-interrupcoes-memoria.md` |
| Avaliação 3 (MO601) | Desempenho, Pipeline, Hazards e Hierarquia de Caches | `--/--/----` | `-` | `./provas/av3-pipeline-caches.md` |
| Avaliação 4 (MO601) | Paralelismo, Coerência de Cache e Arquiteturas Multiprocessadas | `--/--/----` | `-` | `./provas/av4-paralelismo-arquitetura.md` |

---

## 💻 Projetos Práticos
- [ ] **Rotinas em Linguagem de Montagem e Simulador de Cache/Pipeline:** Escrever programas em Assembly para problemas algorítmicos/manipulação de vetores e implementar um simulador (em C/C++ ou Python) para avaliar *hits/misses* de *cache* ou estágios de *pipeline* (`./projetos/arquitetura-computadores/`).

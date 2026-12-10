# Sistemas Operacionais (ACH2044 — EACH-USP / Prof. Norton Trevisan Roman)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Arquitetura de Computadores (Organização, Memória, E/S e Interrupções) e Estruturas de Dados
- **Referência Oficial:** [Sistemas Operacionais — Aula 01 (Prof. Norton Trevisan Roman / EACH-USP)](https://www.youtube.com/watch?v=EGn8fOf7zE0&list=PLSmh8AKk_aUn9HxFs5FnjQupdQnV56MXV)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender o papel e a arquitetura dos Sistemas Operacionais (SOs) como intermediários entre aplicações/usuários e o hardware e como gerenciadores compartilhados e protegidos de recursos computacionais, abrangendo chamadas de sistema, processos e *threads*, escalonamento, sincronização e concorrência, gerenciamento de memória e memória virtual, sistemas de arquivos e entrada/saída, além da inicialização (*boot*) e hierarquia de memória.

### Cronograma da Disciplina (Tópicos Principais)
1. **Introdução a Sistemas Operacionais, Hardware e Inicialização:** Papel e funções do SO (conveniência vs. eficiência, portabilidade, abstração e proteção), camadas do sistema computacional, chamadas de sistema (*system calls*), hierarquia de memória e localidade de *cache*, inicialização (BIOS/UEFI, POST, setor de *boot*, *bootloader* e *kernel*) e dispositivos de E/S via controladoras e *drivers*.
2. **Processos e *Threads*:** Conceito de processo, estados, blocos de controle (PCB), criação/encerramento (como `fork`/`exec` e equivalentes), troca de contexto, *threads* de usuário e de núcleo e concorrência.
3. **Escalonamento de CPU:** Critérios de escalonamento, políticas preemptivas e não preemptivas, filas, prioridades e balanceamento entre latência, vazão e justiça.
4. **Sincronização, Concorrência e *Deadlocks*:** Condições de corrida, seções críticas, exclusão mútua, semáforos, monitores, problemas clássicos de sincronização e prevenção/detecção/recuperação de *deadlocks*.
5. **Gerenciamento de Memória e Memória Virtual:** Alocação contígua e não contígua, paginação, segmentação, tabelas de páginas, TLB, *page faults*, políticas de substituição de páginas e *thrashing*.
6. **Sistemas de Arquivos, Armazenamento e E/S:** Arquivos e diretórios, alocação em disco, permissões/proteção, escalonamento de disco, camadas de E/S e tipos de SOs (uso geral, tempo real, *batch*, embarcados).

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Aula de Referência / Playlist:** [ACH2044 — Sistemas Operacionais (Prof. Norton Trevisan Roman / EACH-USP)](https://www.youtube.com/watch?v=EGn8fOf7zE0&list=PLSmh8AKk_aUn9HxFs5FnjQupdQnV56MXV)
- [ ] **Leitura Complementar 1:** *Sistemas Operacionais Modernos* — Andrew S. Tanenbaum *(Pearson)*
- [ ] **Leitura Complementar 2:** *Fundamentos de Sistemas Operacionais* (*Silberschatz*) — Abraham Silberschatz, Peter B. Galvin & Greg Gagne *(LTC)*
- [ ] **Leitura Complementar 3:** *Operating Systems: Three Easy Pieces* (*OSTEP*) — Remzi H. Arpaci-Dusseau & Andrea C. Arpaci-Dusseau *(Arpaci-Dusseau Books)*

---

## 📝 Anotações & Resumos
- [01 - Introdução a SOs, System Calls, Hierarquia de Memória, Boot e I/O](./anotacoes/01-introducao-boot-io-memoria.md)
- [02 - Processos, Threads e Troca de Contexto](./anotacoes/02-processos-e-threads.md)
- [03 - Escalonamento de Processador](./anotacoes/03-escalonamento-cpu.md)
- [04 - Sincronização, Concorrência e Deadlocks](./anotacoes/04-sincronizacao-e-deadlocks.md)
- [05 - Gerenciamento de Memória e Memória Virtual](./anotacoes/05-gerenciamento-memoria-virtual.md)
- [06 - Sistemas de Arquivos e Dispositivos de E/S](./anotacoes/06-sistemas-arquivos-e-io.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Fundamentos, Boot, E/S e Memória):** Chamadas de sistema, fluxo de inicialização, interação via controladoras/*drivers* e impacto de localidade/hierarquia de memória (`./exercicios/lista-01-fundamentos-memoria-io/`)
- [ ] **Lista 02 (Processos, Threads e Escalonamento):** Ciclo de vida de processos/*threads*, troca de contexto e simulação/cálculo de métricas de escalonamento (`./exercicios/lista-02-processos-escalonamento/`)
- [ ] **Lista 03 (Concorrência e Deadlocks):** Seções críticas, primitivas de sincronização, condições de Coffman e análise de impasses (`./exercicios/lista-03-concorrencia-deadlocks/`)
- [ ] **Lista 04 (Memória Virtual e Sistemas de Arquivos):** Tradução de endereços, faltas de página, políticas de substituição e organização de arquivos/diretórios (`./exercicios/lista-04-memoria-arquivos/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Avaliação 1 (A1) | Fundamentos de SO, Chamadas de Sistema, Hierarquia de Memória, Boot, E/S, Processos e Escalonamento | `--/--/----` | `-` | `./provas/a1-fundamentos-processos-escalonamento.md` |
| Avaliação 2 (A2) | Sincronização/Concorrência, Deadlocks, Memória Virtual e Sistemas de Arquivos | `--/--/----` | `-` | `./provas/a2-concorrencia-memoria-arquivos.md` |

---

## 💻 Projetos Práticos
- [ ] **Simulador ou Ferramenta de Sistemas Operacionais:** Implementar um simulador (em C/C++, Rust, Java ou Python) para escalonamento de CPU, paginação/substituição de páginas ou sincronização concorrente, documentando comportamento e trade-offs (`./projetos/sistemas-operacionais/`).

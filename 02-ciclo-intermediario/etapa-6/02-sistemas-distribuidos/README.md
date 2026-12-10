# Sistemas Distribuídos (COS470 — Poli/UFRJ — Prof. Daniel Ratton Figueiredo)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Sistemas Operacionais, Redes de Computadores e Programação Concorrente/Sockets
- **Referência Oficial:** [Sistemas Distribuídos — Prof. Daniel Ratton Figueiredo (YouTube)](https://www.youtube.com/watch?v=TEEy5f46h_Q&list=PLP0bYj2MTFcuXa4-EbBKhvehr-rkxpeR8&index=1) | [Site da Disciplina (COS/UFRJ)](https://www.cos.ufrj.br/~daniel/sd/)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender os princípios, arquiteturas, protocolos e desafios fundamentais de sistemas distribuídos, abrangendo motivação e definição, processos e comunicação (cliente-servidor, *peer-to-peer*, RPC), arquiteturas de sistemas distribuídos, coordenação e sincronização (relógios físicos/virtuais, exclusão mútua, eleição de líder), modelos de consistência de dados (incluindo consistência centrada no cliente) e tolerância a falhas (tipos/modelos de falha e processos resilientes).

### Cronograma da Disciplina (Tópicos Principais)
1. **Motivação e Definição:** Características, vantagens e desafios de sistemas distribuídos, autonomia de nós, ausência de relógio global e falhas parciais.
2. **Processos e Comunicação:** Threads/processos em ambientes distribuídos, comunicação em rede, modelo cliente-servidor, arquiteturas *peer-to-peer* (P2P) e chamadas remotas/RPC.
3. **Arquitetura de Sistemas Distribuídos:** Estilos arquiteturais, organização de componentes, camadas/camadas de comunicação e distribuição de estado e processamento.
4. **Coordenação e Sincronização:** Sincronização de relógios físicos e relógios virtuais/lógicos, exclusão mútua distribuída, eleição de líder e coordenação entre nós.
5. **Modelos de Consistência de Dados:** Consistência de dados e modelos centrados no cliente (como monotonicidade de leitura/escrita), replicação e *trade-offs* de consistência e disponibilidade.
6. **Tolerância a Falhas e Resiliência:** Tipos e modelos de falhas, detecção, replicação/redundância e construção de processos e sistemas resilientes.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Playlist de Referência:** [Sistemas Distribuídos — Prof. Daniel Ratton Figueiredo (YouTube)](https://www.youtube.com/watch?v=TEEy5f46h_Q&list=PLP0bYj2MTFcuXa4-EbBKhvehr-rkxpeR8&index=1)
- [ ] **Livro-Texto Indicado na Aula:** *Distributed Systems* (Sistemas Distribuídos: Princípios e Paradigmas) — Andrew S. Tanenbaum & Maarten van Steen *(disponível publicamente no site dos autores)*
- [ ] **Leitura Complementar 1:** *Designing Data-Intensive Applications* — Martin Kleppmann *(O'Reilly)*
- [ ] **Leitura Complementar 2:** *Distributed Systems: Concepts and Design* — George Coulouris, Jean Dollimore, Tim Kindberg & Gordon Blair *(Pearson)*

---

## 📝 Anotações & Resumos
- [01 - Motivação, Definição e Visão Geral de Sistemas Distribuídos](./anotacoes/01-motivacao-definicao-visao-geral.md)
- [02 - Processos e Comunicação (Cliente-Servidor, P2P e RPC)](./anotacoes/02-processos-e-comunicacao.md)
- [03 - Arquiteturas de Sistemas Distribuídos](./anotacoes/03-arquiteturas-sistemas-distribuidos.md)
- [04 - Coordenação: Relógios, Exclusão Mútua e Eleição de Líder](./anotacoes/04-coordenacao-relogios-exclusao-lider.md)
- [05 - Modelos de Consistência de Dados](./anotacoes/05-modelos-de-consistencia.md)
- [06 - Tolerância a Falhas e Processos Resilientes](./anotacoes/06-tolerancia-a-falhas-resiliencia.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Processos, Comunicação e Arquiteturas):** Modelos de interação, RPC/mensagens, arquiteturas cliente-servidor e P2P (`./exercicios/lista-01-processos-arquiteturas/`)
- [ ] **Lista 02 (Coordenação e Consistência):** Ordenação de eventos, relógios lógicos/virtuais, exclusão mútua, eleição de líder e consistência centrada no cliente (`./exercicios/lista-02-coordenacao-consistencia/`)
- [ ] **Lista 03 (Tolerância a Falhas):** Classificação de falhas, comportamento sob falhas parciais e mecanismos de resiliência (`./exercicios/lista-03-tolerancia-a-falhas/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Prova 1 (P1) | Motivação/Definição, Processos, Comunicação e Arquiteturas de Sistemas Distribuídos | `--/--/----` | `-` | `./provas/p1-processos-arquiteturas.md` |
| Prova 2 (P2) | Coordenação, Modelos de Consistência de Dados e Tolerância a Falhas | `--/--/----` | `-` | `./provas/p2-coordenacao-consistencia-falhas.md` |

---

## 💻 Projetos Práticos
- [ ] **Sistema Distribuído com Comunicação, Coordenação ou Replicação:** Projetar e implementar um sistema distribuído (com relatório e apresentação/demonstração) abordando comunicação entre nós, coordenação/exclusão mútua/eleição, consistência ou tolerância a falhas (`./projetos/sistemas-distribuidos/`).

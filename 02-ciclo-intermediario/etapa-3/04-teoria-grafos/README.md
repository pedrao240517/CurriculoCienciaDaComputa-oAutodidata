# Teoria dos Grafos (Prof. Victor Campos)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Matemática Discreta (Conjuntos, Relações e Demonstrações) e Estruturas de Dados
- **Referência Oficial:** [Teoria das Grafos: 01 Grafos como modelos — Prof. Victor Campos (YouTube)](https://www.youtube.com/watch?v=kfHqZLYHfHU&list=PLndfcZyvAqbr2MLCOLEvBNX6FgD8UNWfX)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender os fundamentos matemáticos e algorítmicos da Teoria dos Grafos como ferramenta de modelagem de problemas discretos e computacionais, cobrindo definições estruturais, caminhos/ciclos e conexidade, árvores, emparelhamentos, conectividade/tolerância a falhas, coloração/particionamento em classes sem conflito e planaridade.

### Cronograma da Disciplina (Tópicos Principais)
1. **Fundamentos e Grafos como Modelos:** Definição formal de grafo, vértices, arestas e extremidades, laços, arestas múltiplas, grafos simples, adjacência, complemento ($\bar{G}$), cliques, conjuntos independentes, grafos bipartidos/$k$-partidos, número cromático ($\chi(G)$), caminhos, ciclos, subgrafos e conexidade.
2. **Árvores:** Propriedades fundamentais de árvores, florestas, folhas, caminhos únicos, árvores geradoras e aplicações estruturais.
3. **Emparelhamentos:** Emparelhamento em grafos (especialmente bipartidos), alocação de pares compatíveis (como pessoas e vagas) e teoremas clássicos de emparelhamento.
4. **Conectividade e Tolerância a Falhas:** Grau, conexidade, cortes, separadores, robustez de redes e relação com tolerância a falhas.
5. **Coloração de Grafos:** Coloração de vértices, número cromático $\chi(G)$, partição em conjuntos independentes sem conflito e aplicações (como alocação de horários sem choque e coloração de mapas).
6. **Planaridade:** Grafos planos, representação sem cruzamento de arestas no plano, faces e propriedades estruturais de grafos planares.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Playlist de Referência:** [Teoria dos Grafos — Prof. Victor Campos (YouTube)](https://www.youtube.com/watch?v=kfHqZLYHfHU&list=PLndfcZyvAqbr2MLCOLEvBNX6FgD8UNWfX)
- [ ] **Referência Principal Indicada na Aula:** *Introduction to Graph Theory* — Douglas B. West *(Prentice Hall)*
- [ ] **Leitura Complementar 1:** *Graph Theory* — Reinhard Diestel *(Springer)*
- [ ] **Leitura Complementar 2:** *Bondy & Murty* (referência clássica de *Graph Theory* citada na aula) ou *Introdução à Teoria dos Grafos* — Paulo Oswaldo Boaventura Netto *(Blucher)*

---

## 📝 Anotações & Resumos
- [01 - Grafos como Modelos, Definições Básicas e Conexidade](./anotacoes/01-grafos-como-modelos-e-conexidade.md)
- [02 - Árvores e Propriedades Estruturais](./anotacoes/02-arvores-e-propriedades.md)
- [03 - Emparelhamentos em Grafos e Redes Bipartidas](./anotacoes/03-emparelhamentos.md)
- [04 - Conectividade, Cortes e Tolerância a Falhas](./anotacoes/04-conectividade-tolerancia-falhas.md)
- [05 - Coloração de Vértices e Particionamento sem Conflito](./anotacoes/05-coloracao-de-grafos.md)
- [06 - Planaridade e Representação no Plano](./anotacoes/06-planaridade.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Modelagem, Definições e Conexidade):** Definições formais, complemento, clique, conjunto independente, bipartição, número cromático, caminhos, ciclos e conexidade (`./exercicios/lista-01-definicoes-conexidade/`)
- [ ] **Lista 02 (Árvores e Emparelhamentos):** Demonstrações sobre árvores, grafos bipartidos e problemas de emparelhamento (`./exercicios/lista-02-arvores-emparelhamentos/`)
- [ ] **Lista 03 (Conectividade e Coloração):** Cortes/conectividade, tolerância a falhas, coloração de vértices e modelagem de conflitos (`./exercicios/lista-03-conectividade-coloracao/`)
- [ ] **Lista 04 (Planaridade e Revisão Geral):** Reconhecimento/propriedades de grafos planares e exercícios integradores (`./exercicios/lista-04-planaridade-revisao/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Prova 1 (P1) | Conceitos Básicos, Modelagem, Caminhos/Ciclos, Conexidade e Árvores | `--/--/----` | `-` | `./provas/p1-fundamentos-arvores.md` |
| Prova 2 (P2) | Emparelhamentos, Conectividade, Coloração e Planaridade | `--/--/----` | `-` | `./provas/p2-emparelhamentos-coloracao-planaridade.md` |

---

## 💻 Projetos Práticos
- [ ] **Modelagem e Análise de Grafos em Problemas Reais:** Modelar um problema concreto (como alocação de horários sem choque, rotas/caminhos ou emparelhamento de tarefas) como grafo, implementar rotinas de análise estrutural e documentar os resultados (`./projetos/modelagem-teoria-dos-grafos/`).

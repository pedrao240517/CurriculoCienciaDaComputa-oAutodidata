# Algoritmos em Grafos (Prof. Pablo Soares)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Estruturas de Dados e Matemática Discreta / Teoria dos Grafos
- **Referência Oficial:** [Algoritmos em Grafos — Apresentação da Disciplina (Prof. Pablo Soares / YouTube)](https://www.youtube.com/watch?v=fjOiu6CD5pc&list=PLrPn-zKAOzUzKdPqFNF52g-i9p1f-vmsk)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender conceitos e definições de grafos, propriedades estruturais (como conectividade, isomorfismo e árvores), formas de representação computacional (matrizes e listas) e algoritmos clássicos para problemas em grafos — incluindo travessia/busca, ordenação topológica, árvore geradora mínima, caminhos mínimos e fluxo máximo — aplicando modelagem algorítmica a problemas reais da Computação e Engenharia de Software.

### Cronograma da Disciplina (Tópicos Principais)
1. **Introdução, Modelagem e Conceitos Fundamentais:** Origem histórica (Sete Pontes de Königsberg e Euler), grafos vs. gráficos, aplicações (redes sociais, mapas/rotas, redes, *deadlock*, autômatos), definições básicas, conectividade, isomorfismo, ciclos eulerianos e hamiltonianos, planaridade e coloração.
2. **Representações Computacionais e Travessia de Grafos:** Representação em memória (matrizes de adjacência/incidência e listas de adjacência), complexidade de espaço/tempo e algoritmos de percurso/busca (como BFS e DFS).
3. **Ordenação Topológica e Dependências:** Grafos direcionados acíclicos (DAGs), ordenação topológica, escalonamento de tarefas e resolução de dependências.
4. **Árvores Geradoras Mínimas (AGM):** Propriedades de árvores, árvores geradoras de custo mínimo, algoritmos clássicos (como Prim e Kruskal) e aplicações em redes/infraestrutura.
5. **Caminhos Mínimos:** Caminhos mais curtos em grafos ponderados e não ponderados, algoritmos clássicos (como Dijkstra, Bellman-Ford e Floyd-Warshall) e roteamento.
6. **Fluxo Máximo e Tópicos Avançados:** Redes de fluxo, cortes e fluxo máximo, além de conexões com análise de algoritmos e otimização.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Aula de Referência / Playlist:** [Algoritmos em Grafos — Prof. Pablo Soares (YouTube)](https://www.youtube.com/watch?v=fjOiu6CD5pc&list=PLrPn-zKAOzUzKdPqFNF52g-i9p1f-vmsk)
- [ ] **Leitura Complementar 1:** *Algoritmos: Teoria e Prática* (*CLRS*) — Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest & Clifford Stein *(Elsevier / LTC)*
- [ ] **Leitura Complementar 2:** *Algorithm Design* — Jon Kleinberg & Éva Tardos *(Pearson)*
- [ ] **Leitura Complementar 3:** *Algorithms* — Sanjoy Dasgupta, Christos Papadimitriou & Umesh Vazirani *(McGraw-Hill)* ou *Introdução à Teoria dos Grafos* — Jayme Luiz Szwarcfiter *(Elsevier)*

---

## 📝 Anotações & Resumos
- [01 - Introdução, Modelagem, Pontes de Königsberg e Problemas Clássicos](./anotacoes/01-introducao-modelagem-grafos.md)
- [02 - Representações em Memória e Algoritmos de Busca (BFS/DFS)](./anotacoes/02-representacoes-e-busca.md)
- [03 - Ordenação Topológica e Grafos Direcionados Acíclicos](./anotacoes/03-ordenacao-topologica.md)
- [04 - Árvores Geradoras Mínimas (Prim e Kruskal)](./anotacoes/04-arvore-geradora-minima.md)
- [05 - Caminhos Mínimos em Grafos](./anotacoes/05-caminhos-minimos.md)
- [06 - Fluxo Máximo e Aplicações Computacionais](./anotacoes/06-fluxo-maximo.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Modelagem, Propriedades e Representação):** Modelagem de problemas com grafos, conectividade/isomorfismo, ciclos eulerianos/hamiltonianos e matrizes vs. listas (`./exercicios/lista-01-modelagem-representacao/`)
- [ ] **Lista 02 (Busca, Ordenação Topológica e AGM):** Aplicações de BFS/DFS, ordenação topológica e construção de árvores geradoras mínimas (`./exercicios/lista-02-busca-topologia-agm/`)
- [ ] **Lista 03 (Caminhos Mínimos e Fluxo Máximo):** Cálculo de caminhos mínimos, análise de pesos/ciclos negativos e problemas de fluxo máximo (`./exercicios/lista-03-caminhos-minimos-fluxo/`)
- [ ] **Lista 04 (Problemas Integradores e Desafios):** Modelagem combinada de cenários reais e análise de complexidade de algoritmos em grafos (`./exercicios/lista-04-integradores/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Avaliação 1 (AV1) | Fundamentos, Modelagem, Representações, Busca, Topologia e AGM | `--/--/----` | `-` | `./provas/av1-fundamentos-busca-agm.md` |
| Avaliação 2 (AV2) | Caminhos Mínimos, Fluxo Máximo e Aplicações em Grafos | `--/--/----` | `-` | `./provas/av2-caminhos-minimos-fluxo.md` |

---

## 💻 Projetos Práticos
- [ ] **Implementação e Aplicação de Algoritmos em Grafos:** Modelar um problema prático (rotas/mapas, dependências de tarefas, redes ou alocação/fluxo), implementar os algoritmos correspondentes e comparar comportamento e complexidade (`./projetos/algoritmos-em-grafos/`).

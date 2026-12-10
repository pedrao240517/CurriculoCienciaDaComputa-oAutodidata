# Teoria da Computação (UFC Crateús)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Matemática Discreta (Grafos, Conjuntos e Lógica), Estruturas de Dados e Análise de Algoritmos
- **Referência Oficial:** [Teoria da Computação — Computação - UFC Crateús (YouTube)](https://www.youtube.com/watch?v=dWRxL30aoes&list=PLYLYA7XrlskNgCeSpJf9PQHHb8Z4WpRm4)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender os fundamentos formais da computação, iniciando pela formalização de problemas e algoritmos (incluindo instâncias, problemas de decisão vs. otimização, grafos, alcançabilidade, busca em profundidade/largura, assintótica $O(\cdot)$, tratabilidade e intratabilidade) e avançando para modelos formais de computação (Máquinas de Turing, funções numéricas e computáveis, decidibilidade, redutibilidade e classes de complexidade).

### Cronograma da Disciplina (Tópicos Principais)
1. **Problemas, Algoritmos e Complexidade Introdutória:** Definição de algoritmos e problemas, instâncias (ex.: tripla de grafo e vértices origem/destino no problema da alcançabilidade), problemas de decisão ("sim/não") vs. otimização, representações de grafos (matriz e lista de adjacência), buscas em profundidade e largura, análise de pior caso e notação assintótica ($O(n^2)$), crescimento polinomial vs. exponencial/fatorial ($2^n$, $n!$) e noção de problemas tratáveis vs. intratáveis.
2. **Modelos Formais de Computação e Máquinas de Turing:** Máquinas de Turing como modelos formais que expressam algoritmos, configurações/computação, variantes e equivalência de modelos.
3. **Funções Computáveis e Funções Numéricas:** Formalização de funções sobre cadeias e números, funções primitivas recursivas/computáveis e relação entre computação e aritmética.
4. **Decidibilidade, Reconhecibilidade e Redutibilidade:** Linguagens decidíveis vs. reconhecíveis, problema da parada e outros problemas indecidíveis, técnicas de redução.
5. **Teoria da Complexidade Computacional:** Classes de tempo e espaço, noção de reduzibilidade polinomial, completude e limites práticos da computação.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Aula de Referência / Playlist:** [Teoria da Computação — Computação - UFC Crateús (YouTube)](https://www.youtube.com/watch?v=dWRxL30aoes&list=PLYLYA7XrlskNgCeSpJf9PQHHb8Z4WpRm4)
- [ ] **Leitura Complementar 1:** *Introdução à Teoria da Computação* — Michael Sipser *(Cengage Learning)*
- [ ] **Leitura Complementar 2:** *Computability, Complexity, and Languages: Fundamentals of Theoretical Computer Science* — William S. Davis, Ron Bardell & Allison Ron *(ou referências clássicas de computabilidade/complexidade)*
- [ ] **Leitura Complementar 3:** *Linguagens Formais e Computabilidade* — Paulo Blauth Menezes *(Bookman)*

---

## 📝 Anotações & Resumos
- [01 - Problemas, Algoritmos, Grafos, Assintótica e Tratabilidade](./anotacoes/01-problemas-algoritmos-tratabilidade.md)
- [02 - Máquinas de Turing e Modelos Formais de Computação](./anotacoes/02-maquinas-de-turing.md)
- [03 - Funções Numéricas e Funções Computáveis](./anotacoes/03-funcoes-numericas-computaveis.md)
- [04 - Decidibilidade e Redutibilidade](./anotacoes/04-decidibilidade-redutibilidade.md)
- [05 - Complexidade Computacional e Intratabilidade](./anotacoes/05-complexidade-intratabilidade.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Problemas, Instâncias, Grafos e Crescimento):** Modelagem de instâncias e problemas de decisão, representação de grafos, análise de pior caso com $O(\cdot)$ e comparação de taxas de crescimento polinomial vs. exponencial (`./exercicios/lista-01-problemas-algoritmos/`)
- [ ] **Lista 02 (Máquinas de Turing):** Construção e rastreamento de Máquinas de Turing para linguagens e problemas computacionais (`./exercicios/lista-02-maquinas-de-turing/`)
- [ ] **Lista 03 (Funções e Computabilidade):** Definição de funções numéricas computáveis e equivalência entre modelos (`./exercicios/lista-03-funcoes-computabilidade/`)
- [ ] **Lista 04 (Decidibilidade e Complexidade):** Análise de decidibilidade, reduções e classificação de problemas quanto à tratabilidade (`./exercicios/lista-04-decidibilidade-complexidade/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Avaliação 1 (A1) | Problemas e Algoritmos, Análise Assintótica, Tratabilidade e Máquinas de Turing | `--/--/----` | `-` | `./provas/a1-problemas-turing.md` |
| Avaliação 2 (A2) | Funções Numéricas/Computáveis, Decidibilidade, Redutibilidade e Complexidade | `--/--/----` | `-` | `./provas/a2-computabilidade-complexidade.md` |

---

## 💻 Projetos Práticos
- [ ] **Simulador de Modelo Computacional e Análise de Problemas:** Implementar um simulador de Máquina de Turing ou analisador de algoritmos/problemas com experimentos de crescimento de tempo de execução em função do tamanho da entrada $n$ (`./projetos/teoria-da-computacao/`).

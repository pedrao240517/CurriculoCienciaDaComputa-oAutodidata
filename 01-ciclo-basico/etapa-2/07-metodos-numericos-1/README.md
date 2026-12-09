# Métodos Numéricos / Cálculo Numérico (Prof. Joaquim Bento — UFC)

- **Ciclo:** 1º Ciclo — Ciclo Básico (Matemática e Introdução à Computação)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Programação (C/C++ ou outra linguagem), Cálculo I e Álgebra Linear
- **Referência Oficial:** [Métodos Numéricos 1 — Prof. Joaquim Bento (UFC / YouTube)](https://www.youtube.com/watch?v=a6nNQ6qKgiY&list=PLI9WiBCz67cPTTRER4CrsN0wpRN-NmjGA)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender e implementar algoritmos numéricos para resolver problemas matemáticos que não admitem solução analítica fechada ou cuja solução exata é inviável na prática, analisando erros computacionais, convergência, estabilidade e desempenho (especialmente em linguagens como C ou C++).

### Cronograma da Disciplina (Tópicos Principais)
1. **Unidade 0 — Apresentação Geral:** Visão geral de Métodos Numéricos / Cálculo Numérico, pré-requisitos computacionais e matemáticos e organização do curso.
2. **Unidade 1 — Erros:** Representação numérica em ponto flutuante, erro absoluto e relativo, arredondamento, truncamento, propagação de erros e estabilidade numérica.
3. **Unidade 2 — Raízes de Equações:** Localização de raízes e métodos numéricos para equações não lineares (como bisseção, ponto fixo, Newton-Raphson e secante), critérios de parada e convergência.
4. **Unidade 3 — Sistemas de Equações Lineares:** Métodos diretos (eliminação gaussiana, decomposição LU) e métodos iterativos (como Gauss-Jacobi e Gauss-Seidel), condicionamento e convergência.
5. **Unidade 4 e Tópicos Avançados (Interpolação, Ajuste, Integração, Autovalores e EDOs):** Interpolação polinomial e ajuste de curvas, integração numérica, cálculo numérico de autovalores/autovetores e resolução numérica de equações diferenciais ordinárias.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Aula de Referência / Playlist:** [Métodos Numéricos 1 — Prof. Joaquim Bento (UFC)](https://www.youtube.com/watch?v=a6nNQ6qKgiY&list=PLI9WiBCz67cPTTRER4CrsN0wpRN-NmjGA)
- [ ] **Referência Principal Indicada na Aula:** *Cálculo Numérico* — Rogério Martins *(LTC / grupo GEN)*
- [ ] **Leitura Complementar 1:** *Análise Numérica* — Richard L. Burden & J. Douglas Faires *(Cengage Learning)*
- [ ] **Leitura Complementar 2:** *Métodos Numéricos para Engenharia* — Steven C. Chapra & Raymond P. Canale *(McGraw-Hill)*

---

## 📝 Anotações & Resumos
- [01 - Unidade 0: Introdução aos Métodos Numéricos](./anotacoes/01-introducao-metodos-numericos.md)
- [02 - Unidade 1: Ponto Flutuante, Erros e Propagação](./anotacoes/02-erros-ponto-flutuante.md)
- [03 - Unidade 2: Zeros / Raízes de Equações Não Lineares](./anotacoes/03-raizes-de-equacoes.md)
- [04 - Unidade 3: Sistemas de Equações Lineares](./anotacoes/04-sistemas-lineares.md)
- [05 - Unidade 4: Interpolação, Integração Numérica e EDOs](./anotacoes/05-interpolacao-integracao-edos.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Erros e Representação Numérica):** Erros absolutos/relativos, aritmética de ponto flutuante e propagação de erros (`./exercicios/lista-01-erros/`)
- [ ] **Lista 02 (Raízes de Equações):** Isolamento de raízes, aplicação e análise de convergência dos métodos numéricos (`./exercicios/lista-02-raizes-equacoes/`)
- [ ] **Lista 03 (Sistemas Lineares):** Resolução de sistemas lineares por métodos diretos e iterativos e análise de convergência (`./exercicios/lista-03-sistemas-lineares/`)
- [ ] **Lista 04 (Interpolação, Integração e EDOs):** Polinômios interpoladores, quadratura/integração numérica e métodos numéricos para EDOs (`./exercicios/lista-04-interpolacao-integracao-edos/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Prova 1 (P1) | Erros, Raízes de Equações e Sistemas Lineares | `--/--/----` | `-` | `./provas/p1-erros-raizes-sistemas.md` |
| Prova 2 (P2) | Interpolação, Integração Numérica, Autovalores e EDOs | `--/--/----` | `-` | `./provas/p2-interpolacao-integracao-edos.md` |
| Trabalho 1 | Implementação de Métodos para Raízes de Equações | `--/--/----` | `-` | `./provas/trabalho-1-raizes.md` |
| Trabalho 2 | Implementação de Métodos para Sistemas de Equações | `--/--/----` | `-` | `./provas/trabalho-2-sistemas.md` |

---

## 💻 Projetos Práticos
- [ ] **Biblioteca de Algoritmos Numéricos (em C/C++):** Implementar e testar métodos para zeros de funções e sistemas lineares, registrando iterações, erro estimado e tempo de execução em diferentes casos de teste (`./projetos/biblioteca-metodos-numericos/`).

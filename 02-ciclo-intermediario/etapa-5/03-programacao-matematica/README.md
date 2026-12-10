# Programação Matemática / Métodos de Otimização (Prof. Aritanan Gruber)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Cálculo Diferencial e Integral, Álgebra Linear, Análise de Algoritmos e Matemática Discreta
- **Referência Oficial:** [Programação Matemática / Métodos de Otimização — Prof. Aritanan Gruber (YouTube)](https://www.youtube.com/watch?v=8rrgnFCL9LM&list=PL2peXovwG2kuqXC6sECjFSiG-MT1yXMQ-)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender a formulação, a teoria e os algoritmos de otimização matemática para problemas de decisão e planejamento, cobrindo formulação genérica de problemas de otimização (inviabilidade, ilimitabilidade e otimalidade), eficiência computacional e certificados de verificação, representação explícita (*white box*) vs. oráculo (*black box*), otimização linear e modelos avançados/específicos de programação matemática.

### Cronograma da Disciplina (Tópicos Principais)
1. **Introdução à Otimização e Formulação Genérica:** Significado de "programação" (planejamento/decisão), modelagem, teoria e algoritmos; função objetivo e conjunto viável ($S$); resultados mutuamente exclusivos em minimização (inviável, ilimitado/ínfimo $-\infty$ ou solução ótima $x^* \in S$); relação entre maximização e minimização; problemas determinísticos e soluções exatas.
2. **Eficiência, Certificados e Classes de Problemas:** Algoritmos eficientes (tempo polinomial), questões em aberto/intratabilidade, verificação de respostas via certificados eficientes, espectro de dificuldade (fórmulas fechadas, tempo polinomial, problemas potencialmente intratáveis/em aberto e indecidibilidade) e modelos *white box* vs. *black box* (oráculos).
3. **Otimização Linear (Programação Linear):** Formulação linear, interpretação geométrica (região viável, poliedros/politopos, vértices), método Simplex, dualidade, folgas complementares e análise de sensibilidade/eficiência.
4. **Programação Inteira, Combinatória e Redes:** Variáveis discretas/inteiras, formulações combinatórias, relaxações e métodos de resolução.
5. **Otimização Não Linear e Tópicos Avançados:** Funções não lineares, convexidade, condições de otimalidade e métodos iterativos/específicos da disciplina.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Aula de Referência / Playlist:** [Programação Matemática / Métodos de Otimização — Prof. Aritanan Gruber (YouTube)](https://www.youtube.com/watch?v=8rrgnFCL9LM&list=PL2peXovwG2kuqXC6sECjFSiG-MT1yXMQ-)
- [ ] **Leitura Complementar 1:** *Introduction to Linear Optimization* — Dimitris Bertsimas & John N. Tsitsiklis *(Athena Scientific)*
- [ ] **Leitura Complementar 2:** *Pesquisa Operacional: Para os Cursos de Economia, Administração e Engenharia* — Marins / Hillier & Lieberman *(ou referências clássicas de otimização/programação matemática)*
- [ ] **Leitura Complementar 3:** *Combinatorial Optimization: Algorithms and Complexity* — Christos H. Papadimitriou & Kenneth Steiglitz *(Dover)*

---

## 📝 Anotações & Resumos
- [01 - Introdução à Otimização, Formulação Genérica, Eficiência e Certificados](./anotacoes/01-introducao-otimizacao-formulacao.md)
- [02 - Otimização Linear: Formulação, Geometria e Simplex](./anotacoes/02-otimizacao-linear-simplex.md)
- [03 - Dualidade em Programação Linear e Sensibilidade](./anotacoes/03-dualidade-sensibilidade.md)
- [04 - Programação Inteira e Otimização Combinatória](./anotacoes/04-programacao-inteira-combinatoria.md)
- [05 - Fundamentos de Otimização Não Linear](./anotacoes/05-otimizacao-nao-linear.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Modelagem, Casos Extremos e Eficiência):** Formulação de problemas de otimização, identificação de inviabilidade/ilimitabilidade/otimalidade, conversão de maximização em minimização, certificados e comparação *white box* vs. *black box* (`./exercicios/lista-01-modelagem-fundamentos/`)
- [ ] **Lista 02 (Otimização Linear e Simplex):** Modelagem linear, resolução gráfica/algébrica e aplicação do método Simplex (`./exercicios/lista-02-otimizacao-linear/`)
- [ ] **Lista 03 (Dualidade e Programação Inteira):** Construção de modelos duais, interpretação econômica/matemática e modelagem inteira/binária (`./exercicios/lista-03-dualidade-inteira/`)
- [ ] **Lista 04 (Aplicações e Análise Algorítmica):** Resolução computacional de instâncias e avaliação de desempenho/convergência (`./exercicios/lista-04-aplicacoes-algoritmos/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Prova 1 (P1) | Fundamentos de Otimização, Formulação Algébrica, Eficiência/Certificados e Otimização Linear | `--/--/----` | `-` | `./provas/p1-otimizacao-linear.md` |
| Prova 2 (P2) | Dualidade, Programação Inteira/Combinatória e Tópicos de Otimização | `--/--/----` | `-` | `./provas/p2-dualidade-inteira-topicos.md` |

---

## 💻 Projetos Práticos
- [ ] **Modelagem e Resolução Computacional de Problema de Otimização:** Modelar um problema real de alocação, roteamento, produção ou decisão, implementá-lo e resolvê-lo com ferramentas/bibliotecas de otimização, analisando viabilidade, otimalidade e sensibilidade (`./projetos/programacao-matematica/`).

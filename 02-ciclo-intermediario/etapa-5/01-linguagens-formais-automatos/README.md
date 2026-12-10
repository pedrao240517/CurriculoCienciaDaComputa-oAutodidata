# Linguagens Formais e Autômatos (UFABC — Profª Carla Negri)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Matemática Discreta (Conjuntos, Relações, Funções, Lógica e Indução) e Fundamentos de Computação
- **Referência Oficial:** [Conceitos Centrais em Linguagens Formais e Autômatos — Profª Carla Negri (YouTube)](https://www.youtube.com/watch?v=4zMwOozUt9U&list=PLncEdvQ20-mhD_qMeLHtLnA3XDT1Fr_k4&pp=iAQB)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender os fundamentos formais de linguagens, gramáticas e modelos abstratos de computação, abrangendo alfabetos, símbolos, cadeias (*strings*/palavras), operações e fechos, linguagens formais e sua relação com problemas computacionais, linguagens regulares e autômatos finitos/expressões regulares, linguagens livres de contexto e autômatos com pilha, além de noções de decidibilidade e Máquinas de Turing.

### Cronograma da Disciplina (Tópicos Principais)
1. **Conceitos Centrais e Linguagens Formais:** Alfabetos ($\Sigma$), símbolos, cadeias ($\omega$), comprimento ($|\omega|$), contagem de símbolos, concatenação, potência, reverso ($\omega^R$), cadeia vazia ($\varepsilon$), subcadeias, potências de alfabetos ($\Sigma^k$), fecho de Kleene ($\Sigma^*$) e fecho positivo ($\Sigma^+$), distinção entre $\{\varepsilon\}$ e $\emptyset$, linguagens ($L \subseteq \Sigma^*$) e formulação de problemas como linguagens.
2. **Linguagens Regulares, Autômatos Finitos e Expressões Regulares:** Autômatos Finitos Determinísticos (AFD) e Não Determinísticos (AFN / $\varepsilon$-AFN), equivalência entre modelos, expressões regulares, propriedades de fechamento e lema do bombeamento para linguagens regulares.
3. **Gramáticas e Linguagens Livres de Contexto (GLC):** Derivação, árvores de derivação, ambiguidade, formas normais e relação entre gramáticas e modelos de reconhecimento.
4. **Autômatos com Pilha (AP):** Memória auxiliar em pilha, determinismo vs. não determinismo, equivalência com linguagens livres de contexto e limites expressivos (como dependências do tipo $a^n b^n c^n$).
5. **Máquinas de Turing, Computabilidade e Decidibilidade:** Modelo de Máquina de Turing, linguagens reconhecíveis e decidíveis, tese de Church-Turing e problemas indecidíveis.
6. **Hierarquia de Chomsky e Aplicações:** Classificação formal de linguagens e gramáticas e aplicações em análise léxica, análise sintática e verificação de modelos/protocolos.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Aula de Referência / Playlist:** [Linguagens Formais e Autômatos — Profª Carla Negri (YouTube)](https://www.youtube.com/watch?v=4zMwOozUt9U&list=PLncEdvQ20-mhD_qMeLHtLnA3XDT1Fr_k4&pp=iAQB)
- [ ] **Leitura Complementar 1:** *Introdução à Teoria da Computação* — Michael Sipser *(Cengage Learning)*
- [ ] **Leitura Complementar 2:** *Introdução à Teoria dos Autômatos, Linguagens e Computação* — John E. Hopcroft, Rajeev Motwani & Jeffrey D. Ullman *(Pearson)*
- [ ] **Leitura Complementar 3:** *Linguagens Formais e Autômatos* — João José Neto *(Saraiva / LTC)*

---

## 📝 Anotações & Resumos
- [01 - Conceitos Centrais: Alfabetos, Cadeias, Fechos e Linguagens](./anotacoes/01-conceitos-centrais-linguagens.md)
- [02 - Autômatos Finitos (AFD, AFN e e-AFN) e Expressões Regulares](./anotacoes/02-automatos-finitos-expressoes-regulares.md)
- [03 - Propriedades de Linguagens Regulares e Lema do Bombeamento](./anotacoes/03-propriedades-regulares-bombeamento.md)
- [04 - Gramáticas Livres de Contexto e Autômatos com Pilha](./anotacoes/04-glc-e-automatos-com-pilha.md)
- [05 - Máquinas de Turing, Decidibilidade e Hierarquia de Chomsky](./anotacoes/05-maquinas-de-turing-decidibilidade.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Alfabetos, Cadeias e Linguagens):** Operações com cadeias, notação de potências e fechos, distinção entre $\{\varepsilon\}$ e $\emptyset$, construção de linguagens e modelagem de problemas como linguagens (`./exercicios/lista-01-conceitos-linguagens/`)
- [ ] **Lista 02 (Autômatos Finitos e Expressões Regulares):** Projeto de AFDs/AFNs, conversão entre representações e aplicação de propriedades/lema do bombeamento (`./exercicios/lista-02-automatos-regulares/`)
- [ ] **Lista 03 (GLCs e Autômatos com Pilha):** Construção de gramáticas, análise de derivação/ambiguidade e reconhecimento com autômatos com pilha (`./exercicios/lista-03-glc-automatos-pilha/`)
- [ ] **Lista 04 (Máquinas de Turing e Decidibilidade):** Especificação de Máquinas de Turing, classificação na Hierarquia de Chomsky e redução/decidibilidade (`./exercicios/lista-04-turing-decidibilidade/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Prova 1 (P1) | Conceitos Centrais, Linguagens Formais, Autômatos Finitos, Expressões Regulares e Propriedades Regulares | `--/--/----` | `-` | `./provas/p1-conceitos-regulares.md` |
| Prova 2 (P2) | Gramáticas Livres de Contexto, Autômatos com Pilha, Máquinas de Turing e Decidibilidade | `--/--/----` | `-` | `./provas/p2-glc-pilha-turing.md` |

---

## 💻 Projetos Práticos
- [ ] **Simulador e Verificador de Linguagens Formais:** Implementar uma ferramenta para simular o reconhecimento de cadeias em autômatos (finitos ou com pilha), gerar/testar conjuntos de cadeias sobre um alfabeto e validar pertinência a linguagens formais (`./projetos/linguagens-formais-e-autômatos/`).

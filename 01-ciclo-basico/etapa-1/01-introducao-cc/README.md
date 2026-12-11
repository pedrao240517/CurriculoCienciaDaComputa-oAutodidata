# Introdução à Ciência da Computação (CS50x — Harvard)

- **Ciclo:** 1º Ciclo — Ciclo Básico (Matemática e Introdução à Computação)
- **Etapa:** Etapa 1
- **Pré-requisitos:** Matemática Pré-Universitária (Álgebra e lógica básica)
- **Referência Oficial:** [CS50x — Introduction to Computer Science (Harvard University)](https://cs50.harvard.edu/x/)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Dominar os fundamentos da Ciência da Computação e a arte da programação por meio da abordagem *bottom-up* de Harvard: começando com abstração visual (Scratch), mergulhando no gerenciamento de baixo nível e memória em **C**, e avançando para abstrações modernas com **Python**, **SQL** e desenvolvimento **Web** (HTML, CSS, JavaScript).

### Cronograma Oficial (Weeks 0 a 10)
1. **Week 0 — Scratch:** Pensamento computacional, binário, ASCII, Unicode, RGB, algoritmos e programação visual orientada a eventos.
2. **Week 1 — C:** Compiladores, tipos de dados, operadores, condicionais, laços e abstração funcional.
3. **Week 2 — Arrays:** Compilação (pré-processamento, compilação, montagem, vinculação), depuração (*debugging*), arrays, strings e argumentos de linha de comando.
4. **Week 3 — Algorithms:** Busca linear e binária, notação assintótica ($O$, $\Omega$, $\Theta$), algoritmos de ordenação (*Selection Sort*, *Bubble Sort*, *Merge Sort*) e recursão.
5. **Week 4 — Memory:** Hexadecimal, ponteiros, endereços de memória, alocação dinâmica (`malloc` / `free`), *valgrind* e manipulação de arquivos.
6. **Week 5 — Data Structures:** Estruturas de dados abstratas, listas encadeadas (*linked lists*), tabelas hash (*hash tables*), árvores (*trees*) e *tries*.
7. **Week 6 — Python:** Transição de C para alto nível, sintaxe, estruturas nativas, bibliotecas e comparação de desempenho/abstração.
8. **Week 7 — SQL:** Bancos de dados relacionais, modelagem de tabelas, consultas (`SELECT`, `JOIN`, índices) e injeção de SQL.
9. **Week 8 — HTML, CSS, JavaScript:** Arquitetura da Web (HTTP, TCP/IP, DNS), estruturação com HTML, estilização com CSS e interatividade no navegador com JavaScript.
10. **Week 9 — Flask:** Desenvolvimento *back-end* dinâmico com Python e Flask, rotas, templates (Jinja), formulários, sessões e cookies.
11. **Week 10 — Cybersecurity & Final Project:** Senhas, criptografia, autenticação de dois fatores e desenvolvimento do Projeto Final autoral.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Curso Principal:** [CS50x — Harvard OpenCourseWare / edX](https://cs50.harvard.edu/x/) *(Aulas ministradas pelo Prof. David J. Malan — assistir às Lectures, Shorts e Sections)*
- [ ] **Versão Traduzida / Apoio em Português:** *CC50 (Fundação Estudar)* — tradução e adaptação oficial do CS50 para o português (útil para revisar conceitos de C e memória).
- [ ] **Documentação Oficial do Curso:** [CS50 Manual Pages](https://manual.cs50.io/) *(Referência simplificada das bibliotecas padrão de C e da biblioteca `<cs50.h>`)*
- [ ] **Livro Complementar (Opcional):**  *A Ciência da Computação: Uma Visão Abrangente* — J. Glenn Brookshear.
      

---

## 📝 Anotações & Resumos
- [Anotações livro A Ciência da Computação: Uma Visão Abrangente* — J. Glenn Brookshear](./anotacoes/livroComputacao.md)
- [Week 00 - Pensamento Computacional, Binário e Scratch](./anotacoes/week-00-scratch.md)
- [Week 01 - Introdução à Linguagem C](./anotacoes/week-01-c.md)
- [Week 02 - Arrays, Strings e Compilação](./anotacoes/week-02-arrays.md)
- [Week 03 - Algoritmos de Busca, Ordenação e Big-O](./anotacoes/week-03-algoritmos.md)
- [Week 04 - Ponteiros, Memória e Arquivos](./anotacoes/week-04-memoria.md)
- [Week 05 - Estruturas de Dados em C](./anotacoes/week-05-estruturas-de-dados.md)
- [Week 06 - Python](./anotacoes/week-06-python.md)
- [Week 07 - SQL e Bancos Relacionais](./anotacoes/week-07-sql.md)
- [Week 08 - HTML, CSS e JavaScript](./anotacoes/week-08-web.md)
- [Week 09 - Flask e Back-end](./anotacoes/week-09-flask.md)
- [Week 10 - Cibersegurança](./anotacoes/week-10-ciberseguranca.md)

---

## ✍️ Exercícios (Problem Sets — Psets)
Os exercícios seguem os *Problem Sets* oficiais do CS50x (com verificação automática via `check50` e estilo via `style50`):

- [ ] **Problem Set 0 (Scratch):** Criar um projeto interativo completo no Scratch com eventos, laços, condicionais e variáveis (`./exercicios/pset-0-scratch/`)
- [ ] **Problem Set 1 (C):** `Hello`, `Mario` (Less/More), `Cash` ou `Credit` (`./exercicios/pset-1-c/`)
- [ ] **Problem Set 2 (Arrays):** `Scrabble`, `Readability` e `Caesar` ou `Substitution` (`./exercicios/pset-2-arrays/`)
- [ ] **Problem Set 3 (Algorithms):** `Sort` (análise de algoritmos), `Plurality` e `Runoff` ou `Tideman` (`./exercicios/pset-3-algorithms/`)
- [ ] **Problem Set 4 (Memory):** `Volume`, `Filter` (Less/More — manipulação de pixels BMP) e `Recover` (`./exercicios/pset-4-memory/`)
- [ ] **Problem Set 5 (Data Structures):** `Inheritance` e `Speller` (corretor ortográfico rápido com Hash Table / Trie) (`./exercicios/pset-5-data-structures/`)
- [ ] **Problem Set 6 (Python):** `Sentimental` (reimplementações de C em Python) e `DNA` (identificação por perfil genético STR) (`./exercicios/pset-6-python/`)
- [ ] **Problem Set 7 (SQL):** `Songs`, `Movies` e `Fiftyville` (investigação com consultas SQL) (`./exercicios/pset-7-sql/`)
- [ ] **Problem Set 8 (HTML, CSS, JS):** `Trivia` e `Homepage` pessoal responsiva (`./exercicios/pset-8-web/`)
- [ ] **Problem Set 9 (Flask):** `Birthdays` e `Finance` (plataforma web completa de simulação de compra/venda de ações com banco SQLite) (`./exercicios/pset-9-flask/`)

---

## 🧪 Provas & Avaliações (Checkpoints do CS50x)
No CS50x, a avaliação formal é baseada na aprovação acima de 70% em todos os *Problem Sets* e na entrega do Projeto Final, mas você pode registrar marcos intermediários de revisão aqui:

| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Checkpoint 1 (Núcleo C) | Weeks 0 a 3 (Binário, C, Arrays, Busca/Ordenação) | `--/--/----` | `-` | `./provas/checkpoint-1-c-algoritmos.md` |
| Checkpoint 2 (Memória e ED) | Weeks 4 e 5 (Ponteiros, `malloc`, Hash Tables, Tries) | `--/--/----` | `-` | `./provas/checkpoint-2-memoria-ed.md` |
| Checkpoint 3 (Alto Nível e Web) | Weeks 6 a 9 (Python, SQL, HTML/CSS/JS, Flask) | `--/--/----` | `-` | `./provas/checkpoint-3-python-sql-web.md` |

---

## 💻 Projetos Práticos
- [ ] **CS50x Final Project (Projeto Final da Disciplina):** Desenvolver uma aplicação autoral completa (Web App, CLI, jogo ou ferramenta) integrando os conceitos aprendidos ao longo do curso, acompanhada de documentação (`README.md`) e vídeo de demonstração. (`./projetos/cs50x-final-project/`)

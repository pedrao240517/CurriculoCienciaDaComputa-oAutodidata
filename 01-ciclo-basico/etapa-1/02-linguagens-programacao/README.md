# Linguagens de Programação (Sebesta — UFRRJ / Prof. Filipe Braida)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Introdução à Ciência da Computação, Estruturas de Dados e Arquitetura de Computadores
- **Referência Oficial:** [Playlist Linguagens de Programação — Prof. Filipe Braida](https://www.youtube.com/watch?v=xfDdxqbkiSQ&list=PLnzT8EWpmbka4KukGR184tifzqcuq_ZDv) | [Slides Adaptados (GitHub)](https://github.com/filipebraida/na-lp-copl)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender os princípios fundamentais de projeto, avaliação e implementação de linguagens de programação com base na obra clássica de Robert W. Sebesta. Desenvolver capacidade crítica para analisar *trade-offs* (legibilidade, facilidade de escrita, confiabilidade e custo), entender o funcionamento "debaixo dos panos" de compiladores, interpretadores e sistemas híbridos, e dominar conceitos transversais como vinculação, escopo, tipos de dados, subprogramas e paradigmas (imperativo, orientado a objetos, funcional e lógico).

### Cronograma da Disciplina (Tópicos Principais)
1. **Capítulo 1 — Aspectos Preliminares:** Razões para estudar LPs, domínios de programação, critérios de avaliação (legibilidade, escrita, confiabilidade, custo), ortogonalidade, *trade-offs*, influências no projeto (arquitetura de von Neumann e metodologias) e métodos de implementação (compilação, interpretação pura e sistemas híbridos).
2. **Capítulo 2 — Evolução das Principais Linguagens:** Contexto histórico e contribuições de Plankalkül, Fortran, LISP, COBOL, ALGOL 60/68, C, Prolog, Smalltalk, C++, Java, C# e linguagens de *scripting*.
3. **Capítulo 3 — Descrição de Sintaxe e Semântica:** Gramáticas livres de contexto, notação BNF e EBNF, árvores de derivação, ambiguidade, precedência/associatividade de operadores e semântica estática vs. dinâmica.
4. **Capítulo 4 — Análise Léxica e Sintática:** Visão geral do processo de compilação, *tokens*, lexemas, analisadores léxicos, análise sintática descendente (*top-down*) e ascendente (*bottom-up*).
5. **Capítulo 5 — Nomes, Vinculações e Escopos:** Variáveis (nome, endereço, valor, tipo, tempo de vida e escopo), vinculação (*binding*) estática vs. dinâmica, gerenciamento de memória (estática, pilha e *heap*), escopo estático vs. dinâmico e ambientes de referenciação.
6. **Capítulo 6 — Tipos de Dados:** Tipos primitivos, cadeias de caracteres, tipos definidos pelo usuário, *arrays*, registros (*structs*), uniões, ponteiros, referências e verificação/equivalência de tipos.
7. **Capítulo 7 e 8 — Expressões, Atribuições e Estruturas de Controle:** Avaliação de expressões, sobrecarga de operadores, conversão de tipos (*coercion* vs. *cast*), curto-circuito, seleção, iteração e desvios.
8. **Capítulo 9 e 10 — Subprogramas e Implementação:** Parâmetros formais e reais, passagem de parâmetros (por valor, resultado, valor-resultado, referência), polimorfismo paramétrico, registros de ativação, pilha de chamadas e *closures*.
9. **Capítulo 11 e 12 — Tipos Abstratos de Dados e Orientação a Objetos:** Encapsulamento, ocultamento de informação, herança, polimorfismo, vinculação dinâmica de métodos e comparação entre modelos OO.
10. **Capítulo 15 e 16 — Paradigmas Funcional e Lógico:** Cálculo lambda, transparência referencial, imutabilidade, funções de alta ordem (Scheme / Haskell) e programação lógica declarativa com unificação e *backtracking* (Prolog).

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Livro-Texto Principal:** *Conceitos de Linguagens de Programação* (11ª ed.) — Robert W. Sebesta *(Editora Bookman)*
- [ ] **Aulas em Vídeo:** [Curso Linguagens de Programação — Prof. Filipe Braida (YouTube)](https://www.youtube.com/watch?v=xfDdxqbkiSQ&list=PLnzT8EWpmbka4KukGR184tifzqcuq_ZDv) *(Aulas expositivas e discussões guiadas por capítulo)*
- [ ] **Material de Apoio e Slides:** [Repositório na-lp-copl (@filipebraida)](https://github.com/filipebraida/na-lp-copl) e [Repositório original (@malbarbo)](https://github.com/malbarbo/na-lp-copl)
- [ ] **Leitura Complementar (Opcional):** *Programming Language Pragmatics* — Michael L. Scott *(para aprofundamento em implementação e compiladores)*

---

## 📝 Anotações & Resumos
- [Cap. 01 - Aspectos Preliminares e Critérios de Avaliação](./anotacoes/cap-01-aspectos-preliminares.md)
- [Cap. 02 - Evolução Histórica das Linguagens](./anotacoes/cap-02-evolucao-linguagens.md)
- [Cap. 03 e 04 - Sintaxe, Semântica e Análise Léxica/Sintática](./anotacoes/cap-03-04-sintaxe-analise.md)
- [Cap. 05 - Nomes, Vinculações, Tempo de Vida e Escopos](./anotacoes/cap-05-nomes-vinculacoes-escopos.md)
- [Cap. 06 - Tipos de Dados e Verificação de Tipos](./anotacoes/cap-06-tipos-de-dados.md)
- [Cap. 07 e 08 - Expressões e Estruturas de Controle](./anotacoes/cap-07-08-expressoes-controle.md)
- [Cap. 09 e 10 - Subprogramas e Registros de Ativação](./anotacoes/cap-09-10-subprogramas.md)
- [Cap. 11 e 12 - Tipos Abstratos de Dados e Orientação a Objetos](./anotacoes/cap-11-12-tad-oo.md)
- [Cap. 15 e 16 - Programação Funcional e Programação Lógica](./anotacoes/cap-15-16-funcional-logica.md)

---

## ✍️ Exercícios & Listas Práticas
Os exercícios focam tanto na análise crítica de projeto de linguagens quanto na experimentação prática em múltiplos paradigmas:

- [ ] **Lista 01 (Critérios de Avaliação):** Análise crítica de linguagens (C, Python, Java, Ruby, Julia) sob os critérios de legibilidade, escrita, confiabilidade e custo (`./exercicios/lista-01-criterios/`)
- [ ] **Lista 02 (Sintaxe e Gramáticas):** Construção de gramáticas BNF/EBNF, eliminação de ambiguidade e árvores de derivação (`./exercicios/lista-02-sintaxe-bnf/`)
- [ ] **Lista 03 (Escopo e Vinculação):** Rastreamento de escopo estático vs. dinâmico, tempo de vida de variáveis e alocação na pilha/heap (`./exercicios/lista-03-escopo-vinculacao/`)
- [ ] **Lista 04 (Tipos e Subprogramas):** Equivalência de tipos por nome vs. estrutura e simulação de passagem de parâmetros (`./exercicios/lista-04-tipos-subprogramas/`)
- [ ] **Lista 05 (Paradigma Funcional):** Resolução de problemas com recursão, listas e funções de alta ordem em Scheme / Haskell (`./exercicios/lista-05-funcional/`)
- [ ] **Lista 06 (Paradigma Lógico):** Modelagem de fatos, regras e consultas recursivas em Prolog (`./exercicios/lista-06-logico/`)

---

## 🧪 Provas & Avaliações
Registro de avaliações teóricas e discursivas (foco em argumentação técnica fundamentada nos critérios de Sebesta, evitando respostas superficiais):

| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| P1 — Fundamentos e Sintaxe | Caps. 1 a 4 (Critérios, Implementação, BNF/EBNF, Análise) | `--/--/----` | `-` | `./provas/p1-fundamentos-sintaxe.md` |
| P2 — Semântica e Estruturas | Caps. 5 a 10 (Escopo, Tipos, Expressões, Subprogramas) | `--/--/----` | `-` | `./provas/p2-escopo-tipos-subprogramas.md` |
| P3 — Paradigmas de Programação | Caps. 11, 12, 15 e 16 (OO, Funcional e Lógico) | `--/--/----` | `-` | `./provas/p3-paradigmas.md` |

---

## 💻 Projetos Práticos
- [ ] **Seminário / Estudo Comparativo de Linguagem:** Escolher uma linguagem moderna ou específica de domínio (ex.: Rust, Go, Elixir, Julia, Kotlin ou Lua), analisar sua história, decisões de design, *trade-offs*, sistema de tipos e método de implementação à luz do livro de Sebesta, entregando relatório técnico e apresentação (`./projetos/estudo-comparativo-linguagem/`).
- [ ] **Mini-Interpretador / Analisador de Expressões:** Implementar um analisador léxico e sintático simples (ou avaliador de expressões aritméticas com tabela de símbolos) para consolidar os conceitos de compilação e vinculação (`./projetos/mini-analisador/`).

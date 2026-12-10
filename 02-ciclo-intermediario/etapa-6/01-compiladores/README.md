# Compiladores (Prof. Judson Santiago)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Linguagens Formais e Autômatos, Estruturas de Dados e Organização/Arquitetura de Computadores
- **Referência Oficial:** [Compiladores — Prof. Judson Santiago (YouTube)](http://www.youtube.com/playlist?list=PLX6Nyaq0ebfhI396WlWN6WlBm-tp7vDtV)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender a arquitetura, os algoritmos e as técnicas de construção de compiladores e tradutores de linguagens de programação, abrangendo análise léxica, análise sintática (descendente e ascendente), análise semântica e tabela de símbolos, representação intermediária, otimização de código e geração de código alvo.

### Cronograma da Disciplina (Tópicos Principais)
1. **Visão Geral de Compiladores e Análise Léxica:** Fases de um compilador, *front-end* vs. *back-end*, expressões regulares, autômatos finitos, *tokens*/lexemas, tratamento de erros léxicos e ferramentas de análise léxica.
2. **Análise Sintática (Parsing):** Gramáticas livres de contexto, árvores sintáticas abstratas (AST), parsers descendentes (LL, recursão à esquerda, conjuntos *First* e *Follow*) e parsers ascendentes (LR, SLR, LALR) e tratamento de erros sintáticos.
3. **Análise Semântica e Tabela de Símbolos:** Verificação de tipos, escopo e resolução de nomes, declaração e uso de variáveis/funções, organização da tabela de símbolos e atributos semânticos.
4. **Representação Intermediária e Geração de Código:** Código de três endereços, árvores/grafos intermediários, alocação de registradores, ativação/pilha de execução e geração de código para arquitetura alvo.
5. **Otimização de Código:** Otimizações locais e globais, blocos básicos, grafos de fluxo de controle (CFG), eliminação de código morto/redundante e *trade-offs* entre tempo de compilação e desempenho do código gerado.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Playlist de Referência:** [Compiladores — Prof. Judson Santiago (YouTube)](http://www.youtube.com/playlist?list=PLX6Nyaq0ebfhI396WlWN6WlBm-tp7vDtV)
- [ ] **Leitura Complementar 1:** *Compiladores: Princípios, Técnicas e Ferramentas* ("Dragão") — Alfred V. Aho, Monica S. Lam, Ravi Sethi & Jeffrey D. Ullman *(Pearson)*
- [ ] **Leitura Complementar 2:** *Engenharia de Compiladores* — Keith D. Cooper & Linda Torczon *(Elsevier / Morgan Kaufmann)*
- [ ] **Leitura Complementar 3:** *Modern Compiler Implementation* — Andrew W. Appel *(Cambridge University Press)*

---

## 📝 Anotações & Resumos
- [01 - Visão Geral do Compilador e Análise Léxica](./anotacoes/01-visao-geral-analise-lexica.md)
- [02 - Análise Sintática Descendente e Ascendente](./anotacoes/02-analise-sintatica.md)
- [03 - Análise Semântica, Tipos e Tabela de Símbolos](./anotacoes/03-analise-semantica-tabela-simbolos.md)
- [04 - Representação Intermediária e Geração de Código](./anotacoes/04-representacao-intermediaria-geracao-codigo.md)
- [05 - Otimização de Código e Alocação de Recursos](./anotacoes/05-otimizacao-codigo.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Léxico e Sintático):** Especificação de *tokens* e expressões regulares, construção de gramáticas, cálculo de *First*/*Follow* e análise LL/LR (`./exercicios/lista-01-lexico-sintatico/`)
- [ ] **Lista 02 (Semântica e Tabela de Símbolos):** Regras de escopo, inferência/checagem de tipos e estrutura de tabela de símbolos (`./exercicios/lista-02-semantica-simbolos/`)
- [ ] **Lista 03 (Representação Intermediária e Geração):** Tradução para código intermediário, blocos básicos, CFG e geração/otimização de código (`./exercicios/lista-03-intermediario-geracao-otimizacao/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Prova 1 (P1) | Introdução a Compiladores, Análise Léxica e Análise Sintática | `--/--/----` | `-` | `./provas/p1-lexico-sintatico.md` |
| Prova 2 (P2) | Análise Semântica, Tabela de Símbolos, Código Intermediário, Geração e Otimização | `--/--/----` | `-` | `./provas/p2-semantico-intermediario-geracao.md` |

---

## 💻 Projetos Práticos
- [ ] **Implementação de Compilador / Interpretador para Linguagem Simplificada:** Construir o *lexer*, *parser*, analisador semântico/tabela de símbolos e gerador de código intermediário ou alvo para uma linguagem imperativa/expressiva reduzida, com suíte de testes de programas válidos e inválidos (`./projetos/compiladores/`).

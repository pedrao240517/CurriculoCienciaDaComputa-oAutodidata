# Programação Lógica

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Paradigmas de Programação e Fundamentos)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Lógica Matemática / Matemática Discreta e Algoritmos e Lógica de Programação
- **Referência Oficial:** [Playlist Programação Lógica (YouTube)](https://youtube.com/playlist?list=PLZ-Bk6jzsb-OScKa7vhpcQXoU2uxYGaFx&si=Y52_w6CQPYEE2fLN)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender os fundamentos do paradigma declarativo baseado em lógica formal — especialmente lógica de primeira ordem e cláusulas de Horn — por meio de linguagens como Prolog, explorando fatos, regras, consultas, unificação, resolução SLD, *backtracking*, recursão, estruturas de dados (listas e árvores) e controle de busca.

### Cronograma da Disciplina (Tópicos Principais)
1. **Fundamentos de Lógica e Paradigma Lógico:** Paradigma declarativo vs. imperativo, lógica proposicional e lógica de primeira ordem, termos, átomos, predicados, variáveis e cláusulas de Horn.
2. **Base de Conhecimento e Consultas em Prolog:** Fatos, regras, implicação lógica (`:-`), consultas/metas, respostas existenciais e base de conhecimento em ambientes como SWI-Prolog.
3. **Unificação, *Backtracking* e Árvore de Busca:** Algoritmo de unificação, casamento de padrões, retrocesso (*backtracking*), ordem de avaliação e construção da árvore de resolução.
4. **Recursão e Manipulação de Listas:** Recursão sobre relações lógicas, caso base e caso recursivo, sintaxe de listas (`[H|T]`), pertinência, concatenação, reversão e acumulação.
5. **Corte (`!`), Negação por Falha e Operadores:** Operador de corte (*cut*), poda da árvore de busca, negação como falha (`\+` / `not`), aritmética (`is`), comparação e operadores/precedência.
6. **Estruturas Complexas, Grafos e Resolução de Problemas:** Representação de árvores, grafos e estados; busca em espaço de estados, quebra-cabeças lógicos, sistemas baseados em regras e análise sintática/DCGs.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Playlist de Referência:** [Programação Lógica (YouTube)](https://youtube.com/playlist?list=PLZ-Bk6jzsb-OScKa7vhpcQXoU2uxYGaFx&si=Y52_w6CQPYEE2fLN)
- [ ] **Referência Principal:** *Programming in Prolog: Using the ISO Standard* — William F. Clocksin & Christopher S. Mellish *(Springer)*
- [ ] **Leitura Complementar 1:** *The Art of Prolog: Advanced Programming Techniques* — Leon Sterling & Ehud Shapiro *(MIT Press)*
- [ ] **Leitura Complementar 2:** *Clause and Effect: Prolog Programming for the Working Programmer* — William F. Clocksin *(Springer)* ou *Learn Prolog Now!* — Patrick Blackburn, Johan Bos & Kristina Striegnitz

---

## 📝 Anotações & Resumos
- [01 - Cláusulas de Horn, Fatos, Regras e Consultas](./anotacoes/01-fundamentos-fatos-regras.md)
- [02 - Unificação, Backtracking e Árvore de Resolução](./anotacoes/02-unificacao-e-backtracking.md)
- [03 - Recursão Lógica e Manipulação de Listas](./anotacoes/03-recursao-e-listas.md)
- [04 - Cut (!), Negação por Falha e Controle de Busca](./anotacoes/04-cut-negacao-e-controle.md)
- [05 - Grafos, Árvores e Espaço de Estados em Prolog](./anotacoes/05-grafos-arvores-espaco-estados.md)
- [06 - Aplicações: Quebra-Cabeças, Regras e Gramáticas](./anotacoes/06-aplicacoes-programacao-logica.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Base de Conhecimento e Consultas):** Modelagem de relações familiares/domínios, regras recursivas simples e traçado de consultas (`./exercicios/lista-01-fatos-regras/`)
- [ ] **Lista 02 (Unificação e Listas):** Casamento de termos, operações clássicas com listas, acumulação e remoção/inserção (`./exercicios/lista-02-unificacao-listas/`)
- [ ] **Lista 03 (Cut, Negação e Aritmética):** Uso consciente de `!`, negação por falha, predicados determinísticos e cálculos numéricos com `is` (`./exercicios/lista-03-cut-negacao-aritmetica/`)
- [ ] **Lista 04 (Grafos e Busca):** Caminhos em grafos com prevenção de ciclos, árvores binárias e problemas de busca/restrições (`./exercicios/lista-04-grafos-busca/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Prova 1 (P1) | Lógica de Cláusulas, Fatos/Regras, Unificação, Backtracking e Listas | `--/--/----` | `-` | `./provas/p1-unificacao-backtracking-listas.md` |
| Prova 2 (P2) | Cut, Negação por Falha, Grafos, Busca em Espaço de Estados e Aplicações | `--/--/----` | `-` | `./provas/p2-controle-grafos-aplicacoes.md` |

---

## 💻 Projetos Práticos
- [ ] **Resolvedor de Problemas ou Sistema Especialista em Prolog:** Implementar um resolvedor de quebra-cabeças lógicos, planejador/navegação em grafo ou base de regras de inferência em Prolog, documentando a modelagem e os casos de teste (`./projetos/resolvedor-programacao-logica/`).

# Programação Funcional em Haskell

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Paradigmas de Programação e Fundamentos)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Algoritmos e Lógica de Programação, Matemática Discreta (Lógica e Indução) e Estruturas de Dados
- **Referência Oficial:** [Curso de Programação Funcional em Haskell (YouTube)](https://www.youtube.com/watch?v=eTisiy5FB7k&list=PLYItvall0TqJ25sVTLcMhxsE0Hci58mpQ&index=1)
- **Status:** ⬜ Não iniciada
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender os fundamentos do paradigma funcional puro por meio da linguagem Haskell, explorando imutabilidade, transparência referencial, sistema de tipos estático com inferência (Hindley-Milner), recursão, funções de alta ordem, avaliação preguiçosa (*lazy evaluation*), tipos algébricos de dados e abstrações algébricas (`Functor`, `Applicative` e `Monad`).

### Cronograma da Disciplina (Tópicos Principais)
1. **Fundamentos do Paradigma Funcional e Ambiente GHC:** Paradigma imperativo vs. funcional, funções puras, transparência referencial, imutabilidade, GHC/GHCi, expressões, guardas, *pattern matching* e definições locais (`where` e `let`).
2. **Sistema de Tipos e Polimorfismo:** Tipos básicos, tuplas e listas, assinaturas de tipos, inferência de tipos, polimorfismo paramétrico e *Typeclasses* (`Eq`, `Ord`, `Show`, `Num`).
3. **Recursão e Processamento de Listas:** Recursão estrutural, recursão em cauda (*tail recursion*), compreensão de listas (*list comprehension*) e operações clássicas sobre listas.
4. **Funções de Alta Ordem e Avaliação Preguiçosa:** Aplicação parcial, *currying*, composição de funções (`.`), funções anônimas (*lambdas*), `map`, `filter`, `foldr`/`foldl` e *lazy evaluation* (listas infinitas).
5. **Tipos Algébricos de Dados (ADTs) e Estruturas Recursivas:** Sinônimos de tipo (`type`), novos tipos (`newtype`), tipos soma e produto (`data`), `Maybe`, `Either` e árvores/estruturas definidas pelo usuário.
6. **Classes de Tipos Algébricas e Entrada/Saída Pura:** `Semigroup`, `Monoid`, `Functor`, `Applicative`, `Monad`, blocos `do` e isolamento de efeitos colaterais com `IO`.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Playlist de Referência:** [Programação Funcional em Haskell (YouTube)](https://www.youtube.com/watch?v=eTisiy5FB7k&list=PLYItvall0TqJ25sVTLcMhxsE0Hci58mpQ&index=1)
- [ ] **Referência Principal:** *Programming in Haskell* (2ª ed.) — Graham Hutton *(Cambridge University Press)*
- [ ] **Leitura Complementar 1:** *Learn You a Haskell for Great Good!* — Miran Lipovača *(No Starch Press — versão online gratuita)*
- [ ] **Leitura Complementar 2:** *Haskell: The Craft of Functional Programming* — Simon Thompson *(Addison-Wesley)*

---

## 📝 Anotações & Resumos
- [01 - Paradigma Funcional, GHCi e Pattern Matching](./anotacoes/01-fundamentos-haskell-ghci.md)
- [02 - Sistema de Tipos, Polimorfismo e Typeclasses](./anotacoes/02-tipos-e-typeclasses.md)
- [03 - Recursão e Compreensão de Listas](./anotacoes/03-recursao-e-listas.md)
- [04 - Funções de Alta Ordem, Currying e Lazy Evaluation](./anotacoes/04-alta-ordem-e-lazy-evaluation.md)
- [05 - Tipos Algébricos de Dados (ADTs) e Estruturas Recursivas](./anotacoes/05-tipos-algebricos-de-dados.md)
- [06 - Functor, Applicative, Monad e IO](./anotacoes/06-functor-applicative-monad-io.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Sintaxe, Tipos e Pattern Matching):** Funções básicas, guardas, tuplas, assinaturas de tipos e *pattern matching* (`./exercicios/lista-01-fundamentos-tipos/`)
- [ ] **Lista 02 (Recursão e Listas):** Implementação recursiva de operações sobre listas e problemas com *list comprehension* (`./exercicios/lista-02-recursao-listas/`)
- [ ] **Lista 03 (Alta Ordem e Lazy Evaluation):** Uso e reimplementação de `map`, `filter`,

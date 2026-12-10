# Análise de Algoritmos (UFABC — Profª Carla Negri)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Estruturas de Dados, Matemática Discreta (Lógica, Indução e Combinatória) e Algoritmos/Programação
- **Referência Oficial:** [Análise de Algoritmos — Introdução (Profª Carla Negri / YouTube)](https://www.youtube.com/watch?v=_HBTCUNPxOg&list=PLncEdvQ20-mgGanwuFczm-4IwIdIcIiha)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender técnicas formais de projeto e análise de algoritmos independentes de implementação específica, abrangendo especificação de problemas e instâncias, descrição clara de ideias e pseudocódigo, provas de corretude (como invariantes de laço e indução), análise de tempo e espaço (melhor, pior e caso médio, notação assintótica e recorrências) e paradigmas clássicos de projeto de algoritmos (como divisão e conquista, programação dinâmica, algoritmos gulosos e buscas).

### Cronograma da Disciplina (Tópicos Principais)
1. **Introdução à Análise de Algoritmos e Especificação de Problemas:** Definição de algoritmo, pseudocódigo vs. ideia em português, problemas e instâncias (entrada/saída), contraexemplos e comparação inicial em problemas de busca (busca linear, busca linear em ordem e busca binária).
2. **Corretude de Algoritmos e Técnicas de Demonstração:** Argumentação formal de corretude, prova por indução, invariantes de laço (inicialização, manutenção e término) e verificação de casos de borda/subvetores vazios.
3. **Modelos de Custo e Análise Assintótica:** Contagem de operações elementares, análise de pior caso, melhor caso e caso médio, crescimento de funções e notações assintóticas ($O$, $\Omega$, $\Theta$, $o$, $\omega$).
4. **Relações de Recorrência e Divisão e Conquista:** Formulação e resolução de recorrências (árvore de recursão, substituição e Teorema Mestre) aplicadas a algoritmos recursivos e de divisão e conquista.
5. **Programação Dinâmica e Algoritmos Gulosos:** Subestrutura ótima, sobreposição de subproblemas, memoização/abordagem *bottom-up*, escolhas gulosas e provas de otimalidade.
6. **Limites Inferiores, Complexidade e Tópicos Avançados:** Análise de espaço e tempo, limites inferiores algorítmicos e introdução a classes de complexidade computacional.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Aula de Referência / Playlist:** [Análise de Algoritmos — Profª Carla Negri (YouTube)](https://www.youtube.com/watch?v=_HBTCUNPxOg&list=PLncEdvQ20-mgGanwuFczm-4IwIdIcIiha)
- [ ] **Leitura Complementar 1:** *Algoritmos: Teoria e Prática* (*CLRS*) — Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest & Clifford Stein *(Elsevier / LTC)*
- [ ] **Leitura Complementar 2:** *Algorithm Design* — Jon Kleinberg & Éva Tardos *(Pearson)*
- [ ] **Leitura Complementar 3:** *Projeto de Algoritmos: com Implementações em Pascal e C* — Nivio Ziviani *(Cengage Learning)*

---

## 📝 Anotações & Resumos
- [01 - Introdução, Problemas, Instâncias e Algoritmos de Busca](./anotacoes/01-introducao-problemas-busca.md)
- [02 - Corretude de Algoritmos e Invariantes de Laço](./anotacoes/02-corretude-e-invariantes.md)
- [03 - Análise Assintótica e Complexidade de Tempo/Espaço](./anotacoes/03-analise-assintotica.md)
- [04 - Recorrências e Divisão e Conquista](./anotacoes/04-recorrencias-divisao-conquista.md)
- [05 - Programação Dinâmica e Algoritmos Gulosos](./anotacoes/05-programacao-dinamica-gulosos.md)
- [06 - Limites Inferiores e Classes de Complexidade](./anotacoes/06-limites-inferiores-complexidade.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Problemas, Ideias, Pseudocódigo e Corretude):** Especificação de problemas/instâncias, contraexemplos para algoritmos incorretos e provas com invariantes de laço (`./exercicios/lista-01-corretude-invariantes/`)
- [ ] **Lista 02 (Complexidade e Notação Assintótica):** Análise de laços/operações, pior/melhor/caso médio e demonstrações com $O$, $\Omega$ e $\Theta$ (`./exercicios/lista-02-analise-assintotica/`)
- [ ] **Lista 03 (Recorrências e Divisão e Conquista):** Resolução de recorrências e análise de algoritmos recursivos (`./exercicios/lista-03-recorrencias-divisao-conquista/`)
- [ ] **Lista 04 (Programação Dinâmica, Gulosos e Complexidade):** Modelagem dinâmica e gulosa, prova de corretude/otimalidade e análise de limites (`./exercicios/lista-04-pd-gulosos-complexidade/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Prova 1 (P1) | Especificação de Problemas, Corretude/Invariantes, Análise Assintótica e Recorrências | `--/--/----` | `-` | `./provas/p1-corretude-assintotica-recorrencias.md` |
| Prova 2 (P2) | Divisão e Conquista, Programação Dinâmica, Algoritmos Gulosos e Limites/Complexidade | `--/--/----` | `-` | `./provas/p2-paradigmas-complexidade.md` |

---

## 💻 Projetos Práticos
- [ ] **Estudo Comparativo de Estratégias Algorítmicas:** Selecionar problemas clássicos, formular soluções alternativas (ex.: abordagem direta/força bruta vs. busca/divisão e conquista/programação dinâmica), documentar provas de ideia/corretude e validar empiricamente o comportamento assintótico (`./projetos/analise-de-algoritmos/`).

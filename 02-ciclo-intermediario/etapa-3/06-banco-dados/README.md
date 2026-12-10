# Bancos de Dados (UNIVESP — Profª Sarajane Marques Peres)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Estruturas de Dados e Modelagem / Lógica de Programação
- **Referência Oficial:** [Bancos de Dados — Aula 01 (Profª Sarajane Marques Peres / UNIVESP)](https://www.youtube.com/watch?v=pmAxIs5U1KI&list=PLxI8Can9yAHeHQr2McJ01e-ANyh3K0Lfq)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender os fundamentos de sistemas de bancos de dados e Sistemas de Gerenciamento de Bancos de Dados (SGBDs), abrangendo independência de dados, abstração e níveis de modelagem (conceitual, lógico/intermediário e físico), esquema vs. instância/estado, restrições de integridade, projeto relacional e normalização, além da linguagem SQL (DDL e DML) e aspectos internos de armazenamento, consultas e recuperação.

### Cronograma da Disciplina (Tópicos Principais)
1. **Visão Geral, SGBDs e Motivação:** Conceito de dado e banco de dados, papéis profissionais, vantagens de um SGBD (independência entre dados e programas, controle de redundância/inconsistência, controle de acesso, persistência, processamento de consultas, backup/recuperação e integridade), níveis de abstração e esquema vs. instância.
2. **Modelagem Conceitual (Entidade-Relacionamento):** Levantamento de regras de negócio, entidades, atributos, relacionamentos, cardinalidade, participação e diagramas ER para validação com usuários.
3. **Modelo Relacional e Mapeamento:** Relações, tabelas, atributos, domínios, chaves (primária e estrangeira), restrições de integridade e conversão do modelo conceitual para o modelo relacional.
4. **Álgebra Relacional e Linguagem SQL (DDL e DML):** Operações da álgebra relacional, definição de esquemas e restrições (DDL) e manipulação/consulta de dados (DML) em SGBDs como PostgreSQL, MySQL, SQL Server ou Oracle.
5. **Dependências Funcionais e Normalização:** Anomalias de atualização, dependências funcionais, formas normais (1FN, 2FN, 3FN, BCNF) e decomposição sem perda de informação e de dependências.
6. **Arquitetura Interna de SGBDs, Consultas e Transações:** Organização física de arquivos/registros, índices, otimização e execução de consultas, controle de concorrência, transações (ACID) e backup/recuperação.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Aula de Referência / Playlist:** [Bancos de Dados — Profª Sarajane Marques Peres (UNIVESP)](https://www.youtube.com/watch?v=pmAxIs5U1KI&list=PLxI8Can9yAHeHQr2McJ01e-ANyh3K0Lfq)
- [ ] **Leitura Complementar 1:** *Sistemas de Banco de Dados* — Ramez Elmasri & Shamkant B. Navathe *(Pearson)*
- [ ] **Leitura Complementar 2:** *Sistema de Banco de Dados* — Abraham Silberschatz, Henry F. Korth & S. Sudarshan *(McGraw-Hill / GEN)*
- [ ] **Leitura Complementar 3:** *Projeto de Banco de Dados* — Carlos Alberto Heuser *(Bookman)*

---

## 📝 Anotações & Resumos
- [01 - Visão Geral, SGBDs, Abstração e Esquema vs. Instância](./anotacoes/01-visao-geral-sgbd-abstracao.md)
- [02 - Modelagem Conceitual e Diagrama Entidade-Relacionamento](./anotacoes/02-modelagem-conceitual-er.md)
- [03 - Modelo Relacional, Chaves e Integridade](./anotacoes/03-modelo-relacional-integridade.md)
- [04 - Álgebra Relacional e SQL (DDL e DML)](./anotacoes/04-algebra-relacional-sql.md)
- [05 - Dependências Funcionais e Normalização](./anotacoes/05-dependencias-funcionais-normalizacao.md)
- [06 - Funcionamento Interno do SGBD, Consultas e Recuperação](./anotacoes/06-arquitetura-sgbd-consultas-recuperacao.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Fundamentos e Modelagem ER):** Identificação de esquemas/instâncias, regras de negócio, entidades, relacionamentos e cardinalidades (`./exercicios/lista-01-fundamentos-modelagem-er/`)
- [ ] **Lista 02 (Modelo Relacional e SQL):** Mapeamento ER-relacional, chaves e restrições de integridade, além de comandos DDL e consultas DML (`./exercicios/lista-02-relacional-sql/`)
- [ ] **Lista 03 (Normalização):** Identificação de dependências funcionais, chaves candidatas e normalização de esquemas (`./exercicios/lista-03-normalizacao/`)
- [ ] **Lista 04 (Consultas Complexas e SGBDs):** Consultas avançadas, otimização, integridade e cenários de falha/recuperação (`./exercicios/lista-04-consultas-sgbd/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Prova 1 (P1) | Motivação/SGBDs, Abstração, Modelagem Conceitual (ER), Modelo Relacional e SQL | `--/--/----` | `-` | `./provas/p1-modelagem-relacional-sql.md` |
| Prova 2 (P2) | Normalização, Arquitetura Interna do SGBD, Consultas, Integridade e Recuperação | `--/--/----` | `-` | `./provas/p2-normalizacao-sgbd.md` |

---

## 💻 Projetos Práticos
- [ ] **Modelagem e Implementação de Banco de Dados Relacional:** Especificar o domínio e o modelo conceitual, criar o esquema relacional com restrições de integridade em SQL (DDL), popular dados e construir consultas/relatórios (DML) (`./projetos/banco-de-dados-relacional/`).

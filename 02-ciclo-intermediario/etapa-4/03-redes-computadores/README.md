# Redes de Computadores (Prof. Fabricio Breve)

- **Ciclo:** 2º Ciclo — Ciclo Profissionalizante (Fundamentos e Engenharia de Software)
- **Etapa:** Etapa 2
- **Pré-requisitos:** Sistemas Operacionais e Arquitetura de Computadores
- **Referência Oficial:** [Redes de Computadores — Prof. Fabricio Breve (YouTube)](http://www.youtube.com/playlist?list=PLvHXLbw-JSPfKp65psX5C9tyNLHHC4uoR)
- **Status:** ⬜ Não iniciada 
- **Nota / Resultado Final:** `-`

---

## 🎯 Ementa & Objetivos
Compreender a arquitetura, os protocolos e o funcionamento de redes de computadores e da Internet, comparando modelos em camadas (TCP/IP e OSI), analisando atrasos, vazão e comutação e estudando os serviços e protocolos da camada de aplicação, transporte, rede e enlace/física.

### Cronograma da Disciplina (Tópicos Principais)
1. **Introdução às Redes e Arquitetura em Camadas:** Comutação de pacotes vs. comutação de circuitos, borda e núcleo da rede, atrasos (processamento, fila, transmissão e propagação), vazão, modelos TCP/IP e OSI, encapsulamento e segurança/ameaças em redes.
2. **Camada de Aplicação:** Arquiteturas cliente-servidor, P2P e híbridas; sockets e comunicação de processos; protocolos como HTTP/HTTPS, DNS, e-mail (SMTP/IMAP/POP3) e transferência de arquivos/streaming.
3. **Camada de Transporte:** Multiplexação e demultiplexação, UDP (datagramas não confiáveis e baixo *overhead*), TCP (conexão, transferência confiável, controle de fluxo e controle de congestionamento).
4. **Camada de Rede — Plano de Dados:** Encaminhamento, formato de datagramas IP (IPv4 e IPv6), endereçamento IP, máscaras/CIDR, NAT, tabelas de encaminhamento e roteadores.
5. **Camada de Rede — Plano de Controle e Roteamento:** Algoritmos e protocolos de roteamento (estado de enlace e vetor de distância), roteamento intra-AS e inter-AS (como OSPF e BGP), ICMP e SDN.
6. **Camada de Enlace e Camada Física:** Meios de transmissão guiados e não guiados, enquadramento, detecção e correção de erros, protocolos de acesso múltiplo (MAC), endereçamento MAC, ARP, *switches*, VLANs e redes sem fio/locais.

---

## 📚 Leituras & Aulas Recomendadas
- [ ] **Playlist de Referência:** [Redes de Computadores — Prof. Fabricio Breve (YouTube)](http://www.youtube.com/playlist?list=PLvHXLbw-JSPfKp65psX5C9tyNLHHC4uoR)
- [ ] **Leitura Complementar 1:** *Redes de Computadores e a Internet: Uma Abordagem Top-Down* — James F. Kurose & Keith W. Ross *(Pearson)*
- [ ] **Leitura Complementar 2:** *Redes de Computadores* — Andrew S. Tanenbaum, Nick Feamster & David J. Wetherall *(Pearson)*
- [ ] **Leitura Complementar 3:** *Comunicação de Dados e Redes de Computadores* — Behrouz A. Forouzan *(McGraw-Hill)*

---

## 📝 Anotações & Resumos
- [01 - Introdução às Redes, Camadas TCP/IP e OSI, Atrasos e Vazão](./anotacoes/01-introducao-camadas-desempenho.md)
- [02 - Camada de Aplicação: HTTP, DNS, Sockets e P2P](./anotacoes/02-camada-aplicacao.md)
- [03 - Camada de Transporte: UDP, TCP, Controle de Fluxo e Congestionamento](./anotacoes/03-camada-transporte-tcp-udp.md)
- [04 - Camada de Rede: Endereçamento IP, CIDR, NAT e Encaminhamento](./anotacoes/04-camada-rede-ip-encaminhamento.md)
- [05 - Protocolos de Roteamento e Plano de Controle](./anotacoes/05-roteamento-plano-controle.md)
- [06 - Camada de Enlace, Ethernet, ARP, Switches e Redes Sem Fio](./anotacoes/06-camada-enlace-e-fisica.md)

---

## ✍️ Exercícios & Listas Práticas
- [ ] **Lista 01 (Fundamentos e Aplicação):** Cálculo de atrasos/vazão, comparação entre modelos/camadas e análise de HTTP/DNS (`./exercicios/lista-01-fundamentos-aplicacao/`)
- [ ] **Lista 02 (Transporte):** Cabeçalhos/mecanismos de UDP e TCP, controle de sequência/ACK, janela deslizante e congestionamento (`./exercicios/lista-02-camada-transporte/`)
- [ ] **Lista 03 (Rede e Roteamento):** Sub-redes CIDR, tradução de endereços, tabelas de encaminhamento e algoritmos de roteamento (`./exercicios/lista-03-rede-roteamento/`)
- [ ] **Lista 04 (Enlace e Física):** Detecção de erros, protocolos MAC, ARP, comutação em nível de enlace e redes locais (`./exercicios/lista-04-enlace-fisica/`)

---

## 🧪 Provas & Avaliações
| Avaliação / Marco | Conteúdo | Data | Nota | Arquivo |
| :--- | :--- | :--- | :--- | :--- |
| Prova 1 (P1) | Introdução, Camadas, Atrasos/Vazão, Camada de Aplicação e Camada de Transporte | `--/--/----` | `-` | `./provas/p1-introducao-aplicacao-transporte.md` |
| Prova 2 (P2) | Camada de Rede (IP, CIDR e Roteamento), Camada de Enlace e Camada Física | `--/--/----` | `-` | `./provas/p2

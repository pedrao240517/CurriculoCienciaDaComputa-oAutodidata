# 01 - Introdução às Redes, Camadas TCP/IP e OSI, Atrasos e Vazão

## 0.0 - Visão geral

1) O que á a internet 
2) O que é um protocolo
3) Borda da rede; hospedeiros, rede de acesso, meio físico
4) núcleo da rede:  comutação de circuitos e de pacotes, estrutura da Internet
5) Desempenho: perda, atraso, vazão e segurança
6) camadas de protocolos, modelos de serviços 
7) história

### 1.1 - O que é a internet? 

conjunto de inúmeros dispositivos(hospedeiros ou  sistemas finais) de computação conectados e eles executam ações de rede.

Ex: enviar o email pra alguém

Os dispositivos incluem pc, servidores, notebook, smarphoe , relogios digitais, tv , impressora etc

A conexão ocorre por meio de **enlaces de comunicação** que nada mais é que um meio pra conexão como fibra ótica, cobre,rádio(ondas [internet]) , satélite e etc.

Todo enlances de comunicação necessitam de uma boa **largura de banda** ou seja uma boa taxa de transmissão. No geral os elances são divididos entre sem fio e com fio 

![alt text](image.png)

Por fim pra fazer a ligação entre os hospedeiros e os enlaces nos temos os **comutadores de pacotes** que enviam os dados em pacotes como os roteadores(routers) e computadores(switches)

#### 1.2 - Visão básica dos elementos 

internet => "rede de redes" -> ISPS interconectados (provedores de serviço de internet [ Internet Service Providers])

protocolos -> controla o envio e recebimento de mensagens 

padrões de internet :

Request for comments (RFC) - documento sobre  o protocolo criado por uma comunidade

IETF : Internet Engineering Task Force- instituição pra publicação dos RFC

Além disso ela fornece serviços as aplicações além de interfaces de programação para aplicativos.

### 2 - O que é um protocolo? 

Um protocolo de rede é um conjunto padronizado de regras que define como os dispositivos enviam, recebem, formatam e interpretam dados em uma rede — funcionando como um "idioma comum" para que máquinas diferentes conversem sem travar

Ex de protocolo humano e um protocolo de computadores: 

![alt text](image-1.png)

 ### 3 - Borda da rede 

 hospedeiros: clientes e servidores (data centes mais frequente )

 redes de acesso, meios físicos: enlaces de comunicação com e sem fio

 Núcleo da rede: roteadores interconnectados (rede das redes)

 #### 3.2 - Acesso a redes e meio físico

 Pra conexão entres os ISPs globais e regionais (finais) como nossos sistemas finais usamos os roteadores de borda e esses roteadores são conectados por meio de: 

 - redes de acesso residencial
 - redes de acesso instituicional
 - rede de acesso móvel 

 todos tem uma largura de banda onde é quantificada por bits/segundo

 obs: vale lembrar que conexões a redes dedicadas constuma ser mais rápidas que compartilhadas quando o número de clientes aumenta.
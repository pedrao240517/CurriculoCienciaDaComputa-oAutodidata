## CAP 1 - Redes de computadores e a internet 

## 1 O que é a internet? 

Uma rede de computadores que conecta bilhões de dispositivos de computação ao longo do mundo. ou como una infraestrutura que provê serviços a aplicações

### 1.1.1 Componentes da rede

Esses dispositivos computacionais no contexto de redes são chamados de **hospedeiros** ou **sistemas finais**

Tais sistemas são conectados entre si por meio de **enlaces (links) de comunicação** e **computadores(swiches) de pacotes**, com os enlaces podendo ser de vários tipos como cabos coaxiais, fios de cobre , fibras ótica e ondas de rádio e todos eles transmitem a informação por uma **taxa de transmissão** que é medida em **bits por segundo** e transmitida entre os sistemas finais em **pacotes**. 

Cada **nó de comutação** de pacotes(switching node ) é um dispositivo ou equipamento intermediário no núcleo de uma rede de telecomunicações ou de computadores (como um **roteador , um switch** ou uma central telefônica ) responsável por interligar diferentes enlaces e encaminhar dados ou chamadas da origem até o destino final. sendo os switches mais usados em redes locais e os roteadores em parte mais interna da rede

![alt text](image-2.png)

A sequência de enlaces de comuicaçõa e nós de comutação de pacotes que um pacote de bytes percorre do sistema final remetente ao sistema final recepetor é chamado de **rota ou caminho(patch)**

Uma maneira de entender facilmente é por uma analogia da internet como uma  rodovia, onde os caminhões que passam são os pacotes , as estradas os enlaces , os nos de comutação os cruzamentos e o caminho a rota do caminhao

![alt text](image-3.png)

Os hospedeiros acessam a internet por meio de **ISPs, (do inglês Internet Service Providers - Provedores de Ser viços de Internet)** sendo de vários de tipos como residencial, corporativo, movel, tv a cabo e etc.

ISPs oferecem aos hospedeiros uma variedade de tipos de acessoa a rede como por LAN, DSL sem fio móvel etc, além de fornecer acesso aos servidores de contéudo da internet e podendo ser de altos níveis ou baixo com os altos conectando os baixo.

Cada rede ISP é gerenciada de forma independente poelo protocolo IP e obedeçe as convenções de nomeação e endereçamento.

várias peças da internet como os hospedeiros, nós de comutação executam protocolos que controlam o envio e recebimento de informações( funcionando como um "algoritmo das redes").

O **TCP (do inglês Transmission Control Protocol - Protocolo de Controle de Transmissão)** e o **IP (do inglês Internet Protocol - Protocolo da Internet)** são dois dos mais importantes da Internet conhecidos como **TCP/IP**.

Visto sua importância pro funcionamento da internet foram criados **Padrões da internet** que são as regras e especificações técnicas acordadas para que dispositivos, cabos, roteadores e sites consigam se comunicar entre si sem depender de um único fabricante.

Esses padrões são desenvolvidos pela IETF(do inglês Internet Engineering Task Force - Força de Trabalho de Engenharia da Internet) e seus documentos são chamados de **RFCs (do inglês Request For Co1111nents - pedido de comentários)**

### 1.1.2 Uma Descrição do serviço

A internet enquanto infraestrutura fornece diferente aplicações que dependem de informações de outras, essas aplicações são denominadas **aplicações distribuídas**

Os hospedeiros ligados a internet ofecem um **inteface socket(A API do sistema operacional que permite que os programas abram, gerenciem e fechem conexões de rede)** essa interface que especifica como o programa que é executado no sistema final solicita à infraestrutura da Internet que envie dados a um programa de destino específico, executado en outro sistema final.


### 1.1.3 O que é um protocolo ? 

Um protocolo de rede é semelhante a um protocolo humano; a única diferença é que as entidades que trocam mensagens e realizam ações são componentes de hardware ou software de
algurn dispositivo (p. ex., con1putador, srnartphone, tablet, roteador ou outro equipamento
habilitado para rede)

Um exemplo é uma requisição ao um servidor web.

![alt text](image-4.png)

Sua defição é :

>Um protocolo define o formato e a ordem das 1nensagens trocadas entre duas ou mais
>entidades comunicantes, bem. como as ações realizadas na transmissão e/ou no recebinzento de uma mensagem ou outro evento


## 1.2 A Periferia da Internet

A perferia da internet é onde os conjuntos de dados começam e terminam sendo chamado também de borda técnica das redes de computadores.

Esses dados são passados por inúmeros servidores sendo hoje em dia a maioria pertencente a datacenters.

### 1.2.1 Redes de acesso

#### Acesso doméstico: DSL, cabo ,FTTH e sem fixo 5G

Os dois tipos predominantes de acesso doméstico são por **linha digital de assinante(DSL) e a cabo.**

##### DSL:

No caso de DLS muitas vezes o telefone local é a mesma empresa do DSL e com isso acabam usando a mesma linha pra acessar o  **mulltiplexador digital de acesso à linha do assinante (DSLAM, do inglês digital subscriber line access multiplexer)**


![alt text](image-5.png)

O modem (geralmente sendo o próprio roteador) recebo os dados em sinais digitais (0,1 em ondas quadraticas) e transforma em sinais analogicos para chegar ao DSLAM e lá é retraduzido, ao mesmo tempo as linhas telefonicas conduz os sinais de telefone pela mesma linha.

>um canal downstrearn de alta velocidade, com uma banda de 50 kHz a 1 MHz;
• um canal upstream. de velocidade 1nédia, com u1na banda de 4 kHz a 50 kHz;
• um canal de telefone bidirecional co1num, com uma banda de O a 4 kHz.

Os padrões DSL definem: 

- **Múltiplas taxas de transmissão: Os padrões DSL definem diversas velocidades de transferência de dados.**

- **Taxas de downstream: Incluem 24 e 52 Mbit/s.**

- **Taxas de upstream: Incluem 3,5 e 16 Mbit/s.**

- **Padrão mais recente (ITU, 2014): Estabelece taxas combinadas (downstream + upstream) de 1 Gbit/s.**

Em razão das taxas de transmissão serem diferentes o acesso é **assimétrico**

##### cabo:

Para acesso de tv  se utiliza o **acesso de à internet a cabo** com as fibras óticas conectando o terminal de distribuiçao ás junções da região e o cabo coaxial ligado as resisdencias por isso essa rede é chamada de **híbrida fibra-coaxial(ou rede HFC)**. O acesso de internet a cabo necessita de um modem especial denominado de **modem a cabo** que se conecta ao computador residencial a uma porta chamada Ethernet.

No terminal de distribuição, o sistema de terminação do modern a cabo **(CMTS, do inglês cable
niodem termination system)** tem uma função semelhante à do DSLAM da rede DSL - transformar o sinal analógico enviado dos rnoden1s a cabo de muitas residências downstrea1n para
o formato digital.

Assim como o DSL os modem dividem a rede HFC em dois canais  um de transmissão
(downstream) e um de recebimento (upstream) com o sinal de transmissõa recebendo uma taxa de transmissão maisor formando um formato assimetrico.

![alt text](image-6.png)

obs: no caso de acesso a cabo o meio de trasmissão é **compartilhado** e o padrão que controla o recebimento e envio de dados por internet via a cabo é o **DOCSIS**

##### FTTH:

**flber to the home (FTTH) (Fiber Broadband, 2020)**. Como o nome indica, o
conceito da FTTH é simples - oferece um caminho de fibra ótica da CT diretamente até a
residência. A FTTH tem o potencial de oferecer taxas de acesso à Internet na faixa de gigabits por segundo. 

Existem várias formas  de dsitribuição de ótica das CTs às residências.A rede mais simples é chamada **fibra direta**, para a qual existe uma fibra saindo da CT para cada casa.


 As arquiteturas concorrentes de rede de distribuição ótica apresenta1n
essa divisão:

- **redes óticas ativas (AONs, do inglês aclive optical networks)**
- **redes óticas passivas (PONs, do inglês passive optical networks).**

Cada casa nesse tipo de rede residencial precisa de um **terminal de rede ótica  ONT, do inglês optical network tertninator)** que se conecta a um distribuidor que conecta uma quantidade de residências ao terminal de **linha ótica (OLT, do inglês optical line terminator)** na CT(central telefonica) da operadora. O olt que faz a conversão dos sinais ópticos e elétricos e conecta a internet por meio de um roteador da operadora(conectado ao ONT do usuário).  Na arquitetura de PON, todos os pacotes enviados do OLT ao distribuidor são nele replicados (semelhante ao terminal de distribuição a cabo).


##### Acesso móvel 5G

Com uma tecnologia de **Beam-forming(formação de feixe)** os dados são enviados do provetodr até modem residencial sem uso de fio(podendo ser o celular )

#### Acesso na empresa ( e na residência):  Ethernet e wifi

Após a explicação de quais são as redes de acesso entre os ISPs e as redes locais dos hospedeiros vamos explicar como funciona as redes locais dos sistemas finais, as mais predominantes são a **LAN(rede local , do inglês local area network) e Ethernet** 

O acesso à LAN sem fio é baseado na tecnologia IEEE 802.11(norma técnica criada pelo Institute of Electrical and Electronics Engineers para garantir interoperabilidade, segurança e desempenho em engenharia elétrica, computação e telecomunicaçõe) e com isso o wifi está presente em todo lugar com uma taxa de trasmissão compartilhada de 100Mbits/s. Já a Ethernet: é uma família de tecnologias e padrões de rede (padronizada como IEEE 802.3) que inclui regras de protocolo, mas também especificações físicas de hardware.

### 1.2.2 Meios Físicos












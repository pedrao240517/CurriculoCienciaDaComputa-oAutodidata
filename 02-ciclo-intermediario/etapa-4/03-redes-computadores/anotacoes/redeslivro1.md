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

obs: DSL e Ethernet usam cabos de cobre 

### 1.2.2 Meios Físicos

O meio físico das redes consiste na essência do ser ou seja a substãncia física de trasmissor-receptor de um hospedeiro para outro. Esses meios são dívididos em 2 tipos, **meios guiados e meios não guiados**

meio guiado: ondas  passa por um meio sólido, seja fibra ótica, fios de cobre  ou cabo coxial e etc (mais custos com mão de obra que com material)

meios não guiados: ondas se propagam pela atmosfera e no espaço como uma LAN sem fio ou um canal digital de satélite.

#### Par de fios de cobre trançado

Mais barato é mais usado tem 1 ml de espessura enrolado em espiral(são traçados pra reduzir interferência elétrica de pares semelhantes próximos).

 O par trançado sem blindagem (UTP, do inglês unshielded t•visted pair) costuma ser usado em redes de computadores de edifícios, isto é, em LANs. suas taxas de transmissão dependem da bitola do fio e da distãncia entre tramissor e receptor .

 #### Cabo coaxial 

 São dois condutores de cobre porém concêntricos e não paralelos e com isso ter mais isolamento e blindagem alçando taxas altas de transmissão e além disso pode ser usado como **meio compartilhado guiado**

 #### Fibras óticas

 Um cabo de fibra que tranmiste os dados por pulsos de luz com cada pulso representando um bit e com isso pode ter taxas de transmissões muito altas, além de ser imune a interferência eletromagnética e pouca mudança de sinal o que faz ser a melhor pra transmissão guiada de longo alcançe especialmente cabos submarinos. Seus padrões usados hoje incluem  ITU-T G.652D/G.657 e OM3/OM4/OM5.


#### Canais de rádios terrestres

Carregam ondas eletromanéticas e não precisa de cabos físicos e percorre longas distãncias , porém condições de ambiente e objetos no caminho pode influencias na sua trasmissão.

Os canais podem ser classificados em três grupos: 

1) curtas distãncias(1 a 2m) - fones , mouse e teclados sem fio

2) pequno alcance(10 a centenas de metros) - lan sem fio

3) longo alcance(dezenas de quilômetros) - celular , rádio 


#### Canais de rádio por satélite

Um satélite de comunicação liga dois ou nlais transmissores-receptores de micro-ondas
baseados na Terra, denon1inados estações terrestres. Existem dois tipos de sátelites usados hoje: os **satélites geoestacionários e satélites de órbita baixa (LEO, do inglês low-eartlr orbiting).**

Os geostacionários ficam de modo permanente sobre o mesmo lugar da terra e fica uns 36 mil quilômetro acima da superfice terrestre.Essa distãncia causa um pequeno atraso da propagação do sinal.

Os sátelites LEO ficam mais próximos e não ficam no mesmo lugar sempre, eles giram ao redor da terra.

## 1.3  O núcleo da Rede

O núcleo da rede consiste nos nó de comutação de nos enlaces de comunicação 

### 1.3.1 Comutação de pacotes

A estrutura básica de comunicação é o hospedeiro troca mensagem com outro no envio ele é mandando em pacotes de dados que contém conjuntos de bytes  e esses pacotes passam pelos enlaces de comunicação e chegam aos comutadores que podem ser roteadores e swicthes os dois principais.

#### Trasmissão armazena-e-reenvia

A maioria dos nós de comutação de pacotes usam a Trasmissão armazena-e-reenvia na entrada dos enlaces. Ou seja o nó de comutação deve primeiro receber o pacote inteiro antes de poder começar o primeiro bit para o enlace de sáida

![alt text](image-7.png)

* **Origem → Roteador:** leva **$L/R$** segundos.
* **Roteador → Destino:** leva mais **$L/R$** segundos.
* **Atraso total:** **$2L/R$** (seria apenas $L/R$ se os bits fossem reenviados em tempo real, mas o roteador precisa armazenar e processar o pacote completo).

a fórmula do atraso de transmissão fim a fim numa rede com vários enlaces:

![alt text](image-8.png)


#### atrasos de fila e perda de pacote

Os nós de comutação são ligados a vários enlaces pra cada um ele tem um buffer de sáida(fila de saída) que armazena os pacotes a serem enviados pelo roteador, se um pacote for recebido pelo nó de comutação mas o buffer de sáida de seu enlace tivever outros pacotes ele tem que esperar o envio desses outros pacotes o que causa **atrasos de fila**, como o espaço do bunner é finito se um pacote encontra um buffer cheio pode ocorrer **perda de pacote** seja por descarte desse que está chegando ou um que está na fila.

![alt text](image-9.png)


#### Tabelas de repasse e protocolos de roteamento

Como o roteador sabe pra qual enlace deve conduzir o pacote? existem várias formas em diferentes redes, mostraremos como acontece na internet.

Todo sistema final tem um IP, cada roteador tem um **tabela de repasse** no qual mapeia o destino de um pacote ao enlace (interface) de saída por onde ele deve seguir no caso os roteadores não tem o endereço eles tem parte dele, assim como um motorista que quer chegar a um lugar que não conhece e inves de usar um mapa ele para pra perguntar pra casa pessoa de um cidade da rota como chegar ao destino até final. Pra montar essas tabelas a internet utiliza de diversos **protocolos de roteamento** especiais que configuram automativamene essas tabelas.

### 1.3.2 Comutação de circuitos

A duas abordagem de tranmissão de dados atraves de uma rede de enlaces e nós de comutação: **comutação de pacotes e comutação de circuitos**.

A comutação de pacotes foi tratada anteriormente e não reserva seus recursos o que pode causar problemas como atrasos de fila e perda de pacote  já a comutação por circuitos ocorre por demanda ou seja é resevada uma quantidade x de recursos para um determinada conexão como em uma ligação telefonica, essa conexão é chamada de **circuito**. 

![alt text](image-10.png)

a comunicação de hospedeiros é denominada **conexão fim a fim**

#### Multiplexão em redes de comutação de circuitos 

A Multiplexação (ou multiplexação) é uma técnica de telecomunicações e redes que combina dois ou mais sinais ou fluxos de dados em um único meio de transmissão, ou seja o circuito recebe uma enlace pra trasnmitir entre os dois hospedeiros. Existem dois tipos:

**FDM, do inglês frequency-division multiplexing  - multiplexação por divisão de frequência**  onde o espectro de frequência é compartilhado entre as conexões estabelicidas atráves desse enlace. Ou seja o enlace reserva uma **banda de frequencia**(intervalo delimitado do espectro eletromagnético (medido em Hz, kHz, MHz ou GHz) reservado para um tipo de transmissão sem fio) para cada a conexão durante o período da ligação, sua capacidade máxima de transmissão de dados de um conexão por um tempo pe chamado de **largura de banda**  

**TDM, do inglês time-division multiplexing  - multiplexação por divisão de tempo** o tempo é divido em quadros de duração fixa(ex 10s divido em 5 quadros de 2s) e cada quatro é divido em um número fixo de compartimentos(slots)(ex cada quatro tem 4 compartimentos ). quando uma conexão é criada a rede reserva um compartimento específico em cada quadro só pra ela (ex sempre o compartimento 2 ). Como os quadros passam um atrás do outro a conexão envia seus dados repetidamente - um pedaço no quadro 1, outro no quadro 2, outro no quadro 3 e assim por diante sempre com o mesmo slot e — sem disputar espaço com outras conexões no seu turno.

![alt text](image-11.png)

O maior problema da comutação de circuitos e o tempo ocioso durantes **períodos de silêncio** ex um dos participantes da ligação para de falar os recursos não podem ser usados por outras conexões. Além disso uma rede de comutação de circuitos tem tempo de ativação maior que uma rede de comutação de pacotes e funciona melhor com inúmeras conexões(circuitos).

#### Comutação de pacotes versus comutação de circuitos 

|Comutação de pacotes |Comutação de circuitos|
| --- | --- |
|não adequada pra serviços em tempo real|adquada pra serviços real (ex:telefone)|
|compartilhamento de banda adqueada |compartilhamento de banda inadequada|
|implementação facilitada|implementação complexa|

No geral a comutação de pacote é mais eficiênte é mais usada na maioria dos casos.


### 1.3.3 Uma rede de redes 

Para entender a estrura de redes que funciona a internet hoje vamos colocar de forma incremental ou seja vamos adicionar a estrutura de rede formas mais melhoradas de distribuição entre os ISP que fique bom para todos de maneira principalmente econômica e viável.

- Estrutura de rede 1 

todos os ISPs de acesso único se conecta a um único ISP de trânsito global, nesse caso o ISP global é considerado **provedor** e os ISPs de acesso único o **cliente**


![alt text](image-12.png)

- Estrutura de rede 2 

Vendo a lucratividade do modelo surgiriam outros ISP de trãnsito global que tem que se conectar entre si pois os ISP de acesso único podem escolher qual deles pagar uma conexão.

![alt text](image-13.png)





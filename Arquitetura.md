## Hardware
### Leitura e transmissão dos dados

Inicialmente, uma conexão entre os módulos XBee é estabelecida. No carro, o XBee atua como transmissor e, no PC, como receptor. Tudo o que for recebido na entrada serial do XBee do carro será "escrito" na saída serial do XBee do PC.
No carro, os sensores são conectados ao Arduino que, por sua vez, encapsula os dados e, de acordo com protocolo pre-estabelecido, "escreve" os dados na porta serial do módulo XBee. Este transmite sem fio com o protocolo IEEE 802.11 (Wi-Fi), os dados ao XBee do PC. Este XBee está acoplado a um "XBee USB Explorer", conectado a uma porta USB do PC.

Sendo assim, as leituras dos sensores no carro serão recebidas na porta serial USB do computador:

![Arquitetura de Hardware](https://dl.dropbox.com/s/vy3v9qqz6i7cq7w/Arq_hardware.png?dl=0)

### Componentes utilizados

...

## Cliente (software)
### Leitura e atualização dos dados

![Arquitetura do Cliente: Leitura dos dados](https://dl.dropbox.com/s/kr0iucwtuvkvoi7/Arq_softCliente_menor.png?dl=0)

#### Classe ```SerialPortBaja```
A leitura dos dados recebidos na porta USB é executada por um objeto da classe ```SerialPortBaja```. Essa classe foi estendida da original ```SerialPort``` para melhorar o suporte à recepção de dados via porta USB. Toda vez que algum dado se faz disponível no buffer de leitura desse objeto, o evento ```DataReceived``` é disparado que, então, vai ler todos os bytes disponíveis e armazenar em uma fila do tipo ```ConcurrentQueue```. Sendo assim, para ler os dados recebidos é preciso desenfileirar desta fila.

Essa abordagem se fez necessária porque a leitura da porta USB é feita pelo sistema operacional que, por sua vez, passa para a aplicação que está usando essa porta. Devido a forma como essa leitura e repasse é feito no Windows, os bytes vêm fragmentados se lidos um a um. Sendo assim, é preciso ler todos disponíveis no momento de uma só vez. Para mais detalhes, consulte fórums que tratam de leitura de porta serial em Visual C#. (Por exemplo, nessa resposta: [StackOverflow - reading from serial port buffer](http://stackoverflow.com/a/9123280))

#### Classe ```CarConnection```
Esta classe nada mais é do que uma coleção de funções que encapsula a estruturação dos bytes lidos da porta serial em pacotes de dados dos sensores (```SensorsData```). Ela também implementa o protocolo de comunicação, realizando o _handshake_ e verificando se os dados recebidos estão em sincronia (de acordo com o protocolo). Ela também mantém a referência ao objeto ```SerialPortBaja```. Sendo assim, essa classe oculta da interface todo os aspecto da conexão, leitura e interpretação dos bytes recebidos.

#### Classe e Janela ```GravarCorrida```
Exibe os gráficos que representam as medições dos sensores. Utiliza ```CarConnection``` para iniciar e encerrar uma conexão, além de, a um intervalo de tempo definido (150ms), obtém o "próximo pacote" recebido. Ou seja, a cada 150 milisegundos, o ```GravarCorrida``` "pede" do ```CarConnection``` pelo próximo pacote. Este, desenfileira da ```ConcurrentQueue``` (na ```SerialPortBaja```) a quantidade de bytes que compõe um pacote e, então, cria um objeto ```SensorsData``` (pacote) para ser retornado ao ```GravarCorrida```. Finalmente, com o pacote obtido, os dados exibidos são atualizados, tanto no gráfico quanto no "gauge" da temperatura.

#### Classe ```RaceData```
É a classe serializável que encapsula os dados de uma corrida. Isso inclui tanto as medições dos sensores quanto os parâmetros usados na corrida. Durante uma "gravação", um arquivo temporário é criado e atualizado a cada 1 minuto, por segurança. Ao finalizar, o usuário pode escolher entre salvar ou não uma cópia em um lugar por ele determinado.

#### Classe e Janela ```AnalisarCorrida```
Exibe os gráficos de uma corrida salva. Para tanto, ele lê de um arquivo salvo (como descrito acima), e plota o gráfico. É possível rolar para os lados e dar zoom in/out, além de verificar os dados de um ponto específico.
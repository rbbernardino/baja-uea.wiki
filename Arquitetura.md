## Hardware
### Leitura e transmissão dos dados

Inicialmente, uma conexão entre os módulos XBee é estabelecida. No carro, o XBee atua como transmissor e, no PC, como receptor. Tudo o que for recebido na entrada serial do XBee do carro será "escrito" na saída serial do XBee do PC.
No carro, os sensores são conectados ao Arduino que, por sua vez, encapsula os dados e, de acordo com protocolo pre-estabelecido, "escreve" os dados na porta serial do módulo XBee. Este transmite sem fio com o protocolo IEEE 802.11 (Wi-Fi), os dados ao XBee do PC. Este XBee está acoplado a um "XBee USB Explorer", conectado a uma porta USB do PC.

Sendo assim, as leituras dos sensores no carro serão recebidas na porta serial USB do computador:

![Arquitetura de Hardware](https://dl.dropbox.com/s/vy3v9qqz6i7cq7w/Arq_hardware.png?dl=0)
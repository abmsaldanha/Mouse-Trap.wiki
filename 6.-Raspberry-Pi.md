O _Raspberry Pi_ tem ligada a si uma câmara, é o componente responsável por tirar as fotografias após a receção de informação de deteção proveniente do _Arduino_. Também estabelece comunicação com o _smartphone_ _Android_ de forma a enviar-lhe todas as informações necessárias. Esta comunicação é feita com base em pedidos e respostas HTTP, através da _Firebase_. O _Raspberry Pi_ também é o responsável por receber instruções provenientes do _Android_ e enviá-las para o _Arduino_ através de um cabo USB. Podemos dizer que funciona como um intermediário entre o componente _Arduino_ e o componente _Android_.

Funciona como um intermediário para estabelecer a comunicação entre o Arduino e o utilizador do smartphone Android. Esta comunicação é feita através de comunicações HTTP, através da firebase. Também estabelece comunicação com o Arduino através de um cabo USB, de maneira a enviar-lhe e a receber instruções. 

## Código desenvolvido no componente _Raspberry Pi_

O código relativo ao _Raspberry Pi_ está presente num ficheiro Python com o nome de <qualquercena.py> no qual é usada a biblioteca _Pyrebase_ (https://github.com/thisbejim/Pyrebase) para facilitar na comunicação com a _Firebase_. Neste script são então criadas 2 _threads_ para as quais uma vai estar à espera de alterações vindas da _Firebase_ através da chamada à **firebase.database().stream(stream_handler)**, e a outra _thread_ estará à espera de comunicação vinda do _Arduino_.

### Funções

**take_picture():** Esta função trata de tirar uma fotografia com a câmara do _Raspberry Pi_ e armazená-la em memória para ser depois enviada para a _Firebase_.

**stream_handler(message):** Este será o _listener_ responsável por reagir às alterações feitas na _Firebase_.

**arduino_listener():** Este _listener_ estará às escuta de comunicações feitas pelo _Arduino_ através da porta USB pelo qual estarão ligados.

**message_arduino():** Função responsável pelo envio de mensagens para o _Arduino_, para que este saiba quando abrir ou fechar a armadilha.

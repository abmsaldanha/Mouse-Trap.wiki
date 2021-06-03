O Raspberry Pi tem ligada a si uma câmara, e é o responsável componente responsável por tirar as fotografias. Funciona como um servidor para estabelecer a comunicação entre o Arduíno e o utilizador do smartphone Android. Esta comunicação é feita através de comunicações HTTP, dessa forma, vamos utilizar a Firebase. Também estabelece comunicação com o Arduíno através de um cabo USB, de maneira a enviar-lhe e a receber instruções. 

# Organizacao do codigo

O código relativo ao RPi está presente num ficheiro Python com o nome de <qualquercena.py> no qual é usada a biblioteca Pyrebase (https://github.com/thisbejim/Pyrebase) para facilitar na comunicação com a firebase. Neste script são então criadas 2 threads para as quais uma vai estar à espera de alterações vindas da firebase através da chamada à firebase.database().stream(stream_handler), e a outra thread estará à espera de comunicação vinda do arduino.

# Funcoes

**take_picture()** : Esta função trata de tirar uma fotografia com a camara do RPi e armazena-la em memória para ser depois enviada para a firebase.

**stream_handler(message)** : Este será o listener responsavel por reagir às alterações feitas na firebase.

**arduino_listener()** : Este listener estará às escuta de communicações feitas pelo arduino através da porta USB pelo qual estarão ligados.

**message_arduino()** : Função responsável pelo envio de mensagens para o arduino, para que este saiba quando abrir ou fechar a armadilha.

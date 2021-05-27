## Componentes e interações no sistema
### Arduíno
O Arduíno é o responsável pela deteção do rato através do sensor de movimento ao qual está ligado fisicamente, e por fechar a porta da armadilha através de um motor, caso algo seja detetado pelo sensor. Este componente deve cumprir os seguintes requisitos:
* O sensor deve ser capaz de detetar algo dentro da armadilha em menos de 2 segundos.
* O motor deve ser capaz de fechar a porta em menos de 3 segundos.
* O sistema deve fechar automaticamente a porta da armadilha se o utilizador não responder no prazo de 5 segundos.  


A comunicação entre o Arduíno e o Raspberry Pi é feita a partir de um cabo USB. Quando algo é detetado pelo sensor de movimento o Arduíno envia informações para o Raspberry Pi e recebe uma resposta que influencia as tarefas de ambos, logo podemos dizer que a comunicação entre ambos é bidirecional.

### Raspberry Pi
O Raspberry Pi tem ligada a si uma câmara, e é o responsável por tirar as fotografias. Funciona como um servidor para estabelecer a comunicação entre o Arduíno e o utilizador do smartphone Android. Esta comunicação é feita através de comunicações HTTP, dessa forma, vamos utilizar o Firebase para armazenar a informação de todas as ratoeiras, tal como as fotografias tiradas pelo Raspberry Pi no momento da deteção por parte do sensor, e o estado das ratoeiras (aberta/fechada). Também estabelece comunicação com o Arduíno através de um cabo USB, de maneira a enviar-lhe e a receber instruções. 
### Android
O smartphone Android comunica com o Raspberry Pi, através de comunicações HTTP (comunicação bidirecional), mais concretamente, através do Firebase. O Android possui uma aplicação onde vai receber um alarme juntamente com uma fotografia capturada pelo Raspberry Pi. Nesta aplicação o utilizador tem a capacidade de controlar mais do que uma ratoeira. O utilizador tem também a possibilidade de verificar o estado da armadilha em qualquer momento, uma vez que esta informação esta armazenada na Firebase Realtime Database, enviar instruções de fecho ou abertura da porta consoante o pretendido, para o Raspberry Pi, que de seguida envia para o Arduíno e vai ativar o motor ligado ao mesmo e a porta da armadilha.

### Diagrama de Componentes de Hardware
![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/diagrama%20de%20componentes%20hardware.png)

Como suporte básico do nosso sistema temos o Arduíno que está ligado fisicamente ao sensor de movimento e ao motor que controla a porta. Sempre que existir movimento dentro da caixa o sensor comunica um alerta ao Arduíno que, por sua vez, transmite o aviso ao Raspberry Pi através de uma ligação física, um cabo USB, o Raspberry Pi após receber este aviso requer uma imagem da câmara à qual se encontra ligado.  De modo ao utilizador poder receber uma ou mais notificações de armadilhas distintas no seu smartphone, e por uma questão de prática, a comunicação entre o Raspberry Pi e o Android será por ligações sem-fios através de Wi-Fi. Assim, entre o servidor hospedado no Raspberry Pi e o dispositivo Android, o protocolo utilizado para a comunicação 
será com base nos pedidos e respostas HTTP. Através destas ligações tanto é possível que o sistema abra e feche a armadilha caso o sensor detete movimento na caixa,  como pelo utilizador caso este a pretenda fechar/abrir.

### Diagrama de colaboração de componentes de Software
![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/diagrama%20de%20colaboracao%20de%20componentes%20de%20software.png)

O Diagrama de Software, apresenta o fluxo do projeto desde a deteção de movimento, à comunicação com o utilizador e o controlo do estado da armadilha (aberta/fechada). Todos estes eventos estão interligados através de ligações físicas, exceto as ligações que lidam com o Firebase DB (ligação entre o Raspberry Pi e o Android) que serão através de Wi-Fi por pedidos HTTP.



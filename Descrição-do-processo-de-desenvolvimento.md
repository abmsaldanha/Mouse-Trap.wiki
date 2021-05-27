# Mouse Trap
##  Descrição e objetivos do projeto
O nosso projeto denominado Mouse Trap, tem como objetivo a construção de uma ratoeira automatizada, que permitirá realizar a captura de um rato, fotografar a mesma e posteriormente enviar a fotografia com o alarme para o smartphone Android do proprietário da armadilha. O utilizador também poderá controlar se a ratoeira permanece aberta ou é fechada, através do seu smartphone. Para as ratoeiras vamos utilizar caixas transparentes, o que vai facilitar tirar fotografias de fora das caixas. Cada uma vai estar ligada a um Arduino, responsável por interagir com o motor servo que controla a porta, e com o sensor de movimentos para detetar o rato. Os Raspberry Pi, responsáveis por tirar as fotografias, funcionarão como um servidor para estabelecer a comunicação entre o Arduino e o utilizador/smartphone. Posto isto, o smartphone será o dispositivo onde o utilizador irá receber as fotografias e controlar a abertura e o fecho das armadilhas através de comunicações HTTP com os Raspberry Pi. Para este processo, vamos utilizar a Firebase para armazenar a informação de todas as ratoeiras e como auxílio no desenvolvimento da aplicação Android.

## Timeline prevista
![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/diagrama%20de%20gantt.png)

## Estado do Desenvolvimento
| **Tarefa**  | **Início** | **Fim**  | **Responsável** | **Estado** |
| :--- | ------------- | ------------- | ------------- | ------------- |
| **Planeameto Inicial**  | 01/03/21  | 22/03/21  | Todos os membros  | 100% | 
| Estudos preliminares  | 01/03/21  | 15/03/21  | Todos os membros | 100% |
| Estudo tecnológico sobre ferramentas a utilizar | 01/03/21 | 22/03/21 | Todos os membros| 100% |
| Aquisição de hardware  | 15/03/21 | 22/03/21  | Todos os membros  | 100% | 
| Entrega do relatório do planeamento inicial  | 15/03/21  | 22/03/21  | Todos os membros  | 100% |
| **Arduíno** | ------------- | ------------- | ------------- | ------------- |
| Integração do Arduino com as caixas | Content Cell  | Content Cell  | Pedro Cardoso  | Second Header | 
| Integração do sensor de    movimento  | Content Cell  | Content Cell  | Pedro Cardoso  | Second Header |
| Preparação da colaboração entre o sensor de movimento e o mecanismo de fecho da ratoeira | ------------- | ------------- | Pedro Cardoso | ------------- |
| **Raspberry Pi**  | Content Cell  | Content Cell  | Daniel Rangel  | Second Header | 
| Comunicação com o Arduíno  | Content Cell  | Content Cell  | Daniel Rangel  | Second Header |
| Integração da câmara com o Raspberry Pi | ------------- | ------------- | Daniel Rangel | ------------- |
| Testagem dos componentes  | Content Cell  | Content Cell  | Daniel Rangel  | Second Header | 
| **Android**  | Content Cell  | Content Cell  | Content Cell  | Second Header |
| Comunicação com o Raspberry Pi | ------------- | ------------- | Pedro Antunes | ------------- |
| Interface gráfica da aplicação  | 10/05/21  | 30/05/21  | Pedro Antunes  | 100% | 
| Desenvolvimento das funções técnicas para o projeto  | Content Cell  | Content Cell  | Pedro Antunes  | Second Header |
| **Documentação** | 15/03/21 | 30/05/21 | Ana Saldanha | 100% |

## Causas de atrasos/avanços no desenvolvimento do projeto
Tivemos alguns problemas no desenvolvimento do projeto, devido contratempos externos ao grupo, como o período de exames que interrompeu as aulas durante parte do mês de abril e ao atraso e indisponibilidade de certos materiais necessários a uma primeira fase do projeto como as ratoeiras, os sensores de movimento, o planeamento inicial sofreu alterações de forma a realizarmos as tarefas que eram possíveis para que o projeto fosse evoluindo.

## Componentes e interações no sistema
### Arduíno
O Arduíno é o responsável pela deteção do rato através do sensor de movimento ao qual está ligado fisicamente, e por fechar a porta da armadilha através de um motor, caso algo seja detetado pelo sensor.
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






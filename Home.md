# Mouse Trap
###  Descrição e objetivos do projeto
***
O nosso projeto denominado Mouse Trap, tem como objetivo a construção de uma ratoeira automatizada, que permitirá realizar a captura de um rato, fotografar a mesma e posteriormente enviar a fotografia com o alarme para o smartphone Android do proprietário da armadilha. O utilizador também poderá controlar se a ratoeira permanece aberta ou é fechada, através do seu smartphone. Para as ratoeiras vamos utilizar caixas transparentes, o que vai facilitar tirar fotografias de fora das caixas. Cada uma vai estar ligada a um Arduino, responsável por interagir com o motor servo que controla a porta, e com o sensor de movimentos para detetar o rato. Os Raspberry Pi, responsáveis
por tirar as fotografias, funcionarão como um servidor para estabelecer a comunicação entre o Arduino e o utilizador/smartphone. Posto isto, o smartphone será o dispositivo onde o utilizador irá receber as fotografias e controlar a abertura e o fecho das armadilhas através de comunicações HTTP com os Raspberry Pi. Para este processo, vamos utilizar a Firebase para armazenar a informação de todas as ratoeiras e como auxílio no desenvolvimento da aplicação Android. Ao longo deste documento, apresentamos os requisitos e o custo esperado, o planeamento de tarefas e diagramas de hardware, software e de estados para este projeto.

### Timeline prevista
***
* **Planeamento inicial**
   * Estudos preliminares: 1 Mar - 15 Mar
   * Estudo Tecnológico sobre ferramentas a utilizar: 1 Mar - 15 Mar
   * Aquisição de Hardware: 15 Mar - 22 Mar
   * Entrega do relatório de planeamento inicial: 15 Mar - 22 Mar
* **Arduino**
   * Integração do Arduino com as caixas: 22 Mar - 29 Mar
   * Integração do sensor de movimento: 29 Mar - 5 Abr
   * Preparação da colaboração entre o sensor de movimento e o mecanismo de fecho da ratoeira: 29 Mar - 12 Abr
  * **Raspberry Pi**
   * Comunicação com o Arduino: 12 Abr - 26 Abr
   * Integração da câmara com o Raspberry Pi: 19 Abr - 3 Mai
   * Testagem dos Componentes: 3 Mai - 10 Mai
 * **Android**
   * Comunicação com o Raspberry Pi: 3 Mai - 17 Mai
   * Interface gráfica da aplicação: 10 Mai - 24 Mai
   * Desenvolvimento das funções técnicas para o projeto: 24 Mai - 30 Mai
* **Documentação: 15 Mar - 30 Mai**

### Estado do Desenvolvimento
***


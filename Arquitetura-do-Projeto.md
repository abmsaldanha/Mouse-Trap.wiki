Nesta secção são apresentadas todas as funcionalidades do projeto através de diagramas para uma melhor compreensão do mesmo.

### **Diagrama de Componentes de Hardware**

![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/diagrama%20de%20componentes%20hardware.png)

Como suporte básico do nosso sistema temos o Arduíno que está ligado fisicamente ao sensor de movimento e ao motor que controla a porta. Sempre que existir movimento dentro da caixa o sensor comunica um alerta ao Arduíno que, por sua vez, transmite o aviso ao Raspberry Pi através de uma ligação física, um cabo USB, o Raspberry Pi após receber este aviso requer uma imagem da câmara à qual se encontra ligado.  

De modo ao utilizador poder receber uma ou mais notificações de armadilhas distintas no seu smartphone, e por uma questão de prática, a comunicação entre o Raspberry Pi e o Android será por ligações sem fios através de Wi-Fi. Assim, entre o servidor hospedado no Raspberry Pi e o dispositivo Android, o protocolo utilizado para a comunicação será com base nos pedidos e respostas HTTP. Através destas ligações tanto é possível que o sistema abra e feche a armadilha caso o sensor detete movimento na caixa, como pelo utilizador caso este a pretenda fechar/abrir.  

### **Diagrama de Colaboração de Componentes de Software**

![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/diagrama%20de%20colaboracao%20de%20componentes%20de%20software.png)

O Diagrama de Software, apresenta o fluxo do projeto desde a deteção de movimento, à comunicação com o utilizador e o controlo do estado da armadilha (aberta/fechada). Todos estes eventos estão interligados através de ligações físicas, exceto as ligações que lidam com o Firebase DB (ligação entre o Raspberry Pi e o Android) que serão através de Wi-Fi por pedidos HTTP.

### **Diagrama de Colaboração de Estados**
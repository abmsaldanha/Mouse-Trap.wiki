A comunicação feita entre o servidor hospedado no Raspberry Pi e o dispositivo Android é feita através de um protocolo baseado em pedidos e respostas HTTP, mais especificamente a Realtime Database Firebase. A imagem representada abaixo corresponde à Realtime Database do nosso projeto.

![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/firebase.png)

O utilizador controla duas ratoeiras com os id's: **-Madg32Ss6ZrU3MQI34l** e **-MbDEvGfJY_Wjv8Ovyij**. 
Cada uma delas possui:
* **date:** corresponde à ultima atualização realizada.
* **name:** corresponde ao nome da ratoeira.
* **status:** corresponde ao estado da ratoeira (open/close/detected). Detected corresponde ao estado em que o sensor deteta movimento.
* **statusImage:** corresponde ao nome da fotografia armazenada na storage da firebase.

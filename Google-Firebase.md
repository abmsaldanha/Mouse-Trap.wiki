A comunicação feita entre o _Raspberry Pi_ e o dispositivo _Android_ é feita através de um protocolo baseado em pedidos e respostas HTTP, mais especificamente a _Realtime Database_ da _Firebase_. A imagem representada abaixo corresponde à _Realtime Database_ do nosso projeto.

![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/firebase%20com%20legenda.png)

O utilizador controla duas ratoeiras com os _id's_: **-Madg32Ss6ZrU3MQI34l** e **-MbDEvGfJY_Wjv8Ovyij**. 
Cada uma delas possui:
* **_date_:** corresponde à ultima atualização realizada.
* **_name_:** corresponde ao nome da ratoeira.
* **_status_:** corresponde ao estado da ratoeira (_open_/_close_/_detected_). _Detected_ corresponde ao estado em que o sensor deteta movimento.
* **_statusImage_:** corresponde ao nome da fotografia armazenada na _storage_ da _Firebase_.

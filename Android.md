O smartphone Android comunica com o Raspberry Pi, através de comunicações HTTP, mais concretamente, através da Firebase. O Android possui uma aplicação onde vai receber um alarme juntamente com uma fotografia capturada pelo Raspberry Pi. 

Nesta aplicação o utilizador tem a capacidade de controlar mais do que uma ratoeira. O utilizador tem também a possibilidade de verificar o estado da armadilha em qualquer momento, uma vez que esta informação esta armazenada na Firebase Realtime Database, enviar instruções de fecho ou abertura da porta consoante o pretendido, para o Raspberry Pi, que de seguida envia para o Arduino e vai ativar o motor ligado ao mesmo e a porta da armadilha.

* Ficheiros de configuração da aplicação Android (/MouseTrapApplication/ && /MouseTrapApplication/app/ ): 



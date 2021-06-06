O componente _Arduino_ é o responsável pela deteção do rato através do sensor de movimento ao qual está ligado fisicamente, e pela gestão do motor servo instalado na porta da armadilha. A comunicação entre o _Arduino_ e o _Raspberry Pi_ é feita a partir de um cabo USB. Quando algo é detetado pelo sensor de movimento, o _Arduino_ envia informações para o _Raspberry Pi_ e recebe uma resposta que influencia as tarefas de ambos, assim podemos dizer que a comunicação entre ambos é bidirecional.

## Código desenvolvido no componente _Arduino_

O código relativo ao controlo da armadilha através do motor servo e a deteção de movimento com os seus sensores é realizado no ficheiro "mousetrap_arduino.ino", no qual começa com a chamada do **Setup()** para a configuração inicial do motor, sensor e conexão USB ao _Raspberry Pi_.
De seguida este entra no seu ciclo principal **Loop()**, onde vai correr a maior parte do programa.

### Funções

**closeDoor():** Função responsável por fechar a porta através de um ciclo que fecha continuamente a cada iteração.

**openDoor():** Função responsável por abrir a porta através de um ciclo que abre continuamente a cada iteração.

**isOpen():** Função que retorna _true_ se a porta estiver aberta e _false_ caso contrário.

**resetFlags():** Função que ira retornar diferentes _flags_ para o seu estado de origem.

**gotResponse():** Função usada para confirmar se o utilizador enviou uma mensagem durante o período entre _detected_ e o seu _timeout_.


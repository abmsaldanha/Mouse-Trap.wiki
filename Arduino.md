O componente Arduino é o responsável pela deteção do rato através do sensor de movimento ao qual está ligado fisicamente, e por fechar a porta da armadilha através de um motor, caso algo seja detetado pelo sensor. 

A comunicação entre o Arduino e o Raspberry Pi é feita a partir de um cabo USB. Quando algo é detetado pelo sensor de movimento o Arduino envia informações para o Raspberry Pi e recebe uma resposta que influencia as tarefas de ambos, assim podemos dizer que a comunicação entre ambos é bidirecional.
***


###  Funções

**closeDoor()** 

Função responsável por fechar a porta através de um ciclo que fecha continuamente a cada iteração.

**openDoor()**

Função responsável por abrir a porta através de um ciclo que abre continuamente a cada iteração.

**isOpen()**

Função que retorna _true_ se a porta estiver aberta e _false_ caso contrário.


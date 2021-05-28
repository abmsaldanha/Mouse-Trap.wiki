### **Arduino**

O componente Arduino é o responsável pela deteção do rato através do sensor de movimento ao qual está ligado fisicamente, e por fechar a porta da armadilha através de um motor, caso algo seja detetado pelo sensor. Este componente deve cumprir os seguintes requisitos:
* O sensor deve ser capaz de detetar algo dentro da armadilha em menos de 2 segundos.
* O motor deve ser capaz de fechar a porta em menos de 3 segundos.
* O sistema deve fechar automaticamente a porta da armadilha se o utilizador não responder no prazo de 5 segundos.  

A comunicação entre o Arduino e o Raspberry Pi é feita a partir de um cabo USB. Quando algo é detetado pelo sensor de movimento o Arduino envia informações para o Raspberry Pi e recebe uma resposta que influencia as tarefas de ambos, assim podemos dizer que a comunicação entre ambos é bidirecional.



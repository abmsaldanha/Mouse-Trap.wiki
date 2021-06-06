O _smartphone Android_ possui uma aplicação na qual vai receber um alarme juntamente com uma fotografia capturada pelo _Raspberry Pi_. A comunicação entre estes dois componentes é feita através da Base de Dados da _Firebase_. Através desta aplicação o utilizador tem a capacidade de controlar mais do que uma ratoeira. Também tem a possibilidade enviar pedidos de verificação do estado da armadilha e solicitar uma fotografia em qualquer momento, uma vez que estas informações estão armazenadas na _Realtime Database_ da Firebase_. Pode também enviar instruções de fecho ou abertura da porta consoante o prentendido para o _Raspberry Pi_, que de seguida as envia para o _Arduino_.

## Código desenvolvido no componente _Android_

**Ficheiros de configuração da aplicação _Android_ (/MouseTrapApplication/ && /MouseTrapApplication/app/ ):** 
* Build.gradle (Project: MouseTrap_Application)
* Build.gradle (Module: MouseTrap_Application)

**Ficheiro de configuração da _Firebase_ (/MouseTrapApplication/app/):**
* google-services.json

**Layouts (/MouseTrapApplication/app/src/main/res/layout/):**
* **Activity_main.xml:** Interface da atividade principal.
* **List_row.xml:** Interface da lista utilizada na atividade principal.
* **Activity_trap_mouse.xml:** Interface da atividade referente às ratoeiras.

**Drawable (/MouseTrapApplication/app/src/main/res/drawable/):**
* **Ic_noun_mouse_trap_153423.xml:** Icon da aplicação.
* **Closed_cage.png & opened_cage.png**: Imagens de inserção na lista da atividade principal.
* **Loading.png:** Imagem para servir de apresentação enquanto as imagens da _Storage_ não estão sincronizadas. 

**Manifests (/MouseTrapApplication/app/src/main/):**
* **AndroidManifest.xml:** Identificação da aplicação (permissões utilizadas, aplicações utilizadas, etc).

**Implementação do Aplicativo (/MouseTrapApplication/app/src/main/java/com.mousetrapapplication/):** 
* **TrapStatus:** Classe para serializar os objetos provenientes da _Firebase_.
* **TrapAdapter:** 
   * Classe para Adaptar a Lista exibida na atividade principal.
   * Função **getView()** define os campos e as imagens referentes a cada item da lista.
* **MainActivity:**
   * Variável global **myRef**: contém a referência à _Realtime Database_ da _Firebase_
   * Variável global **trapList**: corresponde ao _widget_ **Listview** da interface.
   * Variável global **notificationManager**: corresponde ao canal de notificações utilizado no _Android_.
   * Variável **myTrapAdapter**: é uma instância da classe **TrapAdapter** e é o adaptador da variável **trapList**.
   * **trapList.SetOnItemClickListener():** Chama a função **sendTrap()** com a posição do item da lista.
   * **sendTrap():** Abre uma nova atividade referente à ratoeira escolhida da lista.
   * **myRef.addChildEventListener():**
         
        * Implementa os métodos para fazer a leitura dos dados que estão na referência da base de dados **myRef**.
        * **onChildAdded():** Inicia ou adiciona novos dados.

            * Serialização dos dados para uma instância da classe. **TrapStatus**
            
            * Quando os dados são atualizados é criado uma notificação para alertar o utilizador.

        * **onChildRemoved():** remove dados existentes.
        * **onChildMoved():** modificação do caminho dos dados na _Firebase_.
    
   * **createNotificationManager()**

        * Cria um canal de notificações no aplicativo _Android_.
        * Utiliza esse canal para ser o canal de notificações referente à variável global **notificationManager**.

   * **addNotification()**

        * Cria uma nova notificação no canal criado sobre a variável **notificationManager**.

* **DisplayTrapActivity:**
   * Atividade chamada quando clicam numa ratoeira que está na lista de ratoeiras ou então quando clicam numa notificação gerada por alguma alteração dos dados de uma ratoeira.

   * Variável global **myRef**: Contém a referência à _Realtime Database_ da _Firebase_.

   * Variável global **storageReference**: Contém a referência ao _Storage_ da _Firebase_.

   * Variável **trapRef** contém a referência com o identificador da ratoeira.

   * Variável **button_show_mouse_trap** refere-se ao _widget_ **Button** para lançar um pedido de foto da ratoeira.

   * Variável **button_open_close** refere-se ao _widget_ **Button** para lançar um pedido de fecho/abertura da ratoeira.
     
   * **trapRef.addValueEventListener():**
  
        * Implementa os métodos para fazer a leitura dos dados que estão na referência da base de dados **trapRef** através do método **onDataChange()**:

          * Serialização dos dados para _Strings_ de cada campo que define uma ratoeira.

          * No campo **“status”** definimos o texto referente ao botão para modificar o estado da ratoeira e o texto referente ao estado atual da ratoeira.

          * No campo **“date”** definimos o texto referente à data da última movimentação que ocorreu na ratoeira.

          * No campo **“statusImage”** fazemos referência à imagem na _Storage_ da _Firebase_.

          * Criamos um ficheiro temporário com a função File.createTempFile().

          * Vamos buscar esse ficheiro à _Storage_ com a função storageReference.getFile().addOnSuccessListener().

          * Dentro da implementação da função **addOnSuccesListener()** passamos a imagem do _Storage_ para bytes e com estes bytes, conseguimos assim mostrar a imagem no _widget_ **ImageView status_image**.

    * **Button_show_mouse_trap.setOnClickListener():**

        * Modificamos o campo **“statusImage”** na _Firebase_ para 11111 para que o _Raspberry Pi_ detete este valor e tire uma foto em tempo real à ratoeira em questão.

        * Modificamos o campo **“status”** na _Firebase_ para fazermos com que a ratoeira feche ou abra consoante o seu estado anterior. A interface gráfica é atualiza com os dados que modificados na _Firebase_. 

   * **Button_open_close.setOnClickListener():**
      
      * Modificamos o campo **“status”** na _Firebase_ para fazermos com que a ratoeira feche ou abra consoante o seu estado anterior. A interface gráfica é atualiza com os dados que modificados na _Firebase_. 
      
       

     
     
      
   




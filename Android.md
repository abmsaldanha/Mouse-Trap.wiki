O smartphone Android comunica com o Raspberry Pi, através de comunicações HTTP, mais concretamente, através da Firebase. O Android possui uma aplicação onde vai receber um alarme juntamente com uma fotografia capturada pelo Raspberry Pi. 

Nesta aplicação o utilizador tem a capacidade de controlar mais do que uma ratoeira. O utilizador tem também a possibilidade de verificar o estado da armadilha em qualquer momento, uma vez que esta informação esta armazenada na Firebase Realtime Database, enviar instruções de fecho ou abertura da porta consoante o pretendido, para o Raspberry Pi, que de seguida envia para o Arduino e vai ativar o motor ligado ao mesmo e a porta da armadilha.

## Código desenvolvido no componente Android

**Ficheiros de configuração da aplicação Android (/MouseTrapApplication/ && /MouseTrapApplication/app/ ):** 
* Build.gradle (Project: MouseTrap_Application)
* Build.gradle (Module: MouseTrap_Application)

**Ficheiro de configuração da Firebase (/MouseTrapApplication/app/):**
* google-services.json

**Layouts (/MouseTrapApplication/app/src/main/res/layout/):**
* **Activity_main.xml:** Interface da atividade principal.
* **List_row.xml:** Interface da lista utilizada na atividade principal.
* **Activity_trap_mouse.xml:** Interface da atividade referente às ratoeiras.

**Drawable (/MouseTrapApplication/app/src/main/res/drawable/):**
* **Ic_noun_mouse_trap_153423.xml:** Icon da aplicação.
* **Closed_cage.png & opened_cage.png**: Imagens de inserção na lista da atividade principal.
* **Loading.png:** Imagem para servir de apresentação enquanto as imagens da Storage não estão sincronizadas. 

**Manifests (/MouseTrapApplication/app/src/main/):**
* **AndroidManifest.xml:** Identificação da aplicação (permissões utilizadas, aplicações utilizadas, etc).

**Implementação do Aplicativo (/MouseTrapApplication/app/src/main/java/com.mousetrapapplication/):** 
* **TrapStatus:** Classe para serializar os objetos provenientes da Firebase.
* **TrapAdapter:** 
   * Classe para Adaptar a Lista exibida na atividade principal.
   * Função **getView()** define os campos e as imagens referentes a cada item da lista.
* **MainActivity:**
   * Variável global **myRef**: contém a referência à Realtime Database. Firebase
   * Variável global **trapList**: corresponde ao widget **Listview** da interface.
   * Variável global **notificationManager**: corresponde ao canal de notificações utilizado no android.
   * Variável **myTrapAdapter**: é uma instância da classe **TrapAdapter** e é o adaptador da variável **trapList**.
   * **trapList.SetOnItemClickListener():** Chama a função **sendTrap()** com a posição do item da lista.
   * **sendTrap():** Abre uma nova atividade referente à ratoeira escolhida da lista.
   * **myRef.addChildEventListener():**
         
        * Implementa os métodos para fazer a leitura dos dados que estão na referência da base de dados **myRef**.
        * **onChildAdded():** Inicia ou adiciona novos dados.

            * Serialização dos dados para uma instância da classe. **TrapStatus**
            
            * Quando os dados são atualizados é criado uma notificação para alertar o utilizador.

        * **onChildRemoved():** remove dados existentes.
        * **onChildMoved():** modificação do caminho dos dados na Firebase.
    
   * **createNotificationManager()**

        * Cria um canal de notificações no aplicativo android.
        * Utiliza esse canal para ser o canal de notificações referente à variável global **notificationManager**.

   * **addNotification()**

        * Cria uma nova notificação no canal criado sobre a variável **notificationManager**.

* **DisplayTrapActivity:**
   * Atividade chamada quando clicam numa ratoeira que está na lista de ratoeiras ou então quando clicam numa notificação gerada por alguma alteração dos dados de uma ratoeira.

   * Variável global **myRef**: Contém a referência à Realtime Database Firebase.

   * Variável global **storageReference**: Contém a referência ao Storage da Firebase.

   * Variável **trapRef** contém a referência com o identificador da ratoeira

   * Variável **button_show_mouse_trap** refere-se ao widget **Button** para lançar um pedido de foto da ratoeira.

   * Variável **button_open_close** refere-se ao widget **Button** para lançar um pedido de fecho/abertura da ratoeira.
     
   * **trapRef.addValueEventListener():**
  
        * Implementa os métodos para fazer a leitura dos dados que estão na referência da base de dados **trapRef** através do método **onDataChange()**:

          * Serialização dos dados para Strings de cada campo que define uma ratoeira.

          * No campo **“status”** definimos o texto referente ao botão para modificar o estado da ratoeira e o texto referente ao estado atual da ratoeira.

          * No campo **“date”** definimos o texto referente à data da última movimentação que ocorreu na ratoeira.

          * No campo **“statusImage”** fazemos referência à imagem na Storage da Firebase.

          * Criamos um ficheiro temporário com a função File.createTempFile().

          * Vamos buscar esse ficheiro à Storage com a função storageReference.getFile().addOnSuccessListener().

          * Dentro da implementação da função **addOnSuccesListener()** passamos a imagem do Storage para bytes e com estes bytes, conseguimos assim mostrar a imagem no widget **ImageView status_image**.

    * **Button_show_mouse_trap.setOnClickListener():**

        * Modificamos o campo **“statusImage”** na Firebase para 11111 para que o Raspberry Pi detete este valor e tire uma foto em tempo real à ratoeira em questão.

        * Modificamos o campo **“status”** na Firebase para fazermos com que a ratoeira feche ou abra consoante o seu estado anterior. A interface gráfica é atualiza com os dados que modificados na Firebase. 

   * **Button_open_close.setOnClickListener():**
      
      * Modificamos o campo **“status”** na Firebase para fazermos com que a ratoeira feche ou abra consoante o seu estado anterior. A interface gráfica é atualiza com os dados que modificados na Firebase. 
      
       

     
     
      
   




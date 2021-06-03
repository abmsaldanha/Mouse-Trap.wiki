O smartphone Android comunica com o Raspberry Pi, através de comunicações HTTP, mais concretamente, através da Firebase. O Android possui uma aplicação onde vai receber um alarme juntamente com uma fotografia capturada pelo Raspberry Pi. 

Nesta aplicação o utilizador tem a capacidade de controlar mais do que uma ratoeira. O utilizador tem também a possibilidade de verificar o estado da armadilha em qualquer momento, uma vez que esta informação esta armazenada na Firebase Realtime Database, enviar instruções de fecho ou abertura da porta consoante o pretendido, para o Raspberry Pi, que de seguida envia para o Arduino e vai ativar o motor ligado ao mesmo e a porta da armadilha.

**Ficheiros de configuração da aplicação Android (/MouseTrapApplication/ && /MouseTrapApplication/app/ ):** 
* Build.gradle (Project: MouseTrap_Application)
* Build.gradle (Module: MousTrap_Application)

**Ficheiro de configuração da Firebase (/MouseTrapApplication/app/):**
* google-services.json

**Layouts (/MouseTrapApplication/app/src/main/res/layout/):**
* Activity_main.xml: Interface da atividade principal
* List_row.xml: Interface da lista utilizada na atividade principal
* Activity_trap_mouse.xml: Interface da atividade referente às ratoeiras

**Drawable (/MouseTrapApplication/app/src/main/res/drawable/):**
* Ic_noun_mouse_trap_153423.xml: Icon da aplicação
* Closed_cage.png & opened_cage.png: Imagens de inserção na lista da atividade principal
*Loading.png: Imagem para servir de apresentação enquanto as imagens da Storage não estão sincronizadas. 

**Manifests (/MouseTrapApplication/app/src/main/):**
* AndroidManifest.xml: Identificação da aplicação (permissões utilizadas, aplicações utilizadas, etc)

**Implementação do Aplicativo (/MouseTrapApplication/app/src/main/java/com.mousetrapapplication/):** 
* TrapStatus: Classe para serializar os objetos provenientes da Firebase
* TrapAdapter: 
   * Classe para Adaptar a Lista exibida na atividade principal
   * Função **getView()** define os campos e as imagens referentes a cada item da lista.
* MainActivity:
   * Variável global myRef contém a referência à Realtime Database Firebase
   * Variável global trapList corresponde ao widget Listview da interface
   * Variável global notificationManager corresponde ao canal de notificações utilizado no android
   * Variável myTrapAdapter é uma instância da classe TrapAdapter e é o adaptador da variável trapList
   * trapList.SetOnItemClickListener()
   
     
      
   




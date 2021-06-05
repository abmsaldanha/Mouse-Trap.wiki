| **Fases do projeto**  | **Início** | **Fim**  | **Responsável** | **Estado** |
| :--- | ------------- | ------------- | ------------- | ------------- |
| **Planeameto Inicial**  | **01/03/21**  | **15/05/21**  | **Todos os membros**  | **Concluída** | 
| Estudos preliminares  | 01/03/21  | 15/03/21  | Todos os membros | Concluída |
| Estudo tecnológico sobre ferramentas a utilizar | 01/03/21 | 22/03/21 | Todos os membros| Concluída|
| Aquisição de _hardware_  | 15/03/21 | 15/05/21  | Todos os membros  | Concluída | 
| Entrega do relatório do planeamento inicial  | 15/03/21  | 22/03/21  | Todos os membros  | Concluída |
| **_Arduino_** | **03/05/21** | **24/05/21** | **Pedro Cardoso** | **Concluída** |
| Integração do _Arduino_ com as caixas (já incluem o motor) | 03/05/21  | 04/05/21  | Pedro Cardoso  | Concluída | 
| Integração do _Arduino_ com o sensor de movimento  | 15/05/21  | 16/05/21  | Pedro Cardoso  | Concluída |
| Preparação da colaboração entre o sensor de movimento e o mecanismo de fecho da ratoeira | 16/05/21 | 24/05/21 | Pedro Cardoso | Concluída |
| **_Raspberry Pi_**  | **03/05/21**  | **20/05/21**  | **Daniel Rangel**  | **Concluída** | 
| Integração da câmara com o _Raspberry Pi_ | 03/05/21 | 04/05/21 | Daniel Rangel e Pedro Cardoso  | Concluída |
| Comunicação com o _Arduino_ | 05/05/21 | 17/05/21  | Daniel Rangel | Concluída |
| Testagem dos componentes  | 06/05/21  | 20/05/21  | Daniel Rangel  | Concluída | 
| **Android**  | **03/05/21**  | **31/05/21**  | **Pedro Antunes** | **Concluída** |
| Comunicação com o _Raspberry Pi_, através da _Firebase_ | 04/05/21 | 15/05/21 | Pedro Antunes, Daniel Rangel e Ana Saldanha | Concluída |
| Interface gráfica da aplicação  | 03/05/21  | 31/05/21  | Pedro Antunes  | Concluída | 
| Desenvolvimento das funções técnicas para o projeto  | 03/05/21  | 31/05/21  | Pedro Antunes  | Concluída |
| **Documentação** | **15/03/21** | **31/05/21** | **Ana Saldanha** | **Concluída** |
| Criação da _Firebase_ | 30/04/21 | 30/04/21 | Ana Saldanha | Concluída |
| Criação do Sistema de Controlo de Versões | 09/05/21 | 09/05/21 | Ana Saldanha | Concluída |

### Atrasos
Podemos verificar pela tabela acima descrita e pela _timeline_ prevista que o nosso projeto sofreu alterações relativamente ao período de desenvolvimento das tarefas umas vez que tivemos a época de exames desde 12/04/21 até 30/04/21. Também houve um pequeno atraso relativo à entrega do material, devido a um problema com o email da faculdade e à indisponibilidade dos sensores de movimento que nos foram fornecidos mais tarde. 

## _Arduino_
### Problemas encontrados
1. **Problema:** O sensor de movimento deteta o movimento de abertura/fecho da porta da armadilha quando essa ação é solicitada pelo utilizador do _smartphone_ _Android_ e origina um novo registo de movimento que será novamente enviado ao utilizador. Cria um ciclo infinito de ação/reação.
**Solução:** Foi adicionado um _delay_ de 2 segundos no inicio do programa antes de se ativar o sensor PIR para evitar que este detete o movimento da porta. Também foi adicionada uma _flag_ para desativar o sensor quando a armadilha estiver fechada
2.  **Problema:** Temporizador de 10 segundos de fecho automático da ratoeira não pode ser executado através do método delay() do _Arduino_, pois iria travar a execução do restante código.
**Solução:** A cada iteração da função loop() o seguinte código é executado:
```
if(motionDetected){
    float currentTime = millis();
    float deltaTime = currentTime - oldTime;
    oldTime = currentTime;
    totalTime += deltaTime;
  }
```
Desta forma, através do uso de **millis()** que corresponde ao tempo que passou desde que o programa foi iniciado podemos fazer uma contagem de 10 segundos sem interromper a execução do programa. 

## _Android_
### Problemas encontrados
1. **Problema:** Comunicação com o _Raspberry Pi_ através da Base de Dados da Firebase. A conexão à _Firebase_ ocorreu sem problemas. Contudo, a leitura dos dados de cada referência da ratoeira estava com problemas. **Solução:** Serialização dos dados para a classe TrapStatus provenientes da _Firebase_.

![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/problema%201%20android.png)

![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/problema%201.1%20android.png)

```
package com.mousetrapapplication;

public class TrapStatus {
    private int statusImage;
    private String databaseReference;
    private int cageImage;
    private String name;
    private String date;
    private String status;

    public TrapStatus() {}

    public TrapStatus(int statusImage, String date, String status, String name){
       this.statusImage = statusImage;
       this.date = date;   
       this.status = status;
       this.name = name;
    }

    // SETTERS
    public void setStatusImage(int statusImage) { this.statusImage = statusImage; }
    public void setDate(String date) { this.date = date; }
    public void setStatus(String status) { this.status = status; }
    public void setName(String name) { this.name = name; }
    public void setDatabaseReference(String reference) { this.databaseReferenfe = reference; }
    public void setCageImage(int cageImage) { this.cageImage = cageImage; }

    // GETTERS
    public String getDate() { return date; }
    public String getStatus() { return status; }
    public int getStatusImage() { return statusImage; }
    public String getName() { return name; }
    public String getDatabaseReference() { return databaseReference; }
    public int getCageImage() { return cageImage; }
} 
```

2. **Problema:** As imagens das ratoeiras físicas ficam armazenadas no serviço de _Storage_ da _Firebase_. Contudo na passagem de transmissão do _Storage_ para o _smartphone_ do utilizador, o _download_ estava a ser feito mas posto isto, o ficheiro não era acessível. **Solução:** Criar ficheiros temporários para fazer o _download_ do serviço _Storage_. Depois pegar no ficheiro temporário e fazer o _decode_ do ficheiro para bites/bytes. Com estes bytes, conseguimos assim mostrar a imagem na aplicação do utilizador.

![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/problema%202%20android.png)

```
else if (item.getKey().equals("statusImage")){
     int statusImage = item.getValue(int.class);
     String image_name = String.valueOf(statusImage);
     storageReference = storageReference.child(image_name + ".jpeg");

     try {
         File localFile = File.createTempFile(image_name, suffix: ".jpeg");
         storageReference.getFile(localFile).addOnSuccessListener(new OnSuccessListener<FileDownloadTask.TaskSnapshot>() {
             @Override
             public void onSuccess(FileDownloadTask.TaskSnapshot taskSnapshot) {
                 //local temp file has been created
                 Bitmap myBitmap = BitmapFactory.decodeFile(localFile.getAbsolutePath());
                 status_image.setImageBitmap(myBitmap);
              }
          });
     } catch (IOException e) {
         e.printStackTrace();
     }
}


```

## _Raspberry Pi_
### Problemas encontrados
1. **Problema:** Problema na testagem da comunicação entre o _Arduino_ e o _Raspberry Pi_, quando este recebia um excesso de mensagens provenientes do _Arduino_ num curto intervalo de tempo. **Solução:** Diminuir o envio de mensagens do _Arduino_ para o _Raspberry Pi_ e acrescentar um _delay_ entre as mensagens. 






 





| **Fases do projeto**  | **Início** | **Fim**  | **Responsável** | **Estado** |
| :--- | ------------- | ------------- | ------------- | ------------- |
| **Planeameto Inicial**  | **01/03/21**  | **15/05/21**  | **Todos os membros**  | **Concluída** | 
| Estudos preliminares  | 01/03/21  | 15/03/21  | Todos os membros | Concluída |
| Estudo tecnológico sobre ferramentas a utilizar | 01/03/21 | 22/03/21 | Todos os membros| Concluída|
| Aquisição de hardware  | 15/03/21 | 15/05/21  | Todos os membros  | Concluída | 
| Entrega do relatório do planeamento inicial  | 15/03/21  | 22/03/21  | Todos os membros  | Concluída |
| **Arduino** | **03/05/21** | **24/05/21** | **Pedro Cardoso** | **99%** |
| Integração do Arduino com as caixas (já incluem o motor) | 03/05/21  | 04/05/21  | Pedro Cardoso  | Concluída | 
| Integração do Arduino com o sensor de movimento  | 15/05/21  | 16/05/21  | Pedro Cardoso  | Concluída |
| Preparação da colaboração entre o sensor de movimento e o mecanismo de fecho da ratoeira | 16/05/21 | 24/05/21 | Pedro Cardoso | 95% |
| **Raspberry Pi**  | **03/05/21**  | **20/05/21**  | **Daniel Rangel**  | **Concluída** | 
| Integração da câmara com o Raspberry Pi | 03/05/21 | 04/05/21 | Daniel Rangel e Pedro Cardoso  | Concluída |
| Comunicação com o Arduino | 05/05/21 | 17/05/21  | Daniel Rangel | Concluída |
| Testagem dos componentes  | 06/05/21  | 20/05/21  | Daniel Rangel  | Concluída | 
| **Android**  | **03/05/21**  | **31/05/21**  | **Pedro Antunes** | **Concluída** |
| Comunicação com o Raspberry Pi, através da Firebase | 04/05/21 | 15/05/21 | Pedro Antunes, Daniel Rangel e Ana Saldanha | Concluída |
| Interface gráfica da aplicação  | 03/05/21  | 31/05/21  | Pedro Antunes  | Concluída | 
| Desenvolvimento das funções técnicas para o projeto  | 03/05/21  | 31/05/21  | Pedro Antunes  | Concluída |
| **Documentação** | **15/03/21** | **31/05/21** | **Ana Saldanha** | **Concluída** |
| Criação da Firebase | 30/04/21 | 30/04/21 | Ana Saldanha | Concluída |
| Criação do Sistema de Controlo de Versões | 09/05/21 | 09/05/21 | Ana Saldanha | Concluída |

### Atrasos
Podemos verificar pela tabela acima descrita e pela timeline prevista que o nosso projeto sofreu alterações relativamente ao período de desenvolvimento das tarefas umas vez que tivemos a época de exames desde 12/04/21 até 30/04/21. Também houve um pequeno atraso relativo à entrega do material, devido a um problema com o email da faculdade e à indisponibilidade dos sensores de movimento que nos foram fornecidos mais tarde. 

## Arduino
### Problemas encontrados
1. **Problema:** O sensor de movimento deteta o movimento de abertura/fecho da porta da armadilha quando essa ação é solicitada pelo utilizador do smartphone Android e origina um novo registo de movimento que será novamente enviado ao utilizador. Cria um ciclo infinito de ação/reação.
**Solução:** Foi adicionado um delay de 2 segundos no inicio do programa antes de se ativar o sensor PIR para evitar que este detete o movimento da porta. Também foi adicionada uma flag para desativar o sensor quando a armadilha estiver fechada
2.  **Problema:** Temporizador de 10 segundos de fecho automático da ratoeira não pode ser executado através do método delay() do Arduino, pois iria travar a execução do restante código.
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

## Android
### Problemas encontrados
1. **Problema:** Comunicação com o Raspberry através da Base de Dados da Firebase. A conexão à Firebase ocorreu sem problemas. Contudo, a leitura dos dados de cada referência da ratoeira estava com problemas. **Solução:** Serialização dos dados para a classe TrapStatus provenientes da Firebase.

![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/problema%201%20android.png)

![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/problema%201.1%20android.png)

2. **Problema:** As imagens das ratoeiras físicas ficam armazenadas no serviço de Storage da Firebase. Contudo na passagem de transmissão do Storage para o smartphone do utilizador, o download estava a ser feito mas posto isto, o ficheiro não era acessível. **Solução:** Criar ficheiros temporários para fazer o download do serviço Storage. Depois pegar no ficheiro temporário e fazer o decode do ficheiro para bites/bytes. Com estes bytes, conseguimos assim mostrar a imagem na aplicação do utilizador.

![](https://github.com/abmsaldanha/Mouse-Trap/blob/main/Images/problema%202%20android.png)

## Raspberry Pi
### Problemas encontrados
1. **Problema:** Problema na testagem da comunicação entre o Arduino e o Raspberry Pi quando o RPi recebia um excesso de mensagens provenientes do Arduino num curto intervalo de tempo. **Solução:** Diminuir o envio de mensagens do Arduino para RPi e acrescentar um delay entre as mensagens. 






 





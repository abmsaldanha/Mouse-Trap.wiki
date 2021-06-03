| **Fases do projeto**  | **Início** | **Fim**  | **Responsável** | **Estado** |
| :--- | ------------- | ------------- | ------------- | ------------- |
| **Planeameto Inicial**  | **01/03/21**  | **15/05/21**  | **Todos os membros**  | **100%** | 
| Estudos preliminares  | 01/03/21  | 15/03/21  | Todos os membros | 100% |
| Estudo tecnológico sobre ferramentas a utilizar | 01/03/21 | 22/03/21 | Todos os membros| 100% |
| Aquisição de hardware  | 15/03/21 | 15/05/21  | Todos os membros  | 100% | 
| Entrega do relatório do planeamento inicial  | 15/03/21  | 22/03/21  | Todos os membros  | 100% |
| **Arduino** | **03/05/21** | **20/05/21** | **Pedro Cardoso** | **99%** |
| Integração do Arduino com as caixas | 03/05/21  | 04/05/21  | Pedro Cardoso  | 100% | 
| Integração do sensor de movimento  | 15/05/21  | 16/05/21  | Pedro Cardoso  | 100% |
| Preparação da colaboração entre o sensor de movimento e o mecanismo de fecho da ratoeira | 15/05/21 | 20/05/21 | Pedro Cardoso | 95% |
| **Raspberry Pi**  | **03/05/21**  | **24/05/21**  | **Daniel Rangel**  | **100%** | 
| Comunicação com o Arduino  | 05/05/21 | 17/05/21  | Daniel Rangel e Pedro Cardoso  | 100% |
| Integração da câmara com o Raspberry Pi | 03/05/21| 05/05/21 | Daniel Rangel | 100% |
| Testagem dos componentes  | 06/05/21  | 24/05/21  | Daniel Rangel  | 100% | 
| **Android**  | **03/05/21**  | **31/05/21**  | **Pedro Antunes** | **100%** |
| Comunicação com o Raspberry Pi | 05/05/21 | 15/05/21 | Pedro Antunes e Daniel Rangel | 100% |
| Interface gráfica da aplicação  | 03/05/21  | 31/05/21  | Pedro Antunes  | 100% | 
| Desenvolvimento das funções técnicas para o projeto  | 03/05/21  | 31/05/21  | Pedro Antunes  | 100% |
| **Documentação** | **15/03/21** | **31/05/21** | **Ana Saldanha** | **100%** |


### Atrasos
Podemos verificar pela tabela acima descrita e pela timeline prevista que o nosso projeto sofreu alterações relativamente ao período de desenvolvimento das tarefas umas vez que tivemos a época de exames desde 12/04/21 até 30/04/21. Também houve um pequeno atraso relativo à entrega do material, devido a um problema com o email da faculdade e à indisponibilidade dos sensores de movimento que nos foram fornecidos mais tarde. 

## Arduino
### Problemas encontrados
1. **Problema:** O sensor de movimento deteta o movimento de abertura/fecho da porta da armadilha quando essa ação é solicitada pelo utilizador do smartphone Android e origina um novo registo de movimento que será novamente enviado ao utilizador. Cria um ciclo infinito de ação/reação.
**Solução:** Ainda não foi encontrada uma solução.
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






 





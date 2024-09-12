Welcome to the Hands-On-Linux wiki!

## Relatório das atividades

### Atividade 1 - Montar o protótipo ESP32 e firmware a partir das especificações

Alunos: Rafael Scalabrin e Pedro Sena

**Passo 1** - Elaborar o esquema elétrico das conexões dos componentes do projeto.

![Esquemático do Hands On Linux](https://github.com/rafaelfacioni/Hands-On-Linux/blob/RS-Esp32/imagens/Hands_On_Linux_Esquematico.jpg)

**Passo 2** - Montar o circuito na protoboard.

![Montagem do Circuito do Hands On Linux](https://github.com/rafaelfacioni/Hands-On-Linux/blob/RS-Esp32/imagens/Hands_On_Linux_Montagem_Do_Circuito.jpg)

**Passo 3** - Garantir que o drive padrão cp210x esteja em execução. Para isso, foi utilizado o comando abaixo:

```
sudo modprobe cp210x
```
**Passo 3** - Realizar o teste das entradas e saídas analógicas utilizando o código base. Nessa etapa, foi desenvolvido um código simples, apenas para testar as configurações das entradas e saídas analógicas do ESP. Aqui, foi encontrada um dificuldade onde as bibliotecas ativas no Arduino IDE do notebook do curso foram alteradas e a função "analogWrite()" não estava funcionando corretamente. Esse problema pode ser resolvido desinstalado as bibliotecas desnecessárias para o projeto ou reinstalando a IDE.

**Passo 3** - Encontrar o valor máximo para a leitura do LDR. Solucionado o problema das bibliotecas da Arduino IDE, foi possível implementar um código para captar o valor máximo para a entrada analógica referente ao LDR. Para essa montagem, o valor foi de 195. Vale ressaltar que a resolução da entrada analógica foi configurada para 8 bits.

**Passo 4** - Elaborar o firmware do ESP de acordo com as especificações da tarefa. Nesse passo, foi implementado o código do ESP32 a partir do exemplo fornecido. Ao final dessa tarefa, o firmware do ESP estava apto a receber os comandos "SET_LED", "GET_LED" e "GET_LDR", além de fornecer as respostas adequadas, conforme as condições apresentadas nas especificações da tarefa.

### Atividade 2 - Compilar e rodar o driver mínimo no notebook

Alunos: Igor Carvalho e Felipe Correa

**Passo 1** - Descarregar o driver padrão do esp32. Para alcaçar o objetivo da atividade foi necessário remover o driver padrão cp210x para que não sobrescrevesse o executado neste projeto. Dessa forma, foi usado o comando abaixo para remover o driver:

```
sudo rmmod cp210x
```
**Passo 2** - Localizar o VENDOR_ID e PRODUCT_ID. Utilizamos o comando `lsusb` para descobrir o nome da esp32 quando conectada no notebook.


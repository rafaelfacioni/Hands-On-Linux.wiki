Welcome to the Hands-On-Linux wiki!

## Relatório das atividades

### Atividade 1 - Montar o protótipo ESP32 e firmware a partir das especificações

Alunos: Rafael Scalabrin e Pedro Sena

**Passo 1** - Elaborar o esquema elétrico das conexões dos componentes do projeto.

![Hands_On_Linux_Esquematico](https://github.com/user-attachments/assets/1392a1bf-fe0e-48ba-a6b0-02560a8e5dac)

GPIO 4 -> Analog Input   - Read LDR  
GPIO 5 -> Analog Output  - Write LED

**Passo 2** - Montar o circuito na protoboard.

![Hands_On_Linux_Montagem_Do_Circuito](https://github.com/user-attachments/assets/ee405006-722d-4124-ae12-0b97594963c5)

**Passo 3** - Garantir que o drive padrão cp210x esteja em execução. Para isso, foi utilizado o comando abaixo:

```
sudo modprobe cp210x
```
**Passo 4** - Realizar o teste das entradas e saídas analógicas utilizando o código base. Nessa etapa, foi desenvolvido um código simples, apenas para testar as configurações das entradas e saídas analógicas do ESP. Aqui, foi encontrada um dificuldade onde as bibliotecas ativas no Arduino IDE do notebook do curso foram alteradas e a função "analogWrite()" não estava funcionando para a placa ESP32. Esse problema pode ser resolvido ao atualizar a a board ESP32 para a versão 3.0.4 através do "Boards Manager" da Arduino IDE.

**Passo 5** - Encontrar o valor máximo para a leitura do LDR. Solucionado o problema das bibliotecas da Arduino IDE, foi possível implementar um código para captar o valor máximo para a entrada analógica referente ao LDR. Para essa montagem, o valor foi de 195. Vale ressaltar que a resolução da entrada analógica foi configurada para 8 bits.

**Passo 6** - Elaborar o firmware do ESP de acordo com as especificações da tarefa. Nesse passo, foi implementado o código do ESP32 a partir do exemplo fornecido. Ao final dessa tarefa, o firmware do ESP estava apto a receber os comandos "SET_LED", "GET_LED" e "GET_LDR", além de fornecer as respostas adequadas, conforme as condições apresentadas nas especificações da tarefa.

Na imagem abaixo temos o resultado dos comandos GET_LED, SET_LED e comandos inválidos
![image](https://github.com/user-attachments/assets/23e3ab65-a181-412f-b940-4a93434eb294)


### Atividade 2 - Compilar e rodar o driver mínimo no notebook

Alunos: Igor Carvalho e Felipe Correa

**Passo 1** - Descarregar o driver padrão do esp32. Para alcaçar o objetivo da atividade foi necessário remover o driver padrão cp210x para que não sobrescrevesse o executado neste projeto. Dessa forma, foi usado o comando abaixo para remover o driver:

```
sudo rmmod cp210x
```
**Passo 2** - Localizar o VENDOR_ID e PRODUCT_ID. Utilizamos o comando `lsusb` para descobrir o nome da esp32 quando conectada no notebook.

Antes de conectar:  
![2024-09-12_18-33](https://github.com/user-attachments/assets/6171ae0f-46a6-4a18-a2b5-db6b4aeb3d2d)

Depois de conectar:  
![2024-09-12_18-33_1](https://github.com/user-attachments/assets/a7d0b90e-242b-49c4-8874-a40d4cc38469)

Usamos o comando `lsusb -v` para identificar o VENDOR_ID e o PRODUCT_ID

![2024-09-12_18-34](https://github.com/user-attachments/assets/9af174ea-b6bb-4ee9-9f1e-b0f0756fa128)

**Passo 3** - Substituir os valores das constantes VENDOR_ID e PRODUCT_ID pelos valors do **Passo 2**, substituir o `obj-m` por `probe.o` no Makefile e rodar o comando `make` para compilar o módulo.

**Passo 4** - Instalar o módulo. Para instalar o módulo usamos o comando:

```
sudo insmod probe.ko
```

**Passo 5** - Verificar mensagens. Para verificar se o módulo foi instalado corretamente, usamos o comando `sudo dmesg` para verificar se a mensagem  "SmartLamp: Dispositivo conectado ...\n" foi impressa.

![image](https://github.com/user-attachments/assets/4a9c9ee5-7114-420a-ba2c-b43c30dbac42)


### Atividade 2.1 - Fazer o driver ler uma mensagem pela porta serial

Aluno: Felipe Vilhena

Implementação realizada:
```C
static int usb_read_serial() {
    int ret, actual_size;
    int retries = 10;
                        // Tenta algumas vezes receber uma resposta da USB. Depois desiste.
    char buffer[100] = "";
    int total_bytes = 0;
    // Espera pela resposta correta do dispositivo (desiste depois de várias tentativas)
    while (retries > 0) {
        // Lê os dados da porta serial e armazena em usb_in_buffer
            // usb_in_buffer - contem a resposta em string do dispositivo
            // actual_size - contem o tamanho da resposta em bytes
        ret = usb_bulk_msg(smartlamp_device, usb_rcvbulkpipe(smartlamp_device, usb_in), usb_in_buffer, min(usb_max_size, MAX_RECV_LINE), &actual_size, 1000);
        if (ret) {
            printk(KERN_ERR "SmartLamp: Erro ao ler dados da USB (tentativa %d). Codigo: %d\n", ret, retries--);
            continue;
        }
        // append readed bytes to buffer
        total_bytes+=actual_size; 
        printk(KERN_INFO "SmartLamp: usb_bulk_msg readed %d bytes (tentativa %d) usb_in_buffer -> %s\n", actual_size, retries, usb_in_buffer);                
        strcat(buffer, usb_in_buffer);

        if(total_bytes > 0 && buffer[total_bytes - 1] == '\n'){
            printk(KERN_INFO "SmartLamp: full line detected >%s<", buffer);

            // try parse RES GET_LDR X
            if(total_bytes >= 13){
                char slice_cmd[100];
                memset(slice_cmd, 0 , 100);
                strncpy(slice_cmd, buffer, 11);
                printk(KERN_INFO "SmartLamp: slice_cmd message %s", slice_cmd);
                if(strcmp(slice_cmd, "RES GET_LDR") == 0){
                    char slice_value[100];
                    memset(slice_value, 0 , 100);
                    strncpy(slice_value, buffer+12, total_bytes - 12 - 1);
                    printk(KERN_INFO "SmartLamp: slice_value message >%s<", slice_value);
                    int result = -1;
                    int converr = kstrtoint(slice_value, 10, &result);
                    //printk(KERN_INFO "SmartLamp: RESULT converted %d, err: %d", result, converr);
                    if(converr){   
                        printk(KERN_ERR "SmartLamp: Erro ao converter valor para inteiro. Codigo: %d\n", converr);
                    }else{
                        return result;
                    }
                }
            }

            //caso tenha recebido a mensagem 'RES_LDR X' via serial acesse o buffer 'usb_in_buffer' e retorne apenas o valor da resposta X
            //retorne o valor de X em inteiro
            return 0;
        }

    }

    return -1; 
}
```
Foi criado um buffer para armazenar os dados recebidos pela esp fora do loop principal das tentativas, sendo a condicao de parada ou as tentativas maximas ou uma linha completa, identificada pelo caractere de nova linha ao final do buffer, validando tambem a quantidade de bytes lidos para evitar problemas de estouro de buffer.

Após a identificar uma linha completa, verifica-se se o inicio da linha corresponde ao comando de resposta de leitura do LDR("RES GET_LDR") e caso afirmativo, le e converte o final da linha lida, para extracao do valor e o retorna.

### Atividade 2.2 - Fazer o driver escrever uma mensagem pela porta serial

Aluno: Igor Carvalho

Implementação realizada:

```C
static int usb_write_serial(char *cmd, int param) {
    int ret, actual_size;    
    char resp_expected[MAX_RECV_LINE];
    char parameter[100];
    
    // use a variavel usb_out_buffer para armazernar o comando em formato de texto que o firmware reconheça
    sprintf(parameter, " %d", param);
    strcat(usb_out_buffer, cmd);
    strcat(usb_out_buffer, parameter);

    // Grave o valor de usb_out_buffer com printk
    printk(KERN_INFO "SmartLamp: %s", usb_out_buffer);

    // Envie o comando pela porta Serial
    ret = usb_bulk_msg(smartlamp_device, usb_sndbulkpipe(smartlamp_device, usb_out), usb_out_buffer, strlen(usb_out_buffer), &actual_size, 1000*HZ);
    if (ret) {
        printk(KERN_ERR "SmartLamp: Erro de codigo %d ao enviar comando!\n", ret);
        return -1;
    }

    // Use essa variavel para fazer a integração com a função usb_read_serial
    // resp_expected deve conter a resposta esperada do comando enviado e deve ser comparada com a resposta recebida
    sprintf(resp_expected, "RES %s", cmd);

    return -1; 
}
```

**Passo 1** - Tranformar o parâmetro para string. Para converter o parâmetro do comando para string foi criado um vetor de caracteres auxilar para armazenar o valor do parametro e usada a função `sprintf` para realizar a conversão.

**Passo 2** - Concatenar o comando com o parêmetro. Para esse passo foi usada a função `strcat` para juntar o comando e o parametro no buffer.

### Atividade 2.3 - Sysfs no driver

Alunos: Rafael Scalabrin e Antonio Fernandes

**Análise do Código** - Antens de iniciar a tarefa, deve-se entender o funcionamento do código do exemplo "sysfs.c". Em específico, deve-se compreender a struct "kobj_attribute".  
A estrutura kobj_attribute é utilizada para definir e expor os atributos dos objetos do driver do kernel do Linux através do sistema de arquivos. Isso permite a interacao com os dispositivos através de arquivos virtuais. Abaixo, estao listados os atributos e suas funcionalidades para "static struct kobj_attribute led_attribute = __ATTR(led, S_IRUGO | S_IWUSR, attr_show, attr_store);".  
- led; //nome do atributo. Representa o nome do arquivo virtual  
- S_IRUGO | S_IWUSR; //permissao de acesso ao arquivo do virtual do sysfs
- attr_show; //funcao chamada quando o arquivo "led" for lido  
- attr_store; //funcao chamada quando o arquivo "led" for escrito  

Vale ressaltar que "__ATTR()" é a macro que inicializa a struct kobj_attribute.

**Passo 1** - Alterar o attr_show para exibir o seu nome quando você ler o arquivo led, e "DevTITANS" para quando você ler o arquivo ldr.
![image](https://github.com/user-attachments/assets/30bc21c2-427c-49b9-9aa3-318a6de4f78c)

**Passo 2** - Alterar o arquivo attr_store para retornar erro caso tente escrever o arquivo ldr. No caso do arquivo led a função deve usar o printk para escrever, direto no buffer do kernel, o valor inserido.
![image](https://github.com/user-attachments/assets/5c29ce7c-fe84-40ad-a931-58e5f336adc9)

### Atividade 4.1 - Adicionar DHT no protótipo e firmware

Alunos: Rafael Scalabrin, Antonio Fernandes e Pedro Sena

**Passo 1** - Definir o pino do DHT22 e montar o prototipo.  
Os pinos do LED e do LDR foram mantidos e o pino do DHT22 foi selecionado como sendo o GPIO15.  

A figura a seguir demonstra o circuito utilizado para conectar o DHT22.  
![image](https://github.com/user-attachments/assets/7fb6e2a3-1e89-432e-8e5e-91f240989690)

A montagem do circuito pode ser observada na figura a seguir
![Hands_On_IoT_Montagem_Do_Circuito](https://github.com/user-attachments/assets/0141cb10-fe17-435d-b765-219ffec7941f)

**Passo 2** - Implementar o firmware para receber os comandos GET_TEMP e GET_HUM.  
Nessa etapa, deve-se inicialmente instalar a biblioteca "DHT semsor library" by Adafruit, conforme indicado na figura abaixo.  
![image](https://github.com/user-attachments/assets/02f69e48-512a-4722-abaf-5daba54c2928)

Em seguida, deve-se alterar o firmware para implementar as funcoes de processamento dos comando GET_TEMP e GET_HUM.  
![image](https://github.com/user-attachments/assets/3d90a238-1f5e-4005-82f9-da0c5586423c)
![image](https://github.com/user-attachments/assets/bb5fbfdf-61c8-4672-a3ea-fb9716e74c98)
![image](https://github.com/user-attachments/assets/3c3cc81c-e33e-43a2-bf34-b7a282dcd79c)

A figura abaixo exibe a interacao com o monitor serial.  
![image](https://github.com/user-attachments/assets/bb75d73e-6a7a-4600-bc00-2227f8297eb5)





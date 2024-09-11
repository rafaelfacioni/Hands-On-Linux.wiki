Welcome to the Hands-On-Linux wiki!

## Relatório das atividades

### Atividade 2 - Compilar e rodar o driver mínimo no notebook

Alunos: Igor Carvalho e Felipe Correa

**Passo 1** - Descarregar o driver padrão do esp32. Para alcaçar o objetivo da atividade foi necessário remover o driver padrão cp210x para que não sobrescrevesse o executado neste projeto. Dessa forma, foi usado o comando abaixo para remover o driver:

```
sudo rmmod cp210x
```
**Passo 2** - Localizar o VENDOR_ID e PRODUCT_ID. Utilizamos o comando `lsusb` para descobrir o nome da esp32 quando conectada no notebook.


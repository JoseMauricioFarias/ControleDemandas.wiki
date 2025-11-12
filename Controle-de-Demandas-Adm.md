# Controle de Demandas

## Descrição

Este projeto consiste em uma planilha desenvolvida para controle e acompanhamento de demandas financeiras. O objetivo é organizar informações sobre pagamentos, status de acordos e pendências, garantindo maior eficiência na gestão e conferência dos processos.

## Funcionalidades

Monitoramento de status: Identifica os casos pendentes em diversas planilhas online, trazendo apenas o resultado pendente, para controle de demanda.

## Fórmulas Utilizadas

A planilha utiliza funções do Excel para automatizar cálculos e contagens:

### CONT.SES
Usada para contar registros com múltiplos critérios, por exemplo:
=CONT.SES(Status;"Pendente";FormaPagamento;"PIX")
Essa fórmula permite saber quantas pendências existem para uma forma de pagamento específica.

### IMPORTRANGE
Utilizada para importar dados de outra planilha no Google Sheets, garantindo integração entre diferentes fontes:
=IMPORTRANGE("URL_da_planilha";"A1:D100")
Isso facilita a atualização automática dos dados sem necessidade de copiar manualmente.


<img width="1275" height="465" alt="image" src="https://github.com/user-attachments/assets/62d876bb-de9a-4668-9917-2dc442ed5eac" />





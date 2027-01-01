# Automação de Mensagens pelo WhatsApp

Projeto desenvolvido em Python para automatizar o envio de mensagens pelo WhatsApp com base em uma lista de contatos e datas armazenadas em um arquivo de texto.

A automação verifica a data atual, identifica os contatos que possuem uma data correspondente e envia uma mensagem personalizada pelo WhatsApp.

### Tecnologias utilizadas
- Python
- PyAutoGUI
- Pyperclip
- Webbrowser
- Datetime

### Funcionalidades
- Leitura de contatos através de um arquivo `lista.txt`.
- Verificação automática das datas.
- Identificação dos contatos correspondentes ao dia atual.
- Personalização das mensagens com o nome do contato.
- Abertura automática das conversas pelo WhatsApp.
- Envio automático das mensagens.

### Formato da lista

Os contatos devem ser organizados no arquivo `lista.txt`:

```text
Nome|Número|Data
João|5582999999999|01/01/2027
Maria|5582988888888|15/05/2027
```

### Resultado

Automatiza o envio de mensagens personalizadas pelo WhatsApp em datas específicas, reduzindo o trabalho manual e facilitando o contato com vários clientes.

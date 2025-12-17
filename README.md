# Transferência de Arquivos via FTP Simplificado

Este projeto implementa um par de cliente/servidor para transferência de arquivos, simulando uma funcionalidade básica de FTP sobre sockets raw.

## Idioma do Código

O código fonte está primariamente em inglês, mas contém comentários e mensagens de log em português, resultando em uma mistura de idiomas.

## Compilação

Para compilar o cliente e o servidor, execute o seguinte comando:

```bash
make
```

Isso irá gerar dois executáveis: `client` and `server`.

## Configuração da Interface de Rede

**Importante:** O código do cliente e do servidor especificam uma interface de rede estática ("enp7s0f0" no cliente e "eno1" no servidor). Você **precisará** alterar isso para a sua própria interface de rede.

Você pode encontrar o nome da sua interface de rede executando o comando:

```bash
ip addr
```

Procure por uma interface que tenha um endereço IP atribuído (por exemplo, `eth0`, `enp0s3`, `wlan0`). Após encontrar, substitua o nome da interface no código-fonte dos arquivos `client.c` e `server.c` na função `main`, na linha que chama `ConexaoRawSocket`.

## Execução

Você precisará de dois terminais para executar o servidor e o cliente.

**Terminal 1 (Servidor):**

Execute o servidor com permissões de superusuário:

```bash
sudo ./server
```

**Terminal 2 (Cliente):**

Execute o cliente com permissões de superusuário:

```bash
sudo ./client
```

Após a execução, o cliente apresentará um prompt onde você poderá executar comandos como `ls`, `cd`, `mkdir` localmente, ou `rls`, `rcd`, `rmkdir` remotamente no servidor.

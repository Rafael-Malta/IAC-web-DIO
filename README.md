# Infraestrutura como Código — Servidor Web (Apache)

Script em Shell desenvolvido durante a formação **Linux Fundamentals** da DIO.

## O que o script faz

O arquivo `iac.sh` automatiza a criação de um servidor web:

1. Atualiza os pacotes do sistema (`apt update` e `apt upgrade`)
2. Instala o servidor Apache e o utilitário `unzip`
3. Remove a página padrão do Apache
4. Baixa os arquivos do site disponibilizado pela DIO
5. Descompacta e copia os arquivos para `/var/www/html`

## Como executar

```bash
chmod +x iac.sh
./iac.sh
```

## Tecnologias

- Linux (Ubuntu Server)
- Shell Script
- Apache

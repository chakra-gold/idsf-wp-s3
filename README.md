# idsf-wp-s3

Scripts em Bash para fazer backup de sites WordPress num servidor Linux e enviar o arquivo para um bucket da
Amazon S3.

## Recap (2020)

- **01/07/2020:** os três scripts entraram no repositório, em dois commits no mesmo dia.
- **Estado:** sem commits desde 01/07/2020.

Histórico em [CHANGELOG.md](CHANGELOG.md).

## O que cada script faz

| Script | Função |
|---|---|
| `idsf-backup.sh` | Ponto de entrada: remove uma trava antiga (`/tmp/wp.lock`) e roda os outros dois em sequência, com `--path /var/www/wordpress` |
| `_wp-backup.sh` | Procura instalações do WordPress (em `/var/www` e `/home`, ou na pasta de `--path`), compara a versão com a mais recente em api.wordpress.org e, quando está desatualizada, guarda o banco (`mysqldump`) e os arquivos (`zip`) em `/root/wp_upgrade/` e **atualiza** o WordPress, os plugins e os temas |
| `_s3.sh` | Compacta `/root/wp_upgrade/` num `backup_DD-MM-AAAA_HH-MM.zip`, envia para o S3 com `curl` (assinatura AWS v2 feita com `openssl`) e apaga a cópia local |

> **Atenção:** o `_wp-backup.sh` não só faz backup. Com `--path`, ele atualiza o núcleo, os plugins e os temas
> sem perguntar, põe o site em modo de manutenção durante a cópia e muda as permissões de
> `wp-content/plugins` e `wp-content/themes` para `777`. Com `--cron`, só lista o que está desatualizado.

## Requisitos

- Linux, rodando como `root`
- `curl`, `zip`, `unzip` e `openssl`; o `_wp-backup.sh` oferece instalar `curl` e `zip` (apt ou yum) se faltarem
- Cliente MySQL (`mysql`, `mysqladmin`, `mysqldump`) com acesso ao banco do `wp-config.php`
- Um bucket S3 e um par de chaves de acesso

## Como usar

1. Preencha `s3Key`, `s3Secret` e `bucket` no bloco `<S3.Config>` do `_s3.sh`. Não faça commit desses valores.
2. Rode como root:

   ```bash
   bash idsf-backup.sh
   ```

   Ou cada parte separada:

   ```bash
   bash _wp-backup.sh --path /var/www/wordpress   # backup e atualização
   bash _wp-backup.sh --cron /var/www             # só lista o que está desatualizado
   bash _s3.sh                                    # envia /root/wp_upgrade para o S3
   ```

3. Para rodar todo dia, agende no `crontab` do root, como os comentários dos scripts sugerem.

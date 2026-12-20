# Changelog

Mudanças relevantes deste projeto.

O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). O projeto não tem tags nem
releases; as entradas são agrupadas por data.

## [2020-07-01]

### Adicionado

- `idsf-backup.sh`: roda o backup do WordPress e o envio para o S3 em sequência.
- `_wp-backup.sh`: acha instalações do WordPress, faz o dump do banco e o zip dos arquivos em `/root/wp_upgrade/`
  e atualiza o núcleo, os plugins e os temas quando há versão nova; com `--cron`, só lista o que está
  desatualizado.
- `_s3.sh`: compacta a pasta de backup, envia para um bucket S3 com `curl` e apaga a cópia local.

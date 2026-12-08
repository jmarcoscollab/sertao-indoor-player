# sertao-indoor-player.

## Reprodução de sites (WebView)

Esta versão do player reconhece `media_type` como `website`, `site` ou `web`.
O endereço deve estar no campo `media_url`, com URL completa (`https://...` ou `http://...`).
O site permanece na tela durante `duration_seconds` e depois o player avança para o próximo item.
JavaScript e armazenamento DOM estão habilitados para compatibilidade com sites modernos.

Observação: alguns sites bloqueiam incorporação em WebView, exigem login, ou não permitem
reprodução automática de vídeos. Nesses casos, o site pode não abrir ou funcionar integralmente.

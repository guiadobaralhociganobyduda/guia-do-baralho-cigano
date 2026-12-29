# Site do Guia do Baralho Cigano

Site público estático (uma página) para divulgar o aplicativo e oferecer o APK
para download. Gratuito, sem anúncios, sem rastreadores e sem dependências
externas: é HTML/CSS/JS puro, com toda a arte em CSS/SVG embutido.

## Estrutura

- `index.html` — a página inteira (estilos e script embutidos).
- `Guia-do-Baralho-Cigano.apk` — o aplicativo Android para baixar (versão
  atual: 1.0.5, cerca de 70 MB). Fica ao lado do `index.html`; os botões de
  download apontam para ele com link relativo.

## Como publicar (hospedagem gratuita)

Qualquer hospedagem de site estático serve, por exemplo GitHub Pages ou
Cloudflare Pages: basta enviar o conteúdo desta pasta (`index.html` +
`Guia-do-Baralho-Cigano.apk`). Atenção ao tamanho do APK (~70 MB): confira o
limite de tamanho de arquivo do serviço escolhido antes de enviar — no
GitHub, arquivos acima de 50 MB geram aviso e o limite rígido é 100 MB por
arquivo, então o APK atual ainda cabe.

## Como atualizar numa nova versão do app

1. Gere o novo APK e copie-o para esta pasta substituindo
   `Guia-do-Baralho-Cigano.apk` (mantenha exatamente esse nome).
2. Atualize o número da versão e o tamanho aproximado nos dois lugares do
   `index.html` onde aparece "Versão 1.0.5".
3. Reenvie os arquivos para a hospedagem.

## Teste local

```bash
cd site
python3 -m http.server 8000
# abra http://localhost:8000
```

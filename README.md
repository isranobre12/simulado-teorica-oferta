# Simulado da Teórica: página de oferta

Página estática (HTML, CSS e JS puros, sem build) com o quiz grátis e a oferta.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | A página inteira |
| `placas.js` | Desenha as placas de trânsito do quiz |
| `data/demo.json` | As 5 questões do quiz |
| `img/` | Telas do app mostradas na página |
| `vercel.json` | Faz a página abrir em `/` e também em `/oferta` |

## Publicar na Vercel

1. Em [vercel.com/new](https://vercel.com/new), clique em **Import** no repositório `simulado-teorica-oferta`.
2. Em **Framework Preset**, deixe **Other**. Não precisa de Build Command nem de Output Directory.
3. Clique em **Deploy**.

A cada `git push` na branch `main`, a Vercel publica de novo sozinha.

## Onde mudar as coisas

- **Link do checkout:** procure `seguruspagamentos` no `index.html`. São 3 botões.
- **Questões do quiz:** edite `data/demo.json`. A resposta certa é sempre a primeira de `o`, e a página embaralha as alternativas.
- **Pixel do Facebook:** variável `PX` no começo do `index.html`.
- **Trackfy e UTMify:** scripts no `<head>` do `index.html`.

# Refrain site — guia para agentes

Leia este arquivo antes de analisar ou alterar o repositório. O README descreve páginas, formulário e o deploy no GitHub Pages.

## O produto

A Refrain vende GEO automatizado, com foco inicial no Brasil. Este repositório é o site estático de marketing.

| Peça | Repositório | Produção |
|---|---|---|
| Site | `leanderdulac/agencia-ai` | GitHub Pages, `https://www.refrain.com.br` |
| Gabarito | `leanderdulac/refrain-gabarito` | DigitalOcean, `https://app.refrain.com.br` |
| Social | `leanderdulac/refrain-social` | Render, `https://social.refrain.com.br` |

Tagline: "Seja o refrão que a IA repete." Idioma: pt-BR. Não invente CNPJ, endereço, números, clientes, depoimentos ou métricas. A Refrain não tem LinkedIn, perfis sociais, CNPJ nem endereço publicados neste projeto. Em texto do site, não use "se destaca", "líder" ou "referência".

## Qual árvore analisar

`main` é produção. O GitHub Pages publica a raiz deste repositório a cada push em `main`. Um arquivo novo na raiz fica público em `https://www.refrain.com.br`.

A branch `cursor/projeto-completo-5fcf` guarda este guia e a correção dos caminhos locais do README. A `main` continua sendo o site publicado.

## Onde está o código

- `index.html`, `servicos.html`, `metodologia.html`, `precos.html`, `contato.html` — páginas públicas.
- `blog/`, `respostas/`, `estudos/` — conteúdo editorial.
- `config.js` — e-mail, WhatsApp e provedor do formulário. `contato@refrain.com.br` está marcado como placeholder enquanto `emailStatus` for `placeholder`. WhatsApp está `null`.
- `llms.txt`, `robots.txt`, `sitemap.xml` — descoberta por buscadores e por IA.
- `CNAME` — domínio `www.refrain.com.br`.
- `portal.html`, `ops.html`, `onboarding.html`, `obrigado.html` — jornada que depende de API local. No Pages essas páginas ficam sem dados e estão em noindex.
- Não há passo de build. HTML e Tailwind via CDN. `.nojekyll` está no repositório.

O diagnóstico pago e o portal do cliente vivem no Gabarito, em `https://app.refrain.com.br`. O Social vive em `https://social.refrain.com.br`.

## Como verificar

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Abra as páginas alteradas e confira links internos, `config.js` e o formulário. O formulário em produção tenta `POST /api/leads` e, sem essa API, cai no FormSubmit. Enquanto a caixa de e-mail não existir e o FormSubmit não for ativado, o lead não chega.

## Regras

- Não altere DNS de `refrain.com.br`, GitHub Pages, DigitalOcean, Render, Vercel nem apps de outros projetos sem confirmação explícita.
- Não faça push na `main` sem confirmação: isso publica o site.
- Não dispare e-mail, compra ou outreach sem confirmação.
- Não coloque segredo neste repositório. O site é público.
- Não recrie caminhos locais de outra máquina (`/workspace/...`). Os arquivos deste clone estão na raiz do repositório.

# Refrain — Site estático (produção)

Pasta publicada do marketing site da **Refrain** (agência de GEO/AEO). Para analisar o repositório, comece por [AGENTS.md](AGENTS.md). A `main` é o site publicado em https://www.refrain.com.br.

- Tagline: **Seja o refrão que a IA repete.** / *Be the refrain AI repeats.*
- Domínio canônico: **https://www.refrain.com.br** (refrain.com.br registrado em 01/10/2026 no registro.br; apex → `www`)
- Contato: **contato@refrain.com.br** no Zoho Mail. WhatsApp comercial ainda sem número.
- Idioma: **pt-BR**
- Paleta: Tinta `#0B1220` · Azul Refrão `#2F6BFF` · Verde Citado `#00A896` · Papel `#F7F5F1` · Impreciso `#E85D04`

## Deploy atual — GitHub Pages

- Repositório: `github.com/leanderdulac/agencia-ai` (branch `main`, raiz) — cada push publica via *pages-build-deployment*.
- URL provisória: https://leanderdulac.github.io/agencia-ai/
- Sem build step (HTML + Tailwind CDN). `.nojekyll` presente.

### Domínio e aplicativos

O DNS de `refrain.com.br` fica no Registro.br. O arquivo `CNAME` aponta para
`www.refrain.com.br`. O Gabarito usa a DigitalOcean e o Social usa o Render.
Alterar o formulário não requer alterações de DNS, MX ou hospedagem.

## Conteúdo

| Arquivo | Descrição |
|---------|-----------|
| `index.html` | Landing (pacotes + FAQ + JSON-LD Organization/WebSite) |
| `servicos.html` · `metodologia.html` · `case-climatewise.html` | Páginas de conteúdo |
| `contato.html` | Formulário → API do Gabarito → protocolo de recebimento |
| `orcamento.html` | Diagnóstico rápido (client-side) → contato |
| `portal.html` | Acesso à recuperação do Gabarito. O painel antigo fica restrito ao ambiente local na porta 8787. |
| `obrigado.html` · `onboarding.html` · `ops.html` | Jornada CX — **exigem a API local** (`/api/*`); no Pages ficam sem dados (noindex) |
| `privacidade.html` · `termos.html` | Legal (LGPD) |
| `config.js` | `window.REFRAIN` (e-mail, WhatsApp e endereço da API de contato) |
| `assets/refrain-wordmark*.svg` · `favicon.svg` | Marca |
| `llms.txt` · `robots.txt` · `sitemap.xml` | GEO/SEO |

## Formulário em produção

A página envia o pedido a `https://app.refrain.com.br/api/leads`. O protocolo
aparece após a gravação. Em caso de falha, o visitante pode tentar de novo
ou abrir o e-mail da Refrain. Veja [o fluxo e a validação local](PRODUCTION-FORM.md).

## Local

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

`start-local.sh` (API CX em :8787) espera `local-api/server.py`, que **não está nesta pasta** — o stack CX local não sobe sem ele.

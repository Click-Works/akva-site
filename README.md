# akva-site

Site do AKVA + Guia do Hóspede, hospedados no GitHub Pages.

## Estrutura

- `/` (`index.html`) — site AKVA (por enquanto placeholder "em construção", com `noindex`)
- `/guiadohospede/` (`guiadohospede/index.html`) — Guia do Hóspede

## Plano de domínio e SEO

Um repositório só, um domínio só:

- Endereço definitivo do guia: `https://akvamantiqueira.com.br/guiadohospede/`
  (pasta/subdiretório, não subdomínio — concentra a autoridade de SEO no
  domínio principal em vez de dividir entre site e subdomínio).
- `guia.akvamantiqueira.com.br` entra depois apenas como **redirect**
  para `/guiadohospede/` (endereço curto para QR code e comunicação),
  sem conteúdo duplicado.
- Arquivo `CNAME` com `akvamantiqueira.com.br` já no repositório
  (nomenclatura de produção; migração em 19/12/2026).
- Sequência da virada: ativar GitHub Pages (branch `main`, raiz),
  conferir o guia no endereço `github.io` **antes** de o `CNAME` valer
  (com domínio customizado ativo, o `github.io` redireciona para ele),
  apontar DNS no Registro.br (apex A/AAAA do GitHub Pages + `www` CNAME
  para `click-works.github.io`), preservar MX/SPF do iCloud, ativar
  HTTPS no Pages e remover o `noindex` do placeholder quando o site
  real entrar.

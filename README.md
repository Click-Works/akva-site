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

## Disponibilidade e fechamento de reserva direta

- `availability.json` é um snapshot público só com intervalos de noites
  ocupadas (`occupied: [[checkin, checkout], ...]`) e `updatedAt`. Nunca
  publicar nele nome de hóspede, código de reserva ou a URL do iCal do
  Airbnb (sensível).
- Fonte: espaço Calendário AKVA, que sincroniza com o Airbnb a cada
  5 minutos. Rotina de atualização do site: sincronizar o Calendário,
  exportar apenas os intervalos confirmados futuros para
  `availability.json` com novo `updatedAt` e publicar. Ideal: backend
  servindo esse JSON atualizado a cada poucos minutos; enquanto for
  snapshot, o formulário mostra a data/hora da atualização e não promete
  tempo real.
- O formulário desabilita noites ocupadas e valida que o período não
  contém noite ocupada, mas isso não fecha a reserva: o backend/atendimento
  deve reconferir a disponibilidade, **bloquear as datas no Airbnb e
  verificar o bloqueio antes de confirmar ao hóspede e antes do
  pagamento**. Se o hóspede desistir/cancelar, desbloquear no Airbnb para
  a data voltar à venda.

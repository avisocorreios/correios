# Correios — funil estático

Site (funil) totalmente estático, pronto para GitHub Pages.

## Estrutura

```
index.html            -> redireciona para inicio/
inicio/               -> entrada ("Aviso de Entrega")
Encomenda/            -> formulário com CPF (máscara automática)
Rastreio/             -> página de rastreamento
Gerando-Pagamento/    -> "Encomenda Localizada" + redirect para o checkout principal
Upsells/01 02 03 04   -> ofertas pós-pagamento
utm-tracking.js       -> script de UTMs (mesmo arquivo em js/latest.js)
media/                -> vídeo usado no Upsell 04
CNAME                 -> domínio próprio do GitHub Pages
```

## Checkouts configurados

| Oferta | Link |
|---|---|
| Principal | https://checkout.paguecomseguranca.online/VCCL1O8SDD0S |
| Upsell 01 | https://checkout.paguecomseguranca.online/VCCL1O8SDD0V |
| Upsell 02 | https://checkout.paguecomseguranca.online/VCCL1O8SDD0X |
| Upsell 03 | https://checkout.paguecomseguranca.online/VCCL1O8SDD10 |
| Upsell 04 | https://checkout.paguecomseguranca.online/VCCL1O8SDD11 |

## Publicação

- GitHub Pages: branch `main`, pasta `/ (root)`.
- O arquivo `.nojekyll` evita o processamento do Jekyll e mantém as pastas como estão.
- Os links de checkout apontam para o gateway (fora do GitHub), então funcionam normalmente.

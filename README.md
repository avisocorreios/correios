# Correios — funil estático

Site (funil) totalmente estático, pronto para GitHub Pages.

## Estrutura

```
index.html            -> redireciona para inicio/
inicio/               -> entrada ("Aviso de Entrega")
Encomenda/            -> formulário com CPF (máscara automática)
rastreio/             -> página de rastreamento
Gerando-Pagamento/    -> "Encomenda Localizada"
Upsell/01 02 03 04    -> ofertas pós-pagamento
Checkouts/            -> imagens de apoio
```

## Como publicar no GitHub Pages

1. Crie um repositório (ex.: `correios`) no GitHub.
2. Envie os arquivos:
   ```bash
   git remote add origin https://github.com/SEU_USUARIO/correios.git
   git push -u origin main
   ```
3. No repositório: **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main** / pasta **/ (root)**
   - Save
4. Em ~1 minuto o site fica em:
   `https://SEU_USUARIO.github.io/correios/inicio/`

## Domínio próprio (opcional)

1. **Settings → Pages → Custom domain** → digite o domínio → Save
   (isso cria um arquivo `CNAME` no repositório)
2. No painel do DNS do domínio, aponte:

   **Domínio raiz (ex.: correios.com.br)** — 4 registros A:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
   (opcional IPv6: `2606:50c0:8000::153`, `2606:50c0:8001::153`,
   `2606:50c0:8002::153`, `2606:50c0:8003::153`)

   **Subdomínio (ex.: www / oferta)** — 1 CNAME:
   ```
   www  CNAME  SEU_USUARIO.github.io
   ```
3. Volte em Settings → Pages e marque **Enforce HTTPS**.

## Observações

- GitHub Pages serve apenas arquivos estáticos (sem PHP). Este funil é 100% estático.
- O arquivo `.nojekyll` evita o processamento do Jekyll e mantém as pastas como estão.
- Limites do GitHub Pages: repositório até 1 GB, 100 GB de tráfego/mês.
- Os links de checkout apontam para o gateway (fora do GitHub), então funcionam normalmente.

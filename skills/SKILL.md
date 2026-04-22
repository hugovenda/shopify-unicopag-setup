---
name: shopify-unicopag-setup
description: End-to-end build of a Shopify store with UnicoPag as the checkout and payment gateway. Combines the design-first Theme DNA workflow (inherit from shopify-theme-design) with UnicoPag-specific phases — merchant account onboarding guidance, OAuth app creation with the scopes UnicoPag needs, hosted checkout subdomain configuration (CNAME to vercel-dns), product→offer sync, and cart→checkout redirect injection into the Shopify theme. Use whenever the merchant's payment provider answer is UnicoPag (not Shopify Payments, not Mercado Pago native, not Pagar.me direct).
---

# Shopify + UnicoPag Setup

## Overview

Build a Shopify store whose checkout is handled by UnicoPag. The merchant owns the Shopify storefront (catalog, theme, content) and UnicoPag owns the money path (PIX/cartão/boleto, gateway routing, order capture, fraud, cart recovery).

This skill assumes the design work is done via the `shopify-theme-design` methodology (Vibe Discovery → Theme DNA → HTML preview → Liquid). You can invoke that skill directly in Phases 1-6 below, or follow its principles inline.

## Priority Stack

1. **Merchant gets paid** — payments must flow end-to-end before anything else is polished
2. **Checkout UX feels like the store** — UnicoPag subdomain (`seguro.lojax.com.br`) must match brand
3. **Catalog stays in sync** — products created on Shopify appear as offers in UnicoPag
4. **Theme points to the right checkout** — no one should land on Shopify's native checkout by accident

---

## Phase 0 — UnicoPag Account Gate

**FIRST question in every session:**

> "Você já tem uma conta UnicoPag aprovada (KYC completo)? Se sim, me passa o email/subdomain dela. Se não, te guio no cadastro."

### If the user DOES have an account

Collect:
- Email da conta UnicoPag
- Domínio do checkout (se já configurado: `seguro.lojax.com.br`)
- Nome fantasia (pra consistência de branding)

Skip to Phase 1.

### If the user does NOT have an account

Walk them through signup. DO NOT attempt to automate this — KYC is manual by design.

**Steps to convey (verbatim):**

1. Acesse **[unicopag.com](https://unicopag.com)** → botão **Login** → **"Abrir conta"**
2. Preencha:
   - Nome completo
   - Email + senha
   - WhatsApp (vai receber código de 6 dígitos)
   - Nome do negócio
   - Tipo de conta: **PF ou PJ** (PJ recomendado para >R$5k/mês)
3. Valide o código recebido no WhatsApp
4. Clique no link de documentação enviado por **email**
5. Envie KYC:
   - RG ou CNH (frente e verso)
   - Selfie (biometria facial)
   - Comprovante de residência atualizado (até 3 meses)
6. Aguarde aprovação — chega notificação por WhatsApp. **SLA típico: 1-2 dias úteis**
7. Quando aprovar, volta aqui que a gente segue

**While they wait for KYC:**

The skill should offer to work on the **Shopify side in parallel** (Phases 1-6 — theme design + catalog bootstrap). When KYC clears, Phase 7 picks up seamlessly.

---

## Phases 1-6 — Shopify Store Build

**Invoke `shopify-theme-design` skill** (same local plugin directory). Follow its full workflow:

1. Vibe Discovery (7 questions)
2. Theme DNA document
3. HTML Preview (`preview/` folder with static HTML mockups)
4. Design Approval
5. HTML → Liquid conversion
6. Template composition + deploy

**Additional requirements specific to UnicoPag integration** — weave these into the Theme DNA / HTML phases:

- **Cart page must be minimal.** UnicoPag's checkout replaces Shopify's. The cart page should be a hand-off screen, not a full Shopify-style cart. Consider making "Add to Cart" actually mean "Go to UnicoPag Checkout" (single-step).
- **Trust badges on product page:** "Pagamento seguro via UnicoPag · PIX · Cartão · Boleto". Add to product template.
- **PIX-first messaging** if the merchant wants it: "PIX com 5-10% off" is common in BR and UnicoPag supports it natively.
- **Compliance footer:** "Pagamentos processados por UnicoPag Instituição de Pagamento" — required by BR payment regulation.

---

## Phase 7 — UnicoPag Connection (Shopify Partner + OAuth)

Fluxo oficial da UnicoPag (confirmado na doc pública, artigo [#h_a2bcdffe11](https://help.unicopag.com/pt-BR/articles/11987500-integracoes-com-plataformas-parceiras#h_a2bcdffe11)).

**Importante:** este fluxo é DIFERENTE do Dev Dashboard direto da loja. O app precisa ser criado numa **Shopify Partner organization** (conta de desenvolvedor) porque usa **Distribuição Personalizada** — método oficial da Shopify para apps privados instalados em uma única loja sem passar pelo App Store.

### 7.1 — Garantir conta Shopify Partner

1. Acesse [shopify.com/br/parcerias](https://www.shopify.com/br/parcerias) e faça login com a conta Shopify do lojista
2. Se NÃO tiver Partner account, criar agora:
   - **"Criar e configurar uma nova organização Parceira"**
   - Foco principal: **"Criação de Apps"**
   - Localização: **Brasil** + estado
   - Adicionar contato da empresa
   - **"Criar organização Parceira"**

### 7.2 — Abrir o Dev Dashboard dentro do Partners

No painel Shopify Partners, menu lateral esquerdo:

→ **Distribuição de apps → Todos os apps → Visitar o Dev Dashboard**

### 7.3 — Criar app de integração

No Dev Dashboard:

1. **"Criar App"** / "Create App"
2. Nome: `UnicoPag Integration` (ou o que o lojista preferir)
3. Na seção **URLs → URL do app**, cole exatamente:
   ```
   https://app.unicopag.com.br/integrations/shopify
   ```
4. **Desmarque** a opção logo abaixo do campo URL (tipicamente "Incorporar no admin Shopify")

### 7.4 — Configurar scopes

Role até **Access → Scopes** e cole EXATAMENTE esta lista (os 8 scopes que a UnicoPag precisa):

```
read_customers,write_customers,read_orders,write_orders,read_products,write_products,read_themes,write_themes
```

Salvar: **Release → Release**.

> Nota sobre encoding/gotchas: este caminho contorna o problema de `use_legacy_install_flow` porque usa Distribuição Personalizada (fluxo oficial de app privado), não OAuth improvisado contra a loja.

### 7.5 — Gerar link de instalação personalizada

Ainda no Dev Dashboard:

1. Clique no **nome da app**
2. **Distribution → Select distribution method**
3. Abre aba com Shopify Partner
4. **"Distribuição Personalizada" → Selecionar → "Selecionar distribuição personalizada"**
5. Cole o domínio principal da loja no formato `xxx.myshopify.com`
   - Onde achar: **Shopify admin → Configurações → Domínios** → copia o marcado como "domínio principal"
6. **"Gerar link"**
7. Copie o link gerado (botão **Copiar**)

### 7.6 — Instalar o app na loja

1. Abra aba nova, cole o link da etapa anterior
2. Login Shopify se necessário, selecionar loja
3. Clique em **"Instalar"**
4. Você é redirecionado automaticamente para a **UnicoPag** (página **"Configure as credenciais OAuth"**)

### 7.7 — Pegar credenciais e colar na UnicoPag

Volte à aba do Dev Dashboard:

1. **Settings → Credentials**
2. Copie o **Client ID**
3. Revele e copie o **Client Secret**
4. Cole ambos na página UnicoPag que abriu no passo anterior
5. Clique em **"Instalar"** na página UnicoPag

### 7.8 — Efetivar no dashboard UnicoPag

Após clicar "Instalar", a UnicoPag redireciona para o **dashboard → menu Integrações**:

1. Localize **"Shopify"** na lista de integrações
2. Clique no botão verde **"Sim, Efetivar a Integração"**
3. Confirmação de "loja conectada"

### 7.9 — Sem API pública pra integração

**Não existe** (nem é necessária). O fluxo 7.1–7.8 via Partner + Distribuição Personalizada é o caminho oficial e completo. A UnicoPag guarda o token `shpat_*` internamente após a efetivação e cuida do resto via os scopes concedidos (produtos, pedidos, clientes, tema).

Se algum dia precisar automatizar a conexão programaticamente (ex: onboarding em massa de clientes UnicoPag), falar com o time de devs — não é caso de uso de lojista comum.

---

## Phase 8 — Checkout Configuration (UnicoPag Dashboard)

Caminho mestre no dashboard UnicoPag: menu **Checkout**. Todos os submenus abaixo vivem ali.

### 8.1 — Dados da Loja

`Checkout → Dados da Loja`

Preencher:
- Razão social e CNPJ
- Endereço fiscal completo
- Contato de suporte (email + WhatsApp) exibido no rodapé do checkout

### 8.2 — Domínio Personalizado

`Checkout → Domínio Personalizado`

**Padrão:** `seguro.<dominio-da-loja>.com.br` (prefixo `seguro.` é fixo; não é customizável).

**Passos do lojista:**

1. Ter domínio próprio registrado (ex: `lumijoias.com.br`)
2. No painel UnicoPag, campo **"Domínio personalizado no checkout"**: inserir `seguro.lumijoias.com.br` e salvar
3. No painel DNS do registrar, criar registro:
   - **Tipo:** CNAME
   - **Nome:** `seguro`
   - **Valor:** `b35243e61bf35313.vercel-dns-016.com`

**Registrars documentados** (caminho exato no painel de cada um):

| Registrar | Caminho |
|---|---|
| **Registro.br** | Domínio → Servidor DNS → Editar Zona DNS → Adicionar registro |
| **GoDaddy** | Meus Produtos → Lista de Domínios Registrados → DNS |
| **Hostinger** | Domínios → Gerenciar Domínios → Adicionar domínio |
| **HostGator** | Hospedagem → Ver detalhes → Domínios → Editor de Zona DNS → Gerenciar → Adicionar registro |

Propagação DNS: tipicamente 15min–24h. Vercel valida e emite TLS automático após propagação.

### 8.3 — Métodos de Pagamento

`Checkout → Personalização → Métodos de Pagamento`

**Toggles:**
- ✅ **Cartão de crédito** (sempre ativo, não desligável)
- ☑️ **PIX** (toggle on/off)
- ☑️ **Boleto** (toggle on/off)

**Parcelamento cartão:** padrão 1x até **12x**. Defina o padrão aqui.

**Desconto por método de pagamento:**

`Checkout → Métodos de Pagamentos → Desconto Percentual por Método de Pagamento`

Campo por método (PIX, boleto, cartão à vista). Convenção do mercado BR: **PIX com 5–10% off** puxa conversão.

### 8.4 — Gateway Principal

`Checkout → Métodos de Pagamentos → Gateways por método de pagamento`

**Default para conta nova:** gateway **UnicoPag próprio** — plug-and-play, sem precisar colar API key externa.

**Multi-gateway (opcional):** cada método (cartão, PIX, boleto) pode apontar pra gateway diferente. Ex: cartão via Pagar.me, PIX via UnicoPag, boleto via Mercado Pago. Cada gateway externo exige credenciais do lojista coladas no submenu correspondente.

### 8.5 — Personalização Visual do Checkout

`Checkout → Personalização`

Subseções:

- **Cabeçalho** — logo (500×150 recomendado), favicon (quadrado)
- **Cores** — títulos, descrições, etapas ativas, total, tags de desconto, botões primários/secundários/terciários, cabeçalho/rodapé
- **Customização do checkout CSS** — código CSS custom (recomendado para devs)
- **Script Customizado** — pixels de tracking externos (Hotjar, Smartlook, Outbrain, Meta Pixel customizado, etc)
- **Cronômetro** — countdown com texto customizável (urgência)
- **Página de Obrigado** — conteúdo pós-compra (mensagem, CTA, link pra Instagram, etc)

**Para manter coerência com o tema Lumi/Theme DNA:** use as mesmas cores do storefront (off-white, dourado champagne, preto grafite) pra que comprador não sinta troca de marca ao chegar no checkout.

### 8.6 — Campos Personalizados

`Checkout → Campos Personalizados`

Adiciona campos extras de captura:
- Instruções de entrega
- Opções de presente (bilhete escrito à mão, embalagem especial)
- Preferências do cliente
- Dados de faturamento extras

Pra Lumi (semijoias): campo "Bilhete de presente (até 80 chars)" faz sentido — a seção editorial já promete isso.

### 8.7 — Regras de Desconto e Frete Grátis

`Checkout → Regras de Descontos e Frete Grátis`

Cupons, vouchers, frete grátis acima de X reais. A skill pode sugerir por default: **frete grátis acima de R$ 199** (coerente com o marquee do tema Lumi).

### 8.8 — Como a Shopify "passa o bastão" pra UnicoPag

**Automático.** Após a efetivação da integração (Fase 7.8), a UnicoPag usa o scope `write_themes` concedido pra **injetar o snippet de redirect direto no `layout/theme.liquid`** da loja. Não tem passo manual — não cole snippet, não mexa no tema.

**Sinal de que já aconteceu:** clicar "Adicionar ao Carrinho" / "Comprar" → cair em `seguro.<dominio>.com.br` em vez de `/cart` ou `/checkout` da Shopify.

**Única situação onde o lojista precisa mexer no tema:** se já tiver outro checkout instalado (Yampi, Cartpanda, etc). Aí o snippet do concorrente conflita com o da UnicoPag e precisa ser removido:

`Shopify admin → Loja Virtual → Temas → Ações → Editar código → theme.liquid`

Busca (Ctrl+F) por marcadores como:
- `<!-- Não remova. Checkout Yampi. -->`
- `{% capture yampi_snippet_content %}`
- `<!-- Don't remove. Cartpanda Checkout. -->`

Deleta o bloco inteiro do checkout anterior. Salva. Pronto — a UnicoPag assume.

### 8.9 — Smoke test visual

Antes de sair dessa fase:

1. Abra o storefront Shopify (com senha desativada ou em preview)
2. Clique em um produto → "Adicionar ao carrinho" / "Comprar"
3. Deve redirecionar pra `seguro.<dominio>.com.br` com o produto como offer
4. Checkout da UnicoPag aparece com a paleta customizada
5. Formas de pagamento exibem conforme configurado (ex: PIX em destaque com desconto)

---

## Phase 9 — Catalog Sync + Offer Mapping

### 9.1 — Sync de produtos Shopify → offers UnicoPag

**Automático.** Com os scopes `read_products,write_products` concedidos na Fase 7, a UnicoPag puxa o catálogo da Shopify e transforma cada produto publicado numa **offer** dentro do dashboard UnicoPag. Variants (tamanho, cor) são tratadas internamente — o lojista não precisa mapear nada à mão.

**Botão manual de sync (fallback):** se o sync automático atrasar (raro), no dashboard UnicoPag:

`Produtos → botão "Sincronizar"`

Força um pull imediato do catálogo Shopify. Usar só se notar discrepância.

**O que o lojista NÃO precisa fazer:**
- Criar offer manualmente pra cada produto
- Mapear SKU/variant por variant
- Configurar webhooks de produto

**O que o lojista faz dentro da UnicoPag após sync inicial** (opcional, pra otimizar conversão):
- Anexar order bump a uma offer (ex: caixinha presente + bilhete)
- Montar upsell chain (1-click após compra)
- Ajustar copy da offer (headline, CTA) se quiser diferente do Shopify

### 9.2 — Order bumps recomendados pra semijoias (exemplo pra Lumi)

A skill pode sugerir bumps automaticamente depois do sync inicial:

- Offer "Anel" → bump **"Caixinha presente + bilhete escrito à mão"** (R$ 9,90)
- Offer "Colar" → bump **"Brinco complementar do mesmo conjunto"** (30% off)
- Offer "Conjunto" → upsell pós-compra **"Estojo de viagem Lumi"** (1-click)

Configuração em `Ofertas → [offer] → Order Bump / Upsell` no dashboard UnicoPag.

### 9.3 — Webhooks e sincronização de status

**Também automático.** Toda a comunicação Shopify ↔ UnicoPag é gerenciada pela integração oficial — o lojista não configura webhook nenhum:

- Pedido cai no checkout UnicoPag → UnicoPag cria order correspondente na Shopify (via `write_orders`)
- Pagamento aprovado na UnicoPag → Shopify recebe update e marca pedido como "pago"
- Produto editado na Shopify → offer correspondente atualiza no UnicoPag
- Cliente novo no checkout → aparece em ambas as plataformas

Se quiser ver o status de cada pedido em tempo real: `Vendas → Pedidos` no dashboard UnicoPag. Espelha também em `Pedidos` no admin Shopify.

---

## Phase 10 — QA & Go-Live Checklist

### Checkout funcional

- [ ] Abrir produto no Shopify → clicar "Comprar" → cair em `seguro.loja.com.br/*`
- [ ] Tela do checkout UnicoPag carrega com branding do lojista
- [ ] PIX gera QR Code válido (teste de R$ 1,00 real; reembolsar depois)
- [ ] Cartão em ambiente de produção com cartão do lojista (R$ 1,00, reembolsar)
- [ ] Boleto emite PDF com dados corretos
- [ ] Após pagamento, pedido aparece na Shopify como "pago"
- [ ] Email de confirmação sai pro comprador

### Branding

- [ ] Logo da loja no header do checkout UnicoPag
- [ ] Paleta do checkout condiz com o storefront
- [ ] Footer tem CNPJ + razão social + contato

### Compliance BR

- [ ] Política de privacidade linka na Shopify E no checkout UnicoPag
- [ ] Termos de uso idem
- [ ] Política de trocas/devolução (CDC: 7 dias)
- [ ] Dados do fornecedor (razão social + CNPJ + endereço) visíveis no rodapé

### Fiscal

- [ ] Emissão de NF-e configurada (via integração UnicoPag ou plugin à parte)
- [ ] Alíquotas de ICMS configuradas por estado se vender físico

### Domínio próprio

- [ ] `lojaX.com.br` aponta pra Shopify (CNAME)
- [ ] `seguro.lojaX.com.br` aponta pra UnicoPag (CNAME)
- [ ] TLS ativo nos dois

### Performance

- [ ] Lighthouse ≥ 85 no desktop, ≥ 70 no mobile
- [ ] Imagens otimizadas (Shopify CDN + WebP)

### Go-live

- [ ] Remover senha da Shopify (requer endereço da empresa cadastrado)
- [ ] Primeiro pedido de teste com cliente real (amigo/familiar)
- [ ] Monitorar primeiras 48h

---

## Known Gaps

Nenhuma. v1.0.0 cobre o fluxo completo.

**Princípios confirmados pelo time UnicoPag (Hugo Venda, Abr 2026):**

- API pública pra integração **não existe e não é necessária** — Partner + Distribuição Personalizada + OAuth já cobre 100% do caso de uso de lojista.
- Snippet no theme.liquid é **injetado automaticamente** pela UnicoPag (via scope `write_themes`) quando a integração é efetivada. Sem passo manual pro lojista.
- Sync de produtos → offers é **automático** pelos scopes concedidos. Botão "Sincronizar" na aba Produtos existe como fallback mas raramente é necessário. Variants são tratadas internamente.
- Webhooks Shopify↔UnicoPag são **orquestrados pela integração** — lojista não configura nada. Status de pedido/pagamento espelha automaticamente.

**Resumo operacional:** se o lojista seguiu as Fases 0-8 corretamente, as Fases 9-10 são basicamente checklist de validação, não de configuração.

---

## Integration Decision Matrix

Quando usar cada skill:

| Cenário | Skill |
|---|---|
| Só tema Shopify, sem decidir gateway ainda | `shopify-theme-design` |
| Loja com Shopify Payments / Mercado Pago / Pagar.me direto | `shopify-theme-design` |
| Loja com UnicoPag como checkout/gateway | **`shopify-unicopag-setup`** (este) |
| Loja já existente no Shopify, só adicionar UnicoPag | Use só Fases 7-10 deste skill |
| Loja UnicoPag sem Shopify (só UnicoDrop/UnicoPages) | **(skill futura — não coberta aqui)** |

---

## References

- UnicoPag Help Center: https://help.unicopag.com/pt-BR/
- Como criar conta: https://help.unicopag.com/pt-BR/articles/11987443-como-criar-sua-conta-na-unicopag
- Integração de lojas: https://help.unicopag.com/pt-BR/articles/11994060
- Plataformas parceiras: https://help.unicopag.com/pt-BR/articles/11987500
- Checkout e domínio: https://help.unicopag.com/pt-BR/articles/11993880
- Shopify Theme Design skill: `~/.claude/plugins/local/shopify-theme-design/`
- Shopify CLI docs: https://shopify.dev/docs/themes/tools/cli
- Shopify Admin API: https://shopify.dev/docs/api/admin

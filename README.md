# shopify-unicopag-setup

A [Claude Code](https://claude.com/claude-code) skill that takes any merchant from "I want to open a store" to "my Shopify is live with UnicoPag checkout" — end to end.

## What it does

- Guides the merchant through **UnicoPag account creation** (if they don't have one yet) — signup URL, required docs, KYC timeline
- Drives the **Shopify theme build** using the [Theme DNA methodology](https://github.com/dylanreed/shopify-theme-design) (Vibe Discovery → DNA → HTML preview → Liquid)
- Walks through the **Shopify Partner + Dev Dashboard + Distribuição Personalizada** flow with the exact 8 steps UnicoPag requires (scopes, URLs, labels)
- Documents the **UnicoPag dashboard paths** for checkout configuration — domain CNAME (with steps for Registro.br / GoDaddy / Hostinger / HostGator), payment methods (PIX/cartão/boleto, parcelamento, desconto por método), gateway routing, visual personalization (logo, cores, CSS custom, script custom)
- Provides a **go-live QA checklist** covering checkout flow, branding, compliance (BR), fiscal, DNS, performance

## What it doesn't do

- **Does not automate UnicoPag account signup.** KYC is manual by design — the skill points the user to unicopag.com/signup and waits for approval (typical SLA: 1-2 business days)
- **Does not require a public API.** The integration uses Shopify Partner's Distribuição Personalizada + OAuth — no UnicoPag-internal API needed

## Who it's for

- Merchants opening a Shopify store in Brazil who chose UnicoPag as the payment provider
- Developers / agencies setting up stores for clients on UnicoPag
- UnicoPag's own onboarding team as a standardized playbook

## Install (as a Claude Code plugin)

```bash
cd ~/.claude/plugins/local
git clone https://github.com/<your-username>/shopify-unicopag-setup.git
```

Restart Claude Code. Trigger with `/shopify-unicopag-setup` or mentions like "criar loja shopify com unicopag", "integrar unicopag na shopify".

## Dependencies

Works standalone, but best combined with:

- **[dylanreed/shopify-theme-design](https://github.com/dylanreed/shopify-theme-design)** — the Theme DNA methodology used in Phases 1-6. Install both for the complete flow.

## Workflow (11 phases)

| Phase | Scope |
|---|---|
| 0 | UnicoPag account gate (signup guidance + KYC wait) |
| 1-6 | Shopify store build (inherits from `shopify-theme-design`) |
| 7 | UnicoPag integration — Shopify Partner + app + OAuth (8 exact steps) |
| 8 | Checkout configuration — domain, payment methods, personalization |
| 9 | Catalog sync verification (automatic via scopes) |
| 10 | QA + go-live checklist |

Full phase detail in [`skills/SKILL.md`](skills/SKILL.md).

## Sourced from

- UnicoPag public help center: https://help.unicopag.com/pt-BR/
- Internal confirmation from Hugo Venda (CEO UnicoPag) for gaps the public docs don't cover
- Real-world execution experience with a pilot merchant (Lumi Joias, April 2026)

## License

MIT — see [LICENSE](LICENSE).

## Credit

Designed and drafted by [Hugo Venda](https://github.com/unicopag) (CEO UnicoPag) with Claude as co-author. Built on top of [dylanreed/shopify-theme-design](https://github.com/dylanreed/shopify-theme-design).

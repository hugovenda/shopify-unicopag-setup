# Shopify + UnicoPag Setup Plugin

## Overview

End-to-end skill that turns "I want to open a store" into "my Shopify is live and my checkout is UnicoPag". Combines the design-first Theme DNA workflow (from `shopify-theme-design`) with a UnicoPag integration layer: hosted checkout on merchant subdomain, PIX/cartão/boleto, catalog sync, cart→checkout redirect.

## Skills Included

| Skill | Trigger | Purpose |
|-------|---------|---------|
| shopify-unicopag-setup | "criar loja shopify com unicopag", "integrar unicopag na shopify", "abrir loja unicopag", "unicopag checkout shopify", "setup loja unicopag" | Full store setup with UnicoPag as the payment layer |

## When to use

Use this skill — NOT `shopify-theme-design` alone — whenever the merchant's answer to "qual checkout/gateway?" is UnicoPag. The two skills share the design workflow; this one adds the integration layer on top.

## Pre-requisites

- User needs a UnicoPag account (the skill walks them through signup if they don't have one — KYC is manual, 1-2 business days typical).
- User needs a Shopify account ($1/3-months trial works fine for setup; upgrade before going live).
- Brazilian CNPJ (preferred) or CPF for UnicoPag KYC.

## Workflow

1. **Phase 0** — UnicoPag account gate (signup guidance if needed, KYC tracking)
2. **Phases 1-6** — Inherit `shopify-theme-design` (Vibe Discovery → Theme DNA → HTML preview → Liquid → deploy)
3. **Phase 7** — UnicoPag connection (Shopify app, OAuth, import into UnicoPag dashboard)
4. **Phase 8** — Checkout integration (subdomain CNAME, cart redirect, payment methods)
5. **Phase 9** — Catalog sync + offer mapping (products → offers, bumps, upsells)
6. **Phase 10** — QA & go-live checklist

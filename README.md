# Doubao AI Manager — Odoo Apps Store distribution

This repository is the App Store distribution of the `doubao_ai_manager` module for Odoo 20.
The `20.0` branch is the one registered on the Odoo Apps Store.

[![Odoo 20](https://img.shields.io/badge/Odoo-20.0-714B67)](https://www.odoo.com)
[![License: LGPL-3](https://img.shields.io/badge/License-LGPL--3-blue)](LICENSE)

## What the module does

- **Cross-ledger reconciliation** — sales order ↔ invoice ↔ payment, purchase order ↔ receipt ↔ vendor bill, stock valuation ↔ inventory account balance. Each run stores documents checked, differences, severe differences and total amount; every difference is a line with severity, document, partner, expected/actual amount and handling status.
- **AI customer service** — incoming mail becomes tickets; the module grounds answers in an FAQ knowledge base and asks an OpenAI-compatible model. Confidence gate, grounding gate, sensitive-topic gate, commitment check and prompt-injection defence all run server-side; anything doubtful stays a draft for a human.
- **Provider agnostic** — any OpenAI-compatible chat endpoint (Volcengine Ark / Doubao is the reference setup). Without a key the module falls back to keyword FAQ matching.
- **Observability** — per-call log (purpose, model, duration, HTTP status, retries, tokens, provider error), retry on transient failures, circuit breaker, reply deadline per ticket.

## Installation

1. Copy `doubao_ai_manager` into your addons path, restart Odoo, update the apps list.
2. Install **Doubao AI Manager** (dependencies: base, mail, account, sale, purchase, stock, stock_account).
3. Configure the endpoint, key and model under *Doubao AI Manager → Configuration → AI Settings*.

Not installable on Odoo Online (the module contains Python code).

## Source and issues

- Development repository: https://github.com/wangwhai-wh/odoo20-cn-addons
- Issues and support: 317102972@qq.com

## License

LGPL-3. See [LICENSE](LICENSE). Odoo is a trademark of Odoo S.A.; this module is an independent community module and is not published or endorsed by Odoo S.A.

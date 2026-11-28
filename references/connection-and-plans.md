# Connection and plans

- MakeBox for Nova Poshta is part of MakeBox for Ukraine: one account and one subscription for the Nova Poshta, Prom, Horoshop and Ukrposhta connectors.
- The seller adds their Nova Poshta API key on https://ua.makebox.ai/account/connections. It is checked right away and stored encrypted. The assistant never sees it and must never ask for it in the chat.
- Where the key comes from: Nova Poshta business cabinet → Settings → Security → API keys → Create key.
- `get_account_status` tells whether the connector is active in the plan, whether the key works and which sender name Nova Poshta reported for it.
- Plans and the active connectors are managed on https://ua.makebox.ai/account; plan options are on https://ua.makebox.ai/pricing.
- Problems that keep happening: sales@makebox.ai.

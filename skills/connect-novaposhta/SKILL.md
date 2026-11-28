---
name: connect-novaposhta
description: Check that MakeBox for Nova Poshta is active and the Nova Poshta API key works, explain where to add or replace the key, and explain connector errors.
---

# Connect Nova Poshta and check the status

Read [connection and plans](../../references/connection-and-plans.md).

1. Call `get_account_status` at the start of any task.
2. `next_step` tells what to do:
   - `connector-not-in-plan`: the connector is not active in the seller's plan; give the account page from the result.
   - `add-api-key` or `replace-api-key`: give the connections page from the result and the path in the Nova Poshta cabinet (Settings → Security → API keys). Ask the seller to say when it is done, then call `get_account_status` again.
   - `ready`: say which sender name Nova Poshta reported (`reported_name`) and continue.
3. Never ask for the API key, passwords or codes in the chat, and never accept one pasted there: ask the seller to use the connections page instead.

When a tool refuses, relay its `error`, `detail` and `hint` as given.

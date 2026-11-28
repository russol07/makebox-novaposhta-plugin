---
name: create-waybill
description: Prepare, quote and create a Nova Poshta waybill (ЕН/ТТН) for an order after the seller approves it; edit or delete waybills that were not handed over yet.
---

# Create a waybill

Read the [Nova Poshta field guide](../../references/novaposhta-field-guide.md). Find ids with [find branches and recipients](../find-branches-and-recipients/SKILL.md).

1. Collect: recipient name and phone, town and branch (or parcel locker, or street address), what is inside, weight, number of seats and their sizes, declared value, who pays for delivery, and whether money is collected on delivery.
2. Quote: `calculate_delivery_price` and `get_delivery_date` with both CityRefs. Mention Nova Poshta's warnings (for example a raised weight).
3. Show the full waybill in one block:
   - sender and branch;
   - recipient, phone and branch or address;
   - service type, cargo type, weight, seats and sizes, description, declared value;
   - payer and payment method;
   - cash on delivery or payment control amount (never both);
   - the quoted price and date.
4. Only after the seller says yes to that exact waybill: `create_waybill` with `confirm: true`. Report the waybill number (`IntDocNumber`), cost and estimated delivery date.
5. If the answer is unknown (timeout, network), do not repeat. Check `list_waybills` for today first.

## Several orders
Prepare each waybill, show them as a numbered list, and create only the ones the seller approved.

## Edit or delete
- Not handed over yet: `update_waybill` with the full set of fields and the waybill `ref`, or `delete_waybills`. Both need approval and `confirm: true`.
- Already shipped: use [returns, redirection and changes](../returns-and-changes/SKILL.md).

## With MakeBox for Prom
If the order came from Prom.ua and that connector is active too, offer to write the new waybill number back into the Prom order.

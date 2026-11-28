---
name: returns-and-changes
description: Order a return to the sender, redirect a parcel in transit, or change data of a shipped Nova Poshta waybill (payer, recipient contact, money on delivery); list and cancel such orders.
---

# Returns, redirection and changes

These orders may cost money. Always check first and get the seller's approval.

1. `check_service_possible` with `kind` (`return`, `redirect` or `change`) and the waybill number. If it is not possible, say so with Nova Poshta's reason.
2. Return: `list_return_reasons`, then subtypes with `reason_ref`. Ask where the parcel goes back: a saved address from the check result, or a branch. Show the terms, then `create_return_order` with `confirm: true`.
3. Redirect: collect the new branch or address and the recipient's name and phone, who orders it (sender or recipient), payer and payment method. Show it, then `create_redirect_order` with `confirm: true`.
4. Change data: payer, payment method, recipient contact, cash on delivery or payment control amount. Show the change, then `create_change_order` with `confirm: true`.
5. `list_service_orders` shows existing orders of one kind; `cancel_service_order` cancels one after approval.

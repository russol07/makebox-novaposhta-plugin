---
name: find-branches-and-recipients
description: Find Ukrainian towns, streets, Nova Poshta branches and parcel lockers, the seller's sender profile, and create or update recipients and their addresses.
---

# Find branches and recipients

Read the [Nova Poshta field guide](../../references/novaposhta-field-guide.md).

## Towns and branches
1. `search_settlements` with the town name. If several match, ask which one (region and district are in the result). Keep both `Ref` (SettlementRef) and `DeliveryCity` (CityRef).
2. `list_warehouses` with `city_ref` and, if the seller named one, `number` or `find`. For parcel lockers, filter by the locker type from `list_warehouse_types` and check the locker's own limits.
3. Door delivery: `search_streets` with the SettlementRef, then the house number.
4. `find_nearest_warehouse` turns a free-text address into the nearest branch.

## Sender
- `list_counterparties` kind `Sender` gives the seller's sender profiles; `list_contact_persons` and `list_counterparty_addresses` give the contact and saved addresses. If there are several senders, ask which one.

## Recipients
- Look up first: `list_counterparties` kind `Recipient` with `find`.
- New private person: show name and phone, then `save_counterparty` with `type: PrivatePerson`, `kind: Recipient`, `confirm: true` after approval. Keep the counterparty `Ref` and its contact person `Ref` from the result.
- Door delivery needs a saved address: `save_counterparty_address` after approval.
- Deleting a recipient, contact or address (`delete_counterparty_record`) is irreversible: confirm first.

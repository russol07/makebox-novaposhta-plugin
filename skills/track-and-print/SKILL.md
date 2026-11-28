---
name: track-and-print
description: Track Nova Poshta parcels, list the seller's waybills, print waybills and stickers, and group waybills into registers for hand-over.
---

# Track, list, print and registers

## Track
- `track_parcels` with up to 100 numbers. Add the sender's or recipient's phone to get full details.
- Summarise by status and point out parcels waiting at a branch, returned or with unpaid storage.

## List
- `list_waybills` with `date_from` and `date_to` (keep the range short, for example a week).

## Print
- `get_print_link` with `kind` `waybill`, `marking_85x85` or `marking_100x100` and the waybill numbers. Give the link to the seller exactly as returned; it works for 15 minutes and never contains the API key.

## Registers
- `list_registers` shows registers; with `ref`, one register.
- `add_to_register` adds waybills (creates a register when `ref` is omitted), `remove_from_register` takes them out, `delete_registers` disbands registers. All need approval and `confirm: true`.

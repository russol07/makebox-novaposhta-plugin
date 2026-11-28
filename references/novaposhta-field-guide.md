# Nova Poshta field guide

## Ids
- Every object has a `Ref` (36-character GUID). Waybills also have a number (`IntDocNumber`, 14 digits).
- Towns have two ids. **SettlementRef** is `Ref` from `search_settlements` or `list_settlements`. **CityRef** is `DeliveryCity` from `search_settlements` or `Ref` from `list_cities`. Price, delivery date, waybills and `list_warehouses(city_ref)` need **CityRef**.
- A waybill needs: sender counterparty, its contact person, the sender branch (or saved address for door pickup), sender CityRef and phone; the same five for the recipient.

## Values
- Service types: `WarehouseWarehouse`, `WarehouseDoors`, `DoorsWarehouse`, `DoorsDoors`, `WarehousePostomat`, `DoorsPostomat`.
- Cargo types: `Parcel`, `Cargo`, `Documents`, `TiresWheels`, `Pallet`.
- Payer: `Sender`, `Recipient`, `ThirdPerson`. Payment: `Cash`, `NonCash` (non-cash for the sender needs a contract; check `get_counterparty_options`).
- Phones are sent as `380XXXXXXXXX`; dates as `dd.mm.yyyy` (the tools convert `yyyy-mm-dd`).

## Money on delivery
- **Cash on delivery** (money transfer, `cash_on_delivery`): for senders who are private persons.
- **Payment control** (Контроль оплати, `payment_control_amount`): money goes to the sender's bank account; needs a contract. Since 2024 sole proprietors and companies receive money on delivery this way.
- Never both on one waybill. Payment control does not work for parcel lockers.

## Parcel lockers
- Each locker has its own limits in `list_warehouses`: `TotalMaxWeightAllowed`, `SendingLimitationsOnDimensions` / `ReceivingLimitationsOnDimensions`, `MaxDeclaredCost`. Check them before proposing a locker.
- Locker waybills need per-seat sizes (`seats`) and cargo type `Parcel` or `Documents`.

## Sizes and weight
- Per-seat sizes change the price (volumetric weight). Nova Poshta raises very small weights to its minimum and says so in `warnings`.

## Tracking
- Up to 100 numbers per call. Add the sender's or recipient's phone for full details.

## Personal data
- Results contain the seller's customers' names, phones and addresses. Use them only for the seller's request. MakeBox does not store them.

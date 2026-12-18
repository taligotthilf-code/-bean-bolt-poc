# Bean & Bolt order intake POC

## Customer

\<Who Bean & Bolt is and who uses this tool, in two sentences.\>

## What this app does

\<One sentence: what goes in, what comes out.\> \<payments, invoices, stock levels, and sending anything to customers. Dana stays in charge of what goes to the roasting team.\>

## Data

- Catalog: catalog.json&nbsp;  
- Sample messages: sample-orders.json  
- Order format: \<the 8 products. Prices are per bag, in ILS.\>{  
- &nbsp;&nbsp;"customer": "Harbor Books Café",  
- &nbsp;&nbsp;"delivery\_date": "2026-12-09",  
- &nbsp;&nbsp;"items": \[  
- &nbsp;&nbsp;&nbsp;&nbsp;{ "sku": "GUA-ANT-1K", "quantity": 2 },  
- &nbsp;&nbsp;&nbsp;&nbsp;{ "sku": "BRA-CER-1K", "quantity": 2 }  
- &nbsp;&nbsp;\],  
- &nbsp;&nbsp;"needs\_clarification": false,  
- &nbsp;&nbsp;"questions": \[\],  
- &nbsp;&nbsp;"notes": ""  
- }  
- &nbsp;

## Rules (always apply, no judgment needed)

## Business rules

\<An order can contain only items from the catalog, by SKU.\>

\<Quantities are whole bags.\>

\<The minimum order is 3 bags.\>

\<Deliveries are Sunday to Thursday. There are no deliveries on Friday or Saturday.\>

\<An order received before 14:00 can be delivered on the next delivery day. An order received at 14:00 or later can be delivered on the delivery day after that, at the earliest.\>

\<"The usual" means the customer's standing order (below).\>

\<When the message does not say which bag size, ask. Do not guess\>

\<When the message asks for an item that is not in the catalog, do not substitute. Ask\>

Judgment calls

- \<when Claude may interpret, for example "the usual"\>  
- \<when Claude must ask instead, with the question to ask\>

## Never

- **Not in scope:** payments, invoices, stock levels, and sending anything to customers. Dana stays in charge of what goes to the roasting team.

## Example

Message:Standing orders

| Customer | Standing order |
| :---- | :---- |
| Office Hub | 4 × ETH-YIR-1K, 2 × HOUSE-ESP-1K |
| Green Desk | 3 × COL-HUI-1K |

- &nbsp;

the correct order JSON\>&nbsp;  
Order: `[`

- `&nbsp;&nbsp;{ "sku": "ETH-YIR-1K", "name": "Ethiopia Yirgacheffe", "roast": "light", "bag": "1 kg", "price": 120 },`  
- `&nbsp;&nbsp;{ "sku": "ETH-YIR-250", "name": "Ethiopia Yirgacheffe", "roast": "light", "bag": "250 g", "price": 36 },`  
- `&nbsp;&nbsp;{ "sku": "COL-HUI-1K", "name": "Colombia Huila", "roast": "medium", "bag": "1 kg", "price": 105 },`  
- `&nbsp;&nbsp;{ "sku": "GUA-ANT-1K", "name": "Guatemala Antigua", "roast": "medium", "bag": "1 kg", "price": 115 },`  
- `&nbsp;&nbsp;{ "sku": "BRA-CER-1K", "name": "Brazil Cerrado", "roast": "medium-dark", "bag": "1 kg", "price": 90 },`  
- `&nbsp;&nbsp;{ "sku": "HOUSE-ESP-1K", "name": "House Espresso blend", "roast": "dark", "bag": "1 kg", "price": 95 },`  
- `&nbsp;&nbsp;{ "sku": "HOUSE-ESP-250", "name": "House Espresso blend", "roast": "dark", "bag": "250 g", "price": 28 },`  
- `&nbsp;&nbsp;{ "sku": "DECAF-COL-1K", "name": "Decaf Colombia", "roast": "medium", "bag": "1 kg", "price": 110 }`  
- `]`

&nbsp;

&nbsp;
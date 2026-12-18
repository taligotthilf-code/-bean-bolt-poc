# Expected outputs

## Example (not a sample message)

Customer: Corner Café Received: Sunday 2026-12-06 08:30 Message: "3 kg Guatemala for Monday" Expected order: { "customer": "Corner Café", "delivery\_date": "2026-12-07", "items": \[ { "sku": "GUA-ANT-1K", "quantity": 3 } \], "needs\_clarification": false, "questions": \[\], "notes": "" } Why this is correct: 3 kg \= three 1 kg bags, which meets the 3-bag minimum. Received before 14:00, so Monday, the next delivery day, is allowed.

## Case 1: clean

Sample ID: Expected order: Why this is correct:`"Hi Dana, for Tuesday please: 6 kg house espresso and 2 kg Colombia. Thanks!”_`

`We need 10 x 250g Yirgacheffe and 5 x 1kg Brazil, delivery Friday`

## Case 2: ambiguous

Sample ID: Expected order: Question to the customer: Why this is correct: `Same as usual but double the Ethiopian this week -add 1 decaf to tuesday's order pls`

`the usual, as early as you can`

## Case 3: out of catalog

Sample ID: Expected order: Question to the customer: Why this is correct:

`Can we get 4 bags of the Kenyan you had last month + 3 espresso`
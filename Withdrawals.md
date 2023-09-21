
## Create withdrawal

| param                 | description                                           | type          |
| --------------------- | ----------------------------------------------------- | ------------- |
| amount                | withdrawal amount                                     | number(float) |
| currencyCode          | withdrawal currency                                   | string        |
| fromAddress           | Elegro wallet address                                 | string        |
| recipientCardNumber   | card number for funding                               | string        |
| notes                 | notes (optional)                                      | string        |


Request:

```http
POST /business/card/withdrawal/create

Date: {{DATE_IN_MS}}
X-API-KEY: {{YOUR_PUBLIC_KEY}}
Authorization: Bearer {{CALCULATED_SIGNATURE}}
Content-type: application/json

{
  "amount": 100,
  "currencyCode": "EUR",
  "fromAddress": "EURELEGROWALLETADDRESS123456789",
  "recipientCardNumber": "4111111111111111",
  "notes": "Some optional notes"
}
```

Response:

```json
{
  "message": "Transaction successfully created",
  "data": {
    "transactionId": "12351bbtim403254"
  }
}
```

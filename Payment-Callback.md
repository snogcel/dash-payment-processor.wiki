**Endpoint:** Supplied by caller.

**Method:** `POST`

When a payment is made to a deposit address on the Dash network, the callback URL is invoke with the following data/format. To determine if full payment has been received, compare `payment_received_amount_duffs` with `amount_duffs`.

### Body (Sample)
     {
        "receiver_id": "1pESOVdm4vVZ2k9IDwV6ULhi9Ye5zdOF",
        "username": "user@example.com",
        "dash_payment_address": "yQEbCiYpAAszbU1FngfdAcyVA2GaLvYqMa",
        "amount_fiat": 100.07,
        "type_fiat": "USD",
        "base_fiat": 9.37,
        "amount_duffs": 1068274854,
        "created_date": "2016-08-04T16:33:22.000Z",
        "description": "3 months",
        "payment_received_amount_duffs": 1068274854,
        "payment_date": "2016-08-04T16:34:47.421Z",
        "txlock": false
     }


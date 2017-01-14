**Endpoint:** `http://localhost:3001/dash-payment-processor/createReceiver`

**Method:** `POST`

### Body (Sample)

    {
        "currency": "USD",
        "amount": 100.07,
        "username": "user@example.com",
        "description": "3 Month Subscription",
        "callbackUrl": "http://localhost:3001/dash-payment-processor/cb"
    }

### Response - Success
    {
      "receiver_id": "1pESOVdm4vVZ2k9IDwV6ULhi9Ye5zdOF",
      "username": "user@example.com",
      "dash_payment_address": "yQEbCiYpAAszbU1FngfdAcyVA2GaLvYqMa",
      "amount_fiat": 100.07,
      "type_fiat": "USD",
      "base_fiat": 9.36743944,
      "amount_duffs": "1068274854",
      "description": "3 months"
    }

The `receiver_id` is used by the client to match a payments received to a payment request.

The `amount_duffs` value is the calculated duffs needed to satisfy payment. Multiple by 100000000 (1 followed by eight zeros) for the Dash equivalent.

The `base_fiat` value is the  value of 1 Dash in the supplied `type_fiat`. In the example above, 1 Dash was valued at USD 9.50 at the time of the request. 

## Test with cURL

Run the following command from a terminal to test this endpoint.

    curl -X POST -H "Content-Type: application/json" -H "Cache-Control: no-cache" -d '{
        "currency": "USD",
        "amount": 20.10,
        "username": "user@example.com",
        "description": "3 Month Subscription",
        "callbackUrl": "http://localhost:3001/dash-payment-processor/cb"
    }' "http://localhost:3001/dash-payment-processor/createReceiver"


## Test with Socket.io

Setting a callbackUrl of `http://localhost:3001/dash-payment-processor/cb` the payment processor will publish an event through socket.io when a callback is performed.

This approach is intended to facilitate testing and development, an example can be found [here](https://github.com/snogcel/dash-payment-processor/blob/master/resources/test.html).

    <html>
    <body>
      <script src="http://<insight-server>:<port>/socket.io/socket.io.js"></script>
      <script>
        eventToListenTo = 'callback'
        room = 'dps'
    
        var socket = io("http://<insight-server>:<port>/");
        socket.on('connect', function() {
          // Join the room.
          socket.emit('subscribe', room);
        })
        socket.on(eventToListenTo, function(data) {
          console.log(data);
        })
      </script>
    </body>
    </html>
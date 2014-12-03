Payment Signature
=================

Signatures are [HMAC-SHA1](http://en.wikipedia.org/wiki/Hash-based_message_authentication_code)s of payment data generated using your "merchant secret key" as cryptographic key. In the payment flow, there are 2 signatures: the one you generate and send to CitrusPay as part of the "make payment" request to start the payment flow, the one CitrusPay generates and send to you as part of the response to your "return URL" at the end of the payment flow.


# Request signature
```
merchantAccessKey=<your_access_key>&transactionId=<your_order_id>&amount=<your_order_amount>
```

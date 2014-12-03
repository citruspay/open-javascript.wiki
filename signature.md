Payment Signature
=================

Signatures are [HMAC-SHA1](http://en.wikipedia.org/wiki/Hash-based_message_authentication_code)s of payment data, generated using your "merchant secret key" as the cryptographic key. In the payment flow, there are 2 signatures: the one you generate and send to CitrusPay as part of the "make payment" request to start the payment flow (the _request signature_), the one CitrusPay generates and send to you as part of the response to your "return URL" at the end of the payment flow (the _response signature_).


# Request signature
```
merchantAccessKey=<access_key>&transactionId=<order_id>&amount=<order_amount>
```

# Response signature
```
<TxId><TxStatus><amount><pgTxnNo><issuerRefNo><authIdCode><firstName><lastName><pgRespCode><addressZip>
```
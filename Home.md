# Dirigera API

The Dirigera API lets your system exchange transport orders with **HNT – Dirigera**: send new orders, update them, attach files, and follow each order's status, including the vehicle cleaning journal.

This page shows where to find what. Start with **Before you start**, then use **I want to…** to go straight to the right page.

---

## Before you start

- **API key.** Every request needs an API key in the `X-API-KEY` header. You get the key from HNT – Dirigera. See [[JSON ‐ Authentication and Sessions]].
- **JSON in UTF-8.** Send messages as JSON with `Content-Type: application/json; charset=utf-8`. Swedish characters (å, ä, ö) work as they are.
- **Two order numbers.** Your own order reference is the `ORDERID` you send the order with. Dirigera's order number is `TRANSPORTERORDERID`. Most endpoints use your `ORDERID`; the status endpoint uses Dirigera's order number.

---

## Pages

| Page | Read it when you want to… |
|------|---------------------------|
| [[JSON ‐ Authentication and Sessions]] | Authenticate: with an API key, or by logging in with a user and getting a session token. |
| [[JSON ‐ Sending to Dirigera]] | Create or update orders, send files with an order or add them afterwards, and see the validation rules and complete example messages. |
| [[JSON ‐ Order Status]] | Get the status of an order in JSON: status, times, weights, goods, and the cleaning journal with the driver's signature. |
| [[XML ‐ Recieving status updates]] | Get the same status message in XML. |
| [[JSON ‐ Error Log API]] | Read entries from Dirigera's error log, for support and troubleshooting. |

---

## I want to…

| I want to… | Endpoint | Described in |
|------------|----------|--------------|
| Send a new order | `POST /Order` with `MessageType` `OrderCreation` | [[JSON ‐ Sending to Dirigera]], *Order Object* |
| Update an order | `POST /Order` again with the same `ORDERID` | [[JSON ‐ Sending to Dirigera]], *Updating an Order* |
| Send files with an order | `FILES` in the order in `POST /Order` | [[JSON ‐ Sending to Dirigera]], *Files Object* |
| Add files to an order that already exists | `POST /OrderFiles/{ORDERID}` | [[JSON ‐ Sending to Dirigera]], *Adding Files to an Existing Order* |
| Get the status of an order in JSON | `GET /OrderStatus/{TRANSPORTERORDERID}` | [[JSON ‐ Order Status]] |
| Get the status of an order in XML | `GET /OrderStatus/{TRANSPORTERORDERID}` with `Accept: application/xml` | [[XML ‐ Recieving status updates]] |
| Get an order's cleaning journal | `CleaningJournal` in the status, or `GET /RengoringsJournal/{ORDERID}` | [[JSON ‐ Order Status]], *CleaningJournal* |
| Log in and out with a user | `POST /Login/`, `POST /Logout/` | [[JSON ‐ Authentication and Sessions]] |
| Read the error log | `GET /ErrorLog/?from={date}&to={date}` | [[JSON ‐ Error Log API]] |

---

## A typical integration

1. **Send the order** with `POST /Order`. The response confirms your `ORDERID`.
2. **Send changes** by posting the order again with the same `ORDERID`. What can still be changed depends on how far the order has come in Dirigera.
3. **Send files** (waybills, photos, documents) with the order, or later with `POST /OrderFiles/{ORDERID}`.
4. **Follow the order** with `GET /OrderStatus/{TRANSPORTERORDERID}`. You find Dirigera's order number (`TRANSPORTERORDERID`) as described in [[JSON ‐ Order Status]].

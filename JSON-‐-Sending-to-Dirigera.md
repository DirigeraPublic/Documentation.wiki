# Dirigera Integration – Order API

This documentation describes the JSON message structure used to create and update transport orders sent to **HNT – Dirigera**.

---

## Table of Contents

- [Overview](#overview)
- [Authentication](#authentication)
- [Message Types](#message-types)
- [Message Header](#message-header)
- [Order Object](#order-object)
- [Additions Object](#additions-object)
- [Goods Object](#goods-object)
- [Validation & Business Rules](#validation--business-rules)
- [Example JSON Payload](#example-json-payload)

---

## Overview

The Dirigera integration is based on **JSON messages** exchanged between external systems and **HNT – Dirigera**.

Each message contains:
- A message header (envelope metadata)
- One or more order objects
- Optional additions and goods objects

All dates and times must follow **ISO 8601** formatting.

---

## Authentication

All requests to the **Dirigera Order API** must be authenticated using an **API key**.

Authentication is performed **per HTTP request** using a custom request header.  
Requests without valid authentication will be rejected before any business logic is executed.

---

### Authentication Method

| Property | Value |
|--------|-------|
| Type | API Key |
| Location | HTTP Header |
| Header Name | `X-API-KEY` |
| Transport Security | HTTPS (strongly recommended) |

---

### Required HTTP Header

Each request **must** include the following header:

| Header | Required | Description |
|------|----------|-------------|
| `X-API-KEY` | Yes | API key issued by HNT – Dirigera |

**Example**

```
X-API-KEY: xxx
```

---

### Authentication Flow

1. The API checks the `X-API-KEY` header on every request.
2. If the header is missing, the request is rejected.
3. If the header is present, the API key is validated.
4. On successful authentication, the request is processed.
5. On failure, the request is terminated immediately.

Authentication is enforced globally and applies to **all endpoints**.

---

### Authentication Errors

| HTTP Status | Meaning |
|------------|---------|
| `401 Unauthorized` | Missing or invalid API key |
| `500 Internal Server Error` | Unexpected authentication error |

Error responses are returned as **plain text**.

---

### Error Examples

**Missing API key**

```
HTTP/1.1 401 Unauthorized
Authentication failed: No api key found
```

**Invalid API key**

```
HTTP/1.1 401 Unauthorized
Authentication failed: Invalid API key
```
---

### Example Request (cURL)

```bash
curl -X POST https://api.example.com/ \
  -H "Content-Type: application/json" \
  -H "X-API-KEY: xxx" \
  -d @order.json
```


---

## Message Types

### Supported Message Types

| MessageType | Description |
|------------|------------|
| OrderCreation | Used to create a new order |
| OrderUpdate | Used to update an existing order |

Different message types may have different required fields.  
This documentation specifies the required fields for **OrderCreation**.

---

## Message Header

The message header contains metadata used for routing, validation, and processing.

| Field | Type | Required | Description | Example / Notes |
|------|------|----------|-------------|-----------------|
| MessageID | String (UUID) | Yes | Unique identifier for the message | uuid-1234-5678-9012 |
| MessageType | String | Yes | Type of business message | OrderCreation |
| SourceSystem | String | Yes | System sending the message | Your System |
| DestinationSystem | String | Yes | Target system receiving the message | HNT - Dirigera |
| Timestamp | DateTime (ISO 8601) | Yes | Time when message was created | 2025-10-06T11:06:22 |
| Version | String | Yes | Message schema version | 1.0 |
| Priority | String | No | Processing priority | Normal, High |
| RetryCount | Integer | No | Number of retry attempts | 0 |

---

## Order Object

The `ORDER` array contains one or more order objects.

| Field | Type | Required | Description | Example / Notes |
|------|------|----------|-------------|-----------------|
| ORDERID | String | Yes | Unique order identifier | Your order number, used for updates |
| LOADDATE | Date | Yes | Earliest loading date | 2026-01-23 |
| LOADDATETO | Date | No | Latest loading date | 2026-01-24 |
| LOADTIME | Time | No | Earliest loading time | 10:00 |
| LOADTIMETO | Time | No | Latest loading time | 12:00 |
| UNLOADDATE | Date | Yes | Earliest unloading date | 2026-01-23 |
| UNLOADDATETO | Date | No | Latest unloading date | 2026-01-30 |
| UNLOADTIME | Time | No | Earliest unloading time | 10:00 |
| UNLOADTIMETO | Time | No | Latest unloading time | 12:00 |
| AVAILABILITYDATE | Date | No | Date when goods are available | 2026-01-23 |
| CUSTOMERID | String | Yes | Customer identifier | 601050 |
| CUSTOMERNAME | String | No | Customer name | NAME |
| CUSTOMERPHONE | String | No | Customer phone number | +4678 89 89 89 |
| CUSTOMEREMAIL | String | No | Customer email address | email@email.com |
| CUSTOMERORDERID | String | No | Customer’s own order reference | 123456789 |
| CONTACT | String | No | Contact person name | Firstname Lastname |
| CONTACTEMAIL | String | No | Contact person email | first@lastname.com |
| CONTACTTELEFONNR | String | No | Contact person phone number | +5613 13 13 13 |
| SYSTTEMPARTNER | String | No | System or partner reference | Your system |
| SENDER | String | Yes | Sender name | Sender Name
| SENDERADRESS | String | Yes | Sender street address | Road 123
| SENDERCITY | String | Yes | Sender city | A City
| SENDERPOSTCODE | String | Yes | Sender postal code | 99999
| SENDERCOUNTRY | String | Yes | Sender country | Sverige
| SENDERZONE | String | No | Sender zone or area | Zone 1
| SENDERROADDESCRIPTION | String | No | Road or access description | Turn right at the lights
| SENDERREFERENCE | String | No | Sender reference | 3145 321
| SENDERCONTACT | String | No | Sender contact person | Maria
| SENDERPHONENO | String | No | Sender phone number | +46 78 34 34 34
| SENDERNOTIFICATIONMODE | String | No | If sender should be notified | "Phone", "Email"
| SENDERCUSTOMERID| String | No | Identification for senders customer | 54321
| RECEIVER | String | Yes | Receiver name | Receiver Name
| RECEIVERADRESS | String | Yes | Receiver street address | Road 321
| RECEIVERCITY | String | Yes | Receiver city | Another City
| RECEIVERPOSTCODE | String | Yes | Receiver postal code | 98323
| RECEIVERCOUNTRY | String | Yes | Receiver country | Danmark
| RECEIVERZONE | String | No | Receiver zone or area | Zone 3
| RECEIVERROADDESCRIPTION | String | No | Road or access description | Use the left entrance
| RECEIVERREFERENCE | String | No | Receiver reference | 31234123
| RECEIVERCONTACT | String | No | Receiver contact person | Erik
| RECEIVERPHONENO | String | No | Receiver phone number | +46 703 321 32
| RECEIVERNOTIFICATIONMODE | String | No | If receiver should be notified | "Phone", "Email"
| RECEIVERCUSTOMERID| String | No | Identification for receiver customer | 12345
| ORDERSTATUS | String | No | Order lifecycle status | Ny |
| ECONOMYSTATUS | String | No | Financial or invoicing status | Status of billing |
| LITTERA | String | No | Project or internal transport code | STEHER02 |
| WAYBILLNO | String | No | Waybill or transport document number | 123 456 789 1 |
| OPERATION | String | No | Type of transport operation | Jordbruk Tank |
| LINE | String | No | Transport line or route name | Red line |
| DELIVERYTYPE | String | Read only | Delivery category | Direct |
| DELIVERYCONDITIONS | String | No | Contract or delivery terms | 100054-100R |
| LOADINFO | String | No | Loading instructions | Road codes, access info |
| UNLOADINFO | String | No | Unloading instructions | Road codes, access info |
| TRANSPORTTYPE | String | No | Business transport category | Jordbruk |
| RESOURCETYPE | String | No | Required transport resource | Tankbil |
| VEHICLETYPE | String | No | Vehicle configuration | Bil+Släp or Bil |
| CURRENCY | String | No | Currency code | SEK, EUR, DKK (SEK default) |
| WEIGHT | Integer | No | Total weight of shipment (kg) | Calculated if not given |
| ADR | Boolean | No | Indicates dangerous goods | true / false |
| KM | Integer | No | Distance in kilometers | 446 |
| ORDEREDWEIGHT | Number | No | Ordered weight (kg) | 40000 |
| LOADEDWEIGHT | Number | No | Loaded weight (kg) | 39850 |
| DELIVEREDWEIGHT | Number | No | Unloaded/delivered weight (kg) | 39850 |
| RETURNWEIGHT | Number | No | Returned weight (kg) | 0 |
| LOADARRIVALDATE | Date | No | Date of arrival at loading | 2026-01-23 |
| LOADARRIVALTIME | Time | No | Time of arrival at loading | 07:45 |
| LOADDEPARTURETIME | Time | No | Time of departure from loading | 08:30 |
| LOADWAITTIME | Integer | No | Waiting time at loading (minutes) | 15 |
| UNLOADARRIVALDATE | Date | No | Date of arrival at unloading | 2026-01-23 |
| UNLOADARRIVALTIME | Time | No | Time of arrival at unloading | 13:10 |
| UNLOADDEPARTURETIME | Time | No | Time of departure from unloading | 13:40 |
| UNLOADWAITTIME | Integer | No | Waiting time at unloading (minutes) | 0 |

---

## Updating an Order

Send the order again with the same `ORDERID`. If an order with that `ORDERID` already exists in Dirigera, the message updates it instead of creating a new order.

What can be updated depends on the order's current status in Dirigera:

| Order status in Dirigera | What is updated |
|---|---|
| Ny, Läst, Ändr | All fields, including the goods rows. The order status is set to **Ändr**. |
| Plan, Acc, Sänt, Mott, Last, Lastar, Lossar, Loss | Only `ORDEREDWEIGHT`, `LOADEDWEIGHT`, `DELIVEREDWEIGHT`, `RETURNWEIGHT`, `LOADARRIVALDATE`, `LOADARRIVALTIME`, `LOADDEPARTURETIME`, `LOADWAITTIME`, `UNLOADARRIVALDATE`, `UNLOADARRIVALTIME`, `UNLOADDEPARTURETIME`, `UNLOADWAITTIME` |
| Any other status | Nothing |

- Fields that are empty, `0` or `false` in the message are treated as not sent and keep their current value in Dirigera. An update cannot clear a field.
- `ORDERSTATUS` in the message is ignored for updates.
- If `GOODS` is sent and differs from the order's goods rows, the goods rows are replaced (only when all fields may be updated).
- Every changed field is written to the order history with its old and new value. Changes that are not allowed are not saved, but are written to the order history so they can be followed up.
- The response is the same as for a new order, also when some or all changes were not allowed.

---

## Additions Object

The `Additions` array defines special delivery or transport requirements.

| Field | Type | Required | Description | Example |
|------|------|----------|-------------|---------|
| DELIVERYTODOOR | Boolean | No | Delivery directly to door | true |
| HOMEDELIVERY | Boolean | No | Home delivery required | true |
| REARLIFT | Boolean | No | Rear lift required | true |
| CRANEUNLOAD | Boolean | No | Crane required for unloading | true |
| TRUCKLOSSA | Boolean | No | Truck unloads itself | true |
| HEATED | Integer | No | Required minimum temperature (°C) | 10 |
| COLD | Integer | No | Required maximum cold temperature (°C) | -3 |

---

## Goods Object

The `GOODS` array describes the transported goods.

Though no specific field is required for at the creation. 
One or more of these fields needs to be filled: WEIGHT, AMOUNT and TYPE, KOLLI and KOLLITYPE

| Field | Type | Required | Description | Example / Notes |
|------|------|----------|-------------|-----------------|
| WEIGHT | Integer | No | Weight of goods item (kg) | 40000 |
| AMOUNT | Integer | No | Quantity of items | 0 |
| TYPE | String | No | Goods type | Pallet |
| LENGTH | Number | No | Length in meters | 1 |
| WIDTH | Number | No | Width in meters | 2.54 |
| HEIGHT | Number | No | Height in meters | 1 |
| KOLLI | Integer | No | Number of packages | 0 |
| KOLLITYPE | String | No | Package type | Pallet, bulk |
| MATERIAL | String | No | Material description | Type of material |
| MATERIALLOCATION | String | No | Material pickup location | Ängelholm |
| MARKING | String | No | Goods marking or label | Label |
| INFO | String | No | Additional goods info | Fragile |
| GODSID | String | No | Goods identifier | Barcode or ID |
| WEIGHSLIPNO | String | No | Weighing slip number | 123 456 |
| STACKABLE | Boolean | No | Goods can be stacked | false |
| FLM | Number | No | Loading meters | 13.3 |
| PPL | Integer | No | Pallet places | 8 |
| M3 | Number | No | Volume in cubic meters | 3 |
| ADR | Boolean | No | Dangerous goods indicator | false |
| EWC | String | No | European Waste Code | 01 01 01 |
| UN | String | No | UN number | UN 0004 |
| ADRClass | String | No | ADR hazard class | 1 |
| ADRWEIGHT | Integer | No | Weight of ADR goods (kg) | 14 |
| TYPEOFGOODS | String | No | Type of goods | Terrakomp Lutande |
| CONTAINERTYPE | String | No | Type of container| Silo or Skip, ect |
| TAGGID | String | No | ID for container | Currents containers ID tag |
| CONTAINERNBR | String | No | Name or number for container | Silo: 1 |

---

## Validation & Business Rules

- All required fields must be present
- Dates must be formatted as `YYYY-MM-DD`
- Time must be formatted as `HH:MM`
- Currency defaults to **SEK** if not provided
- Total `WEIGHT` is calculated from goods if omitted
- `DELIVERYTYPE` is read-only and controlled by Dirigera
- If `ADR = true`, ADR-related fields must be consistent

---

## Example JSON Payload

```json
{
  "MessageID": "9f4b6c8a-12d4-4e9a-9f21-7a6b9c123456",
  "MessageType": "OrderCreation",
  "SourceSystem": "CustomerERP",
  "DestinationSystem": "HNT - Dirigera",
  "Timestamp": "2025-10-06T11:06:22",
  "Version": "1.0",
  "Priority": "Normal",
  "RetryCount": 0,
  "ORDER": [
    {
      "ORDERID": "ORD-2026-000123",
      "LOADDATE": "2026-01-23",
      "LOADDATETO": "2026-01-24",
      "LOADTIME": "10:00",
      "LOADTIMETO": "12:00",
      "UNLOADDATE": "2026-01-23",
      "UNLOADDATETO": "2026-01-30",
      "UNLOADTIME": "10:00",
      "UNLOADTIMETO": "12:00",
      "AVAILABILITYDATE": "2026-01-23",
      "CUSTOMERID": "601050",
      "CUSTOMERNAME": "Example Customer AB",
      "CUSTOMERPHONE": "+4678898989",
      "CUSTOMEREMAIL": "order@examplecustomer.se",
      "CUSTOMERORDERID": "CUST-PO-987654",
      "CONTACT": "Anna Andersson",
      "CONTACTEMAIL": "anna.andersson@examplecustomer.se",
      "CONTACTTELEFONNR": "+4613131313",
      "SYSTTEMPARTNER": "CustomerERP",
      "SENDER": "Sender Name",
      "SENDERADRESS": "Road 123",
      "SENDERCITY":"A City",
      "SENDERPOSTCODE": "99999",
      "SENDERCOUNTRY": "Sverige",
      "SENDERZONE":"Zone 1",
      "SENDERROADDESCRIPTION": "Turn right at the lights",
      "SENDERREFERENCE": "3145 321",
      "SENDERCONTACT": "Maria",
      "SENDERPHONENO": "+46 78 34 34 34",
      "SENDERNOTIFICATIONMODE": "Phone",
      "RECEIVER": "Receiver Name",
      "RECEIVERADRESS": "Road 321",
      "RECEIVERCITY":"Another City",
      "RECEIVERPOSTCODE": "98323",
      "RECEIVERCOUNTRY": "Danmark",
      "RECEIVERZONE":"Zone 3",
      "RECEIVERROADDESCRIPTION": "Use the left entrance",
      "RECEIVERREFERENCE": "31234123",
      "RECEIVERCONTACT": "Erik",
      "RECEIVERHONENO": "+46703 321 32",
      "RECEIVERNOTIFICATIONMODE": "Phone",
      "ORDERSTATUS": "Ny",
      "ECONOMYSTATUS": "Ej fakturerad",
      "LITTERA": "STEHER02",
      "WAYBILLNO": "1234567891",
      "OPERATION": "Jordbruk Tank",
      "LINE": "Red line",
      "DELIVERYTYPE": "Direct",
      "DELIVERYCONDITIONS": "100054-100R",
      "LOADINFO": "Access via main gate. Call contact upon arrival.",
      "UNLOADINFO": "Vägkod Drank: 210006207. Stärk: 210006208.",
      "TRANSPORTTYPE": "Jordbruk",
      "RESOURCETYPE": "Tankbil",
      "VEHICLETYPE": "Bil+Släp",
      "CURRENCY": "SEK",
      "WEIGHT": 40000,
      "ADR": false,
      "ADDITIONS": [
        {
          "DELIVERYTODOOR": true
        },
        {
          "HOMEDELIVERY": true
        },
        {
          "REARLIFT": true
        },
        {
          "CRANEUNLOAD": false
        },
        {
          "TRUCKLOSSA": true
        },
        {
          "HEATED": 10
        },
        {
          "COLD": -3
        }
      ],
      "KM": 446,
      "GOODS": [
        {
          "WEIGHT": 40000,
          "AMOUNT": 1,
          "TYPE": "Bulk",
          "LENGTH": 1.0,
          "WIDTH": 2.54,
          "HEIGHT": 1.0,
          "KOLLI": 0,
          "KOLLITYPE": "Bulk",
          "MATERIAL": "Agricultural fertilizer",
          "MATERIALLOCATION": "Ängelholm",
          "MARKING": "Batch-2026-01",
          "INFO": "Handle with care. Keep dry.",
          "GODSID": "GDS-00004567",
          "WEIGHSLIPNO": "WS-123456",
          "STACKABLE": false,
          "FLM": 13.3,
          "PPL": 8,
          "M3": 3,
          "ADR": false,
          "EWC": "",
          "UN": "",
          "ADRClass": "",
          "ADRWEIGHT": 0,
          "TYPEOFGOODS": "Terrakomp Lutande"
        }
      ]
    }
  ]
}
```

## Minimum required JSON

```json
{
  "MessageID": "6e3b1b2a-9f24-4f4e-9c88-2c1c0e5f1234",
  "MessageType": "OrderCreation",
  "SourceSystem": "CustomerERP",
  "DestinationSystem": "HNT - Dirigera",
  "Timestamp": "2025-10-06T11:06:22",
  "Version": "1.0",
  "ORDER": [
    {
      "ORDERID": "ORD-2026-000001",
      "LOADDATE": "2026-01-23",
      "UNLOADDATE": "2026-01-23",
      "CUSTOMERID": "601050",
      "CUSTOMERNAME": "Example Customer AB",
      "SENDER": "Sender Name",
      "SENDERADRESS": "Road 123",
      "SENDERCITY": "A City",
      "SENDERPOSTCODE": "99999",
      "SENDERCOUNTRY": "Sverige",
      "RECEIVER": "Receiver Name",
      "RECEIVERADRESS": "Road 321",
      "RECEIVERCITY": "Another City",
      "RECEIVERPOSTCODE": "98323",
      "RECEIVERCOUNTRY": "Danmark",
      "GOODS": [
        {
          "WEIGHT": 40000
        }
      ]
    }
  ]
}



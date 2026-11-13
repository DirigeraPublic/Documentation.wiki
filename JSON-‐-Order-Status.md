# JSON - Order Status

This page describes how to get the status of an order from **HNT – Dirigera** through the API, in JSON.

The status contains the order's identification, status, sender and receiver, loading and unloading times, weights, goods rows and the vehicle cleaning journal. It is the same status message that Dirigera sends when it reports status to you. The XML version of the same message is described in **XML ‐ Recieving status updates**.

---

## Table of Contents

- [Request](#request)
- [Responses](#responses)
- [Message Structure](#message-structure)
- [Field Specifications](#field-specifications)
- [Example Response](#example-response)
- [Notes](#notes)

---

## Request

```
GET {base-url}/OrderStatus/{orderref}
```

For example `https://api.hnt.se/OrderStatus/86733`.

### `{orderref}` is Dirigera's order number

`{orderref}` is **Dirigera's order number** (`TRANSPORTERORDERID`), not the `ORDERID` you sent the order with. You can find it:

- as `TRANSPORTERORDERID` in `GET /OrderMessage/{ORDERID}`
- as `TRANSPORTERORDERID` in `GET /RengoringsJournal/{ORDERID}`
- as `TRANSPORTERORDERID` in an earlier status message

Sending your `ORDERID` here gives `400 Bad Request` (see [Responses](#responses)).

### Headers

| Header | Required | Value |
|--------|----------|-------|
| `X-API-KEY` | Yes | Your API key |
| `Accept` | No | `application/json` (default). `application/xml` gives the XML version instead. |

### Example (cURL)

```bash
curl -H "X-API-KEY: xxx" \
     -H "Accept: application/json" \
     https://api.hnt.se/OrderStatus/86733
```

---

## Responses

| HTTP Status | Meaning | Body |
|-------------|---------|------|
| `200 OK` | The order's status | JSON, see [Message Structure](#message-structure) |
| `400 Bad Request` | `{orderref}` is not a number, for example when an `ORDERID` is sent instead of Dirigera's order number | Plain text: `EDIORDERID is not a valid integer` |
| `401 Unauthorized` | Missing or invalid API key | Error text (a missing key gives a short HTML page) |
| `404 Not Found` | No order with that order number | Plain text: `Unable to find order` |
| `500 Internal Server Error` | Unexpected error | Plain text |

A successful response has `Content-Type: application/json; charset=utf-8`.

---

## Message Structure

```
{
  "Metadata": { …message envelope… },
  "Orders": [
    {
      …identification, status, delivery information…
      …loading, unloading, weights, documents…
      "Sender":   { …address block… },
      "Receiver": { …address block… },
      "Goods":    [ { …per goods row… } ],
      "CleaningJournal": [ { …per cleaning journal row… } ]
    }
  ]
}
```

- `Orders` contains one order: the one you asked for.
- **Every field is always present.** Empty text is `""`, numbers without a value are `0` and booleans are `false`. The only exception is a cleaning journal row without a signature, where `DRIVERSIGNATURE` is `null`. (The compact XML version leaves empty fields out.)
- `Goods` and `CleaningJournal` are arrays. They are `[]` when the order has no goods rows or no cleaning journal.

---

## Field Specifications

### Metadata

| Field | Type | Description |
|-------|------|-------------|
| `MessageId` | String | Unique id of the message: the order number and the time it was created, for example `88075-20261113143455795` |
| `MessageType` | String | Always `OrderStatus` |
| `SourceSystem` | String | Always `Dirigera` |
| `DestinationSystem` | String | Always `Client` |
| `Timestamp` | String | When the message was created, ISO 8601 with time zone, for example `2026-11-13T14:34:55.795+01:00` |
| `Version` | String | Message version, `1.0` |
| `Priority` | String | `Normal` |
| `RetryCount` | Integer | Normally `0` |

### Order Identification

| Field | Type | Source (`ORDERS`) | Description |
|-------|------|-------------------|-------------|
| `ORDERID` | String | `EDIORDERID` | The `ORDERID` the order was sent with |
| `TRANSPORTERORDERID` | String | `PK` | Dirigera's order number, the `{orderref}` of this request |
| `CUSTOMERREF` | String | `BESTALLARORDERNR` | The customer's own order number (`CUSTOMERORDERID` when the order was sent) |
| `TRIPID` | String | `SANDNINGS_NR` | External trip/journey reference |
| `LITTERA` | String | `LITTERA` | Project or internal transport code |
| `EXTRESANR` | String | `SANDNINGS_NR` | External trip/journey reference (same value as `TRIPID`) |
| `TRANSPORTERTRIPID` | String | `TRPT_RESENR` | Dirigera's trip number (from the order's first transport) |

### Status

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `ORDERSTATUS` | String | `ORDERSTATUS` | The order's status, for example `NY`, `ÄNDR`, `PLAN`, `LAST`, `LOSS` |
| `TRANSPORTSTATUS` | String | `TRANSPORTSTATUS` | The transport's status |
| `ECONOMYSTATUS` | String | `EKONOMISTATUS` | Billing/economy status |

### Delivery Information

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `DELIVERYCONDITIONS` | String | `LEVERANSVILLKOR` | Contract or delivery terms |
| `LOADINFO` | String | `LASTINFO` | Loading instructions |
| `UNLOADINFO` | String | `LOSSINFO` | Unloading instructions |
| `REGNO` | String | `TRPT_REGNR` | Vehicle registration number (from the order's first transport) |

### Loading

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `LOADDATE` | String | `LASTDAG` | Loading date (`YYYY-MM-DD`) |
| `LOADTERMINALTIME` | String | `TRPT_LAST_TID` | Loading time registered by the driver (from the order's first transport) |
| `LOADWAITTIME` | Number | `AVS_WAITTID` | Waiting time at loading, in **minutes**. When it is not registered, it is calculated from the arrival and departure times. |
| `LOADWAITINFO` | String | `AVS_WAITINFO` | Information about the waiting time at loading |
| `LOADSTARTED` | String | `AVS_ANKDAG` + `AVS_ANKTID` | When loading started (`YYYY-MM-DDTHH:MM`) |
| `LOADFINISHED` | String | `AVS_ANKDAG` + `AVS_AVGTID` | When loading finished (`YYYY-MM-DDTHH:MM`). If it finished after midnight, the date is the next day. |

### Unloading

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `UNLOADDATE` | String | `LOSSDAG` | Unloading date (`YYYY-MM-DD`) |
| `UNLOADTERMINALTIME` | String | `TRPT_UTF_TID` | Unloading time registered by the driver (from the order's first transport) |
| `UNLOADWAITTIME` | Number | `MOTT_WAITTID` | Waiting time at unloading, in **minutes**. When it is not registered, it is calculated from the arrival and departure times. |
| `UNLOADWAITINFO` | String | `MOTT_WAITINFO` | Information about the waiting time at unloading |
| `UNLOADSTARTED` | String | `MOTT_ANKDAG` + `MOTT_ANKTID` | When unloading started (`YYYY-MM-DDTHH:MM`) |
| `UNLOADFINISHED` | String | `MOTT_ANKDAG` + `MOTT_AVGTID` | When unloading finished (`YYYY-MM-DDTHH:MM`). If it finished after midnight, the date is the next day. |

### Weight and Volume

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `TOTALWEIGHT` | Number | `VIKT` | The order's total weight as registered (kg) |
| `ORDEREDWEIGHT` | Number | `BESTALLD_VIKT` | The booked (ordered) weight (kg). For orders sent through the API it is set when the order is created. |
| `LOADEDWEIGHT` | Number | `LASTAD_VIKT` | Weight at loading (kg) |
| `DELIVEREDWEIGHT` | Number | `LOSSAD_VIKT` | Weight at delivery (kg) |
| `RETURNWEIGHT` | Number | `RETUR_VIKT` | Returned weight, goods not delivered (kg) |
| `FLM` | Number | `FLM` | Loading meters |
| `PPL` | Integer | `PPL` | Pallet places |
| `M3` | Number | `M3` | Volume (m³) |
| `KM` | Number | `KM` | Distance (km) |

### Documents

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `WEIGHTBILLNO` | String | `FRAKTSEDELNR` | Waybill number |
| `INVOICENUMBER` | String | `FAKTURANUMMER` | Invoice number, when the order has been invoiced |

### Sender and Receiver

`Sender` is filled from the order's sender (`AVS…` columns), `Receiver` from the receiver (`MOTT…` columns). Both have the same fields.

| Field | Sender source | Receiver source | Description |
|-------|---------------|-----------------|-------------|
| `NAMN` | `AVS` | `MOTT` | Name |
| `ADDRESS` | `AVSADRESS` | `MOTTADRESS` | Street address |
| `CITY` | `AVSORT` | `MOTTORT` | City |
| `POSTCODE` | `AVSPOSTNR` | `MOTTPOSTNR` | Postal code |
| `ZONE` | `AVSZON` | `MOTTZON` | Zone |
| `COUNTRY` | `AVSLAND` | `MOTTLAND` | Country |
| `ROADDESC` | `AVSVAGBESKRIVNING` | `MOTTVAGBESKRIVNING` | Road or access description |
| `REFERENCE` | `AVSREFERENS` | `MOTTREFERENS` | Reference |
| `CONTACT` | `AVSKONTAKT` | `MOTTKONTAKT` | Contact person |
| `PHONE` | `AVSTELEFON` | `MOTTELEFON` | Phone number |
| `CUSTOMERID` | `AVS_KUNDNR` | `MOTT_KUNDNR` | Customer number |

### Goods (array)

One object per goods row on the order.

| Field | Type | Description |
|-------|------|-------------|
| `VIKT` | Number | Weight (kg) |
| `ANTAL` | Number | Quantity |
| `SORT` | String | Goods type (`TYPE` when the order was sent) |
| `ANTAL2` | Number | Secondary quantity |
| `SORT2` | String | Secondary goods type |
| `L` | Number | Length (m) |
| `B` | Number | Width (m) |
| `H` | Number | Height (m) |
| `KOLLI` | Integer | Number of packages |
| `KOLLISLAG` | String | Package type |
| `MTRL` | String | Material |
| `MTRLPLATS` | String | Material location |
| `MARKNING` | String | Marking / label |
| `INFO` | String | Additional goods information |
| `GODSID` | String | Goods identifier |
| `VAGSEDEL` | String | Weighing slip number |
| `VARUSLAG` | String | Type of goods / article |
| `STAPELBAR` | Boolean | Goods can be stacked |
| `FLM` | Number | Loading meters |
| `PPL` | Number | Pallet places |
| `M3` | Number | Volume (m³) |
| `TEMP_FROM` | Integer | Minimum temperature (°C) |
| `TEMP_TO` | Integer | Maximum temperature (°C) |
| `BOKAD_VIKT` | Number | Booked weight (kg) |
| `LASTAD_VIKT` | Number | Loaded weight (kg) |
| `LOSSAD_VIKT` | Number | Delivered weight (kg) |
| `RETUR_VIKT` | Number | Returned weight (kg) |
| `ADR` | Boolean | Dangerous goods |
| `ADRKlass` | String | ADR hazard class |
| `UN` | String | UN number |
| `EWC` | String | European Waste Code |
| `ADRVIKT` | Number | Weight of ADR goods (kg) |
| `TAGGID` | String | Container tag id |
| `BEHNR` | String | Container number |
| `UPPDRAGSTYP` | String | Assignment type |

### CleaningJournal (array)

The vehicle cleaning journal (rengöringsjournal) for the order: one object per journal row, oldest transport first. `[]` when the order has no cleaning journal. The same rows can be fetched on their own with `GET /RengoringsJournal/{ORDERID}`.

| Field | Type | Description |
|-------|------|-------------|
| `ID` | Integer | Id of the journal row |
| `REGNO` | String | The vehicle's registration number |
| `TRANSPORTDATE` | String | Date of the transport (`YYYY-MM-DD`) |
| `INSPECTION` | Boolean | The vehicle was inspected |
| `TRIPNO` | String | Trip number |
| `TRANSPORTERORDERID` | String | Dirigera's order number (same as the order's `TRANSPORTERORDERID`) |
| `LOADLOCATION` | String | Loading place |
| `LOADEDGOODS` | String | Goods loaded on this transport |
| `PREVIOUSLOADEDGOODS` | String | Goods loaded on the previous transport |
| `CLEANINGTYPE` | String | Type of cleaning done before loading |
| `CLEANINGBALL` | String | Cleaning with a cleaning ball (kula) |
| `UNLOADLOCATION` | String | Unloading place |
| `DRIVERSIGNATURE` | Object or `null` | The driver's signature as an image, see below. `null` when the row has no signature. |
| `DEVIATIONREPORTED` | Boolean | A deviation was reported |
| `DEVIATIONINFO` | String | Description of the deviation |

#### DRIVERSIGNATURE

The signature is an image file (normally PNG), delivered the same way files are sent to Dirigera:

| Field | Type | Description |
|-------|------|-------------|
| `FILENAME` | String | The image's file name, for example `SIGN_8_20261111-163137.png` |
| `CONTENT` | String | The image file encoded as standard base64 (no line breaks). Decode it to get the file. |

---

## Example Response

`GET /OrderStatus/88075` for a test order that has been created but not yet planned (status `NY`), with one goods row and one cleaning journal row.

```json
{
  "Metadata": {
    "MessageId": "88075-20261113143455795",
    "MessageType": "OrderStatus",
    "SourceSystem": "Dirigera",
    "DestinationSystem": "Client",
    "Timestamp": "2026-11-13T14:34:55.795+01:00",
    "Version": "1.0",
    "Priority": "Normal",
    "RetryCount": 0
  },
  "Orders": [
    {
      "ORDERID": "FILTEST2-150656-P01",
      "TRANSPORTERORDERID": "88075",
      "CUSTOMERREF": "",
      "TRIPID": "",
      "ORDERSTATUS": "NY",
      "TRANSPORTSTATUS": "NY",
      "ECONOMYSTATUS": "",
      "DELIVERYCONDITIONS": "",
      "LOADINFO": "",
      "UNLOADINFO": "",
      "REGNO": "",
      "LOADDATE": "2026-12-01",
      "LOADTERMINALTIME": "",
      "LOADWAITTIME": 0,
      "LOADWAITINFO": "",
      "LOADSTARTED": "",
      "LOADFINISHED": "",
      "UNLOADDATE": "2026-12-01",
      "UNLOADTERMINALTIME": "",
      "UNLOADWAITTIME": 0,
      "UNLOADWAITINFO": "",
      "UNLOADSTARTED": "",
      "UNLOADFINISHED": "",
      "LOADEDWEIGHT": 0,
      "DELIVEREDWEIGHT": 0,
      "RETURNWEIGHT": 0,
      "ORDEREDWEIGHT": 500,
      "FLM": 0,
      "PPL": 0,
      "M3": 0,
      "KM": 68,
      "WEIGHTBILLNO": "",
      "LITTERA": "",
      "TOTALWEIGHT": 500,
      "EXTRESANR": "",
      "TRANSPORTERTRIPID": "",
      "INVOICENUMBER": "",
      "Sender": {
        "NAMN": "Filtest Två AB",
        "ADDRESS": "Lagervägen 1",
        "CITY": "Göteborg",
        "POSTCODE": "41705",
        "ZONE": "",
        "COUNTRY": "Sverige",
        "ROADDESC": "",
        "REFERENCE": "",
        "CONTACT": "",
        "PHONE": "",
        "CUSTOMERID": ""
      },
      "Receiver": {
        "NAMN": "Mottagare Test",
        "ADDRESS": "Mottvägen 2",
        "CITY": "Borås",
        "POSTCODE": "50330",
        "ZONE": "",
        "COUNTRY": "Sverige",
        "ROADDESC": "",
        "REFERENCE": "",
        "CONTACT": "",
        "PHONE": "",
        "CUSTOMERID": ""
      },
      "Goods": [
        {
          "VIKT": 500,
          "ANTAL": 2,
          "SORT": "Pall",
          "ANTAL2": 0,
          "SORT2": "",
          "L": 0,
          "B": 0,
          "H": 0,
          "KOLLI": 0,
          "KOLLISLAG": "",
          "MTRL": "",
          "MTRLPLATS": "",
          "MARKNING": "",
          "INFO": "",
          "GODSID": "",
          "VAGSEDEL": "",
          "VARUSLAG": "",
          "STAPELBAR": false,
          "FLM": 0,
          "PPL": 0,
          "M3": 0,
          "TEMP_FROM": 0,
          "TEMP_TO": 0,
          "BOKAD_VIKT": 0,
          "LASTAD_VIKT": 0,
          "LOSSAD_VIKT": 0,
          "RETUR_VIKT": 0,
          "ADR": false,
          "ADRKlass": "",
          "UN": "",
          "EWC": "",
          "ADRVIKT": 0,
          "TAGGID": "",
          "BEHNR": "",
          "UPPDRAGSTYP": ""
        }
      ],
      "CleaningJournal": [
        {
          "ID": 1,
          "REGNO": "YGY932",
          "TRANSPORTDATE": "2026-12-01",
          "INSPECTION": true,
          "TRIPNO": "R-1001",
          "TRANSPORTERORDERID": "88075",
          "LOADLOCATION": "Slöinge",
          "LOADEDGOODS": "Havrekärna",
          "PREVIOUSLOADEDGOODS": "Vete",
          "CLEANINGTYPE": "Vattentvätt",
          "CLEANINGBALL": "Ja",
          "UNLOADLOCATION": "Landskrona",
          "DRIVERSIGNATURE": {
            "FILENAME": "SIGN_1_20261201-071530.png",
            "CONTENT": "iVBORw0KGgoAAAANSUhEUgAA..."
          },
          "DEVIATIONREPORTED": false,
          "DEVIATIONINFO": ""
        }
      ]
    }
  ]
}
```

---

## Notes

- `TRANSPORTERORDERID` is Dirigera's order number, both on the order and in the cleaning journal. It is a **string** (`"88075"`).
- The cleaning journal's `DRIVERSIGNATURE.CONTENT` is shortened in the example above; the real value is the whole image as base64.
- Dates are `YYYY-MM-DD`, combined date and time `YYYY-MM-DDTHH:MM`. `Timestamp` in `Metadata` is ISO 8601 with milliseconds and time zone.
- Weights are in kilograms, distance in kilometers, volume in cubic meters, waiting times in minutes. Numbers use a decimal point.
- `REGNO`, `TRANSPORTERTRIPID`, `LOADTERMINALTIME` and `UNLOADTERMINALTIME` come from the order's first transport, so they are empty until that transport has a vehicle, trip and times registered.
- Text can contain line breaks; they are written as `\r\n`.
- The response is UTF-8, so Swedish characters (å, ä, ö) come through as they are.

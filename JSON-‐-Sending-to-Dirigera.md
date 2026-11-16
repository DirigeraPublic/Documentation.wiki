# XML - Sending Order Status to Dirigera

This documentation describes the XML format for receiving order status updates from the Dirigera API. For the same status in JSON, see **JSON ‐ Order Status**.

## Overview

The OrderStatus XML message returns transport order information including sender/receiver details, loading/unloading timestamps, weights, volumes, and status. By default, empty and zero-value fields are omitted. 

## Requesting status for orders

### Endpoint

```
GET https://api.dirigera.se/v1/orderstatus/{orderId}
```

### Authentication

```
Authorization: Bearer YOUR_API_KEY
Content-Type: application/xml
```

### Full-structure mode (all fields)

To receive every field including empty ones:

```delphi
var xmlStr := dirigeraApi.SerializeOrderStatus(statusResponse, sfXML, True);
```

Without the third argument (or `False`) only fields with values are included.

---

## XML Structure

```
<OrderStatus>
  <Metadata>   …message envelope…  </Metadata>
  <Orders>
    <Order>
      …identification…
      <Sender>  …address block…  </Sender>
      <Receiver>  …address block…  </Receiver>
      …loading dates/times…
      …unloading dates/times…
      …weights and volumes…
      …documents…
      <Goods>
        <GodsRow>  …per goods row…  </GodsRow>
      </Goods>
      <CleaningJournal>
        <JournalRow>  …per cleaning journal row (only when the order has a journal)…  </JournalRow>
      </CleaningJournal>
    </Order>
  </Orders>
</OrderStatus>
```

---

## Field Specifications

### Metadata Fields

| Field | Type | Description |
|-------|------|-------------|
| `MessageId` | String | Unique message identifier |
| `MessageType` | String | Always `OrderStatus` |
| `SourceSystem` | String | Always `Dirigera` |
| `DestinationSystem` | String | Always `Client` |
| `Timestamp` | DateTime | ISO 8601 message creation time |
| `Version` | String | API version (`1.0`) |
| `Priority` | String | `Normal`, `High`, or `Low` |
| `RetryCount` | Integer | Retry counter, normally `0` |

### Order Identification Fields

| Field | Type | Source (`ORDERS` column) | Description |
|-------|------|--------------------------|-------------|
| `ORDERID` | String | `EDIORDERID` | External/EDI order identifier |
| `TRANSPORTERORDERID` | String | `PK` | Dirigera's internal order number — use as support reference |
| `CUSTOMERREF` | String | `BESTALLARORDERNR` | Customer's own order number |
| `TRIPID` | String | `TRPT_RESENR` | HNT trip/journey number |
| `LITTERA` | String | `LITTERA` | Internal cost code / order category |
| `EXTRESANR` | String | `SANDNINGS_NR` | External journey reference number |

### Status Fields

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `ORDERSTATUS` | String | `ORDERSTATUS` | Current order status (e.g., `PLAN`, `UTF`) |
| `ECONOMYSTATUS` | String | `EKONOMISTATUS` | Billing/economy status |

### Delivery Information Fields

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `DELIVERYCONDITIONS` | String | `LEVERANSVILLKOR` | Contract or delivery terms |
| `LOADINFO` | String | `LASTINFO` | Loading instructions |
| `UNLOADINFO` | String | `LOSSINFO` | Unloading instructions |
| `REGNO` | String | `TRPT_REGNR` | Vehicle registration number |

### Sender Block (`<Sender>`)

Populated from the `Avsändare` section of the order (`AVS*` columns).

| Field | Source | Description |
|-------|--------|-------------|
| `NAMN` | `AVS` | Sender name |
| `ADDRESS` | `AVSADRESS` | Street address |
| `CITY` | `AVSORT` | City |
| `POSTCODE` | `AVSPOSTNR` | Postal code |
| `ZONE` | `AVSZON` | Transport zone |
| `COUNTRY` | `AVSLAND` | Country |
| `ROADDESC` | `AVSVAGBESKRIVNING` | Road/directions description |
| `REFERENCE` | `AVSREFERENS` | Sender reference |
| `CONTACT` | `AVSKONTAKT` | Contact person |
| `PHONE` | `AVSTELEFON` | Phone number |
| `CUSTOMERID` | `AVS_KUNDNR` | Sender customer ID |

The `<Sender>` block is omitted when `NAMN` is empty (compact mode). In full-structure mode it always appears.

### Receiver Block (`<Receiver>`)

Populated from the `Mottagare` section of the order (`MOTT*` columns). Same field names as `<Sender>`, sourced from the corresponding `MOTT*` columns.

| Field | Source |
|-------|--------|
| `NAMN` | `MOTT` |
| `ADDRESS` | `MOTTADRESS` |
| `CITY` | `MOTTORT` |
| `POSTCODE` | `MOTTPOSTNR` |
| `ZONE` | `MOTTZON` |
| `COUNTRY` | `MOTTLAND` |
| `ROADDESC` | `MOTTVAGBESKRIVNING` |
| `REFERENCE` | `MOTTREFERENS` |
| `CONTACT` | `MOTTKONTAKT` |
| `PHONE` | `MOTTELEFON` |
| `CUSTOMERID` | `MOTT_KUNDNR` |

### Loading Fields

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `LOADDATE` | Date | `LASTDAG` | Planned/booked loading date (`YYYY-MM-DD`) |
| `LOADTERMINALTIME` | DateTime | `TRPT_LAST_TID` | Actual terminal loading timestamp (from driver) |
| `LOADWAITTIME` | Float | `AVS_WAITTID` | Wait time at loading location (minutes) |
| `LOADWAITINFO` | String | `LASTINFO` | Loading instructions |
| `LOADSTARTED` | DateTime | `AVS_ANKDAG` + `AVS_ANKTID` | Actual datetime when loading started (`YYYY-MM-DDTHH:MM`) |
| `LOADFINISHED` | DateTime | `AVS_ANKDAG` + `AVS_AVGTID` | Actual datetime when loading finished (`YYYY-MM-DDTHH:MM`) |

### Unloading Fields

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `UNLOADDATE` | Date | `LOSSDAG` | Planned/booked unloading date (`YYYY-MM-DD`) |
| `UNLOADTERMINALTIME` | DateTime | `TRPT_UTF_TID` | Actual terminal unloading timestamp (from driver) |
| `UNLOADWAITTIME` | Float | `MOTT_WAITTID` | Wait time at unloading location (minutes) |
| `UNLOADWAITINFO` | String | `LOSSINFO` | Unloading instructions |
| `UNLOADSTARTED` | DateTime | `MOTT_ANKDAG` + `MOTT_ANKTID` | Actual datetime when unloading started (`YYYY-MM-DDTHH:MM`) |
| `UNLOADFINISHED` | DateTime | `MOTT_ANKDAG` + `MOTT_AVGTID` | Actual datetime when unloading finished (`YYYY-MM-DDTHH:MM`) |

### Weight and Volume Fields

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `TOTALWEIGHT` | Float | `VIKT` | Total order weight as registered (kg) |
| `LOADEDWEIGHT` | Float | `LASTAD_VIKT` | Weight at point of loading (kg) |
| `DELIVEREDWEIGHT` | Float | `LOSSAD_VIKT` | Weight at point of delivery (kg) |
| `RETURNWEIGHT` | Float | `RETUR_VIKT` | Return weight — goods not delivered (kg) |
| `ORDEREDWEIGHT` | Float | `BESTALLD_VIKT` | Originally booked/ordered weight (kg) |
| `FLM` | Float | `FLM` | Loading meters (flakmeter) |
| `PPL` | Integer | `PPL` | Pallet places |
| `M3` | Float | `M3` | Volume in cubic meters |
| `KM` | Float | `KM` | Distance in kilometers |

### Document Fields

| Field | Type | Source | Description |
|-------|------|--------|-------------|
| `WEIGHTBILLNO` | String | `FRAKTSEDELNR` | Freight document number (Fraktsedelnr) |

### Goods Fields (`<Goods>` array)

One `<GodsRow>` per goods row linked to the order (`GODS.FK_ORDERNR`).

| Field | Type | Description |
|-------|------|-------------|
| `VIKT` | Float | Weight (kg) |
| `ANTAL` | Float | Quantity |
| `SORT` | String | Goods type |
| `ANTAL2` | Float | Secondary quantity |
| `SORT2` | String | Secondary goods type |
| `L` | Float | Length (m) |
| `B` | Float | Width (m) |
| `H` | Float | Height (m) |
| `KOLLI` | Integer | Number of packages |
| `KOLLISLAG` | String | Package type |
| `MTRL` | String | Material description |
| `MTRLPLATS` | String | Material pickup location |
| `MARKNING` | String | Goods marking / label |
| `INFO` | String | Additional goods information |
| `GODSID` | String | Goods identifier |
| `VAGSEDEL` | String | Waybill number (Vågsedelsnummer) |
| `VARUSLAG` | String | Goods category |
| `STAPELBAR` | Boolean | Goods can be stacked |
| `FLM` | Float | Loading meters |
| `PPL` | Float | Pallet places |
| `M3` | Float | Volume (m³) |
| `TEMP_FROM` | Integer | Minimum temperature requirement (°C) |
| `TEMP_TO` | Integer | Maximum temperature requirement (°C) |
| `BOKAD_VIKT` | Float | Booked weight (kg) |
| `LASTAD_VIKT` | Float | Actual loaded weight (kg) |
| `LOSSAD_VIKT` | Float | Actual delivered weight (kg) |
| `RETUR_VIKT` | Float | Return weight (kg) |
| `ADR` | Boolean | Dangerous goods indicator |
| `ADRKlass` | String | ADR hazard class (only when `ADR = true`) |
| `UN` | String | UN number (only when `ADR = true`) |
| `EWC` | String | European Waste Code (only when `ADR = true`) |
| `ADRVIKT` | Float | ADR goods weight (only when `ADR = true`) |
| `TAGGID` | String | Container tag ID |
| `BEHNR` | String | Container number |
| `UPPDRAGSTYP` | String | Assignment type |

### Cleaning Journal Fields (`<CleaningJournal>` array)

The vehicle cleaning journal (rengöringsjournal) for the order: one `<JournalRow>` per row in `FORDON_RENGORINGSJOURNAL` linked to the order, oldest transport first. It is part of the same status message whether you request the status (`GET /OrderStatus/{orderref}`) or Dirigera sends it to you.

The block is only present when the order has a cleaning journal. In XML the whole `<CleaningJournal>` element is left out when there is none; in JSON the order has `"CleaningJournal": []`.

| Field | Type | Description |
|-------|------|-------------|
| `ID` | Integer | Id of the journal row |
| `REGNO` | String | The vehicle's registration number |
| `TRANSPORTDATE` | Date | Date of the transport (`YYYY-MM-DD`) |
| `INSPECTION` | Boolean | The vehicle was inspected |
| `TRIPNO` | String | Trip number |
| `TRANSPORTERORDERID` | String | Dirigera's order number (same as the order's `TRANSPORTERORDERID`) |
| `LOADLOCATION` | String | Loading place |
| `LOADEDGOODS` | String | Goods loaded on this transport |
| `PREVIOUSLOADEDGOODS` | String | Goods loaded on the previous transport |
| `CLEANINGTYPE` | String | Type of cleaning done before loading |
| `CLEANINGBALL` | String | Cleaning with a cleaning ball (kula) |
| `UNLOADLOCATION` | String | Unloading place |
| `DRIVERSIGNATURE` | Block | The driver's signature as an image: `<FILENAME>` and `<CONTENT>` (the image file as standard base64). Left out when the row has no signature. |
| `DEVIATIONREPORTED` | Boolean | A deviation was reported |
| `DEVIATIONINFO` | String | Description of the deviation |

As everywhere in the message, compact mode leaves out empty strings, zeros and `false` (for example `DEVIATIONREPORTED` when no deviation was reported). Full-structure mode includes every field; a row without a signature then has `<DRIVERSIGNATURE/>`.

**What it looks like in XML** (compact; the first row has no deviation, the second one has; the base64 is shortened here):

```xml
      <CleaningJournal>
        <JournalRow>
          <ID>1</ID>
          <REGNO>ABC123</REGNO>
          <TRANSPORTDATE>2026-12-01</TRANSPORTDATE>
          <INSPECTION>true</INSPECTION>
          <TRIPNO>R-1001</TRIPNO>
          <TRANSPORTERORDERID>86733</TRANSPORTERORDERID>
          <LOADLOCATION>Slöinge</LOADLOCATION>
          <LOADEDGOODS>Havrekärna</LOADEDGOODS>
          <PREVIOUSLOADEDGOODS>Vete</PREVIOUSLOADEDGOODS>
          <CLEANINGTYPE>Vattentvätt</CLEANINGTYPE>
          <CLEANINGBALL>Ja</CLEANINGBALL>
          <UNLOADLOCATION>Landskrona</UNLOADLOCATION>
          <DRIVERSIGNATURE>
            <FILENAME>SIGN_1_20261201-071530.png</FILENAME>
            <CONTENT>iVBORw0KGgoAAAANSUhEUgAA...</CONTENT>
          </DRIVERSIGNATURE>
        </JournalRow>
        <JournalRow>
          <ID>2</ID>
          <REGNO>DEF456</REGNO>
          <TRANSPORTDATE>2026-12-02</TRANSPORTDATE>
          <TRIPNO>R-1002</TRIPNO>
          <TRANSPORTERORDERID>86733</TRANSPORTERORDERID>
          <LOADLOCATION>Göteborg</LOADLOCATION>
          <LOADEDGOODS>Havrekärna</LOADEDGOODS>
          <PREVIOUSLOADEDGOODS>Råg</PREVIOUSLOADEDGOODS>
          <CLEANINGTYPE>Sopning</CLEANINGTYPE>
          <CLEANINGBALL>Nej</CLEANINGBALL>
          <UNLOADLOCATION>Borås</UNLOADLOCATION>
          <DRIVERSIGNATURE>
            <FILENAME>SIGN_2_20261202-064512.png</FILENAME>
            <CONTENT>iVBORw0KGgoAAAANSUhEUgAA...</CONTENT>
          </DRIVERSIGNATURE>
          <DEVIATIONREPORTED>true</DEVIATIONREPORTED>
          <DEVIATIONINFO>Rester av tidigare last, omtvätt utförd</DEVIATIONINFO>
        </JournalRow>
      </CleaningJournal>
```

**What it looks like in JSON** (every field is always present; `DRIVERSIGNATURE` is `null` when the row has no signature):

```json
"CleaningJournal": [
  {
    "ID": 1,
    "REGNO": "ABC123",
    "TRANSPORTDATE": "2026-12-01",
    "INSPECTION": true,
    "TRIPNO": "R-1001",
    "TRANSPORTERORDERID": "86733",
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
```

---

## Response Examples

Bulk goods transport from Vallberga to Tomelilla, completed and invoiced.

### XML Response (compact — empty fields omitted)

```
GET /OrderStatus/422808696063
Accept: application/xml
X-API-KEY: <token>
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OrderStatus xmlns="http://schemas.dirigera.se/order/v1">

  <Metadata>
    <MessageId>422808696063-20260421114004</MessageId>
    <MessageType>OrderStatus</MessageType>
    <SourceSystem>Dirigera</SourceSystem>
    <DestinationSystem>Client</DestinationSystem>
    <Timestamp>2026-04-21T11:40:04</Timestamp>
    <Version>1.0</Version>
    <Priority>Normal</Priority>
    <RetryCount>0</RetryCount>
  </Metadata>

  <Orders>
    <Order>

      <!-- Identification -->
      <ORDERID>422808696063</ORDERID>
      <TRANSPORTERORDERID>51026</TRANSPORTERORDERID>
      <CUSTOMERREF>8696063</CUSTOMERREF>
      <TRIPID>42280</TRIPID>
      <LITTERA>Utleverans - KO Bulk</LITTERA>
      <EXTRESANR>42280</EXTRESANR>

      <!-- Status -->
      <ORDERSTATUS>PLAN</ORDERSTATUS>
      <ECONOMYSTATUS>UTF</ECONOMYSTATUS>

      <!-- Delivery information -->
      <REGNO>MDB01E</REGNO>

      <!-- Sender (Avsändare) -->
      <Sender>
        <NAMN>Vallberga Lantmän</NAMN>
        <ADDRESS>Lantmannaplan 5</ADDRESS>
        <CITY>Vallberga</CITY>
        <POSTCODE>312 50</POSTCODE>
      </Sender>

      <!-- Receiver (Mottagare) -->
      <Receiver>
        <NAMN>AM SVINPRODUKTION AB</NAMN>
        <ADDRESS>EVERÖD 8</ADDRESS>
        <CITY>TOMELILLA</CITY>
        <POSTCODE>27393</POSTCODE>
        <PHONE>070 3231161, 070 3231161</PHONE>
      </Receiver>

      <!-- Loading -->
      <LOADDATE>2026-04-20</LOADDATE>
      <LOADTERMINALTIME>2026-04-20T07:15</LOADTERMINALTIME>
      <LOADSTARTED>2026-04-20T07:15</LOADSTARTED>
      <LOADFINISHED>2026-04-20T08:30</LOADFINISHED>

      <!-- Unloading -->
      <UNLOADDATE>2026-04-20</UNLOADDATE>
      <UNLOADTERMINALTIME>2026-04-20T11:55</UNLOADTERMINALTIME>
      <UNLOADSTARTED>2026-04-20T11:55</UNLOADSTARTED>
      <UNLOADFINISHED>2026-04-20T12:40</UNLOADFINISHED>

      <!-- Weight -->
      <TOTALWEIGHT>40030</TOTALWEIGHT>
      <LOADEDWEIGHT>40030</LOADEDWEIGHT>
      <DELIVEREDWEIGHT>40030</DELIVEREDWEIGHT>
      <ORDEREDWEIGHT>40000</ORDEREDWEIGHT>
      <KM>169</KM>

      <!-- Goods rows -->
      <Goods>
        <GodsRow>
          <VIKT>40030</VIKT>
          <MTRL>SLAKTFOR AM FAS 2 MJÖL BK</MTRL>
          <MARKNING>286671</MARKNING>
          <VARUSLAG>SLAKTFOR AM FAS 2 MJÖL BK</VARUSLAG>
          <BOKAD_VIKT>40000</BOKAD_VIKT>
          <LASTAD_VIKT>40030</LASTAD_VIKT>
          <LOSSAD_VIKT>40030</LOSSAD_VIKT>
        </GodsRow>
      </Goods>

    </Order>
  </Orders>

</OrderStatus>
```

### XML Response (full-structure — all fields present)

Call with `SerializeOrderStatus(statusResponse, sfXML, True)`. Every field appears even if empty or zero, using self-closing tags for empty strings and `0` for numeric fields.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OrderStatus xmlns="http://schemas.dirigera.se/order/v1">

  <Metadata>
    <MessageId>422808696063-20260421114004</MessageId>
    <MessageType>OrderStatus</MessageType>
    <SourceSystem>Dirigera</SourceSystem>
    <DestinationSystem>Client</DestinationSystem>
    <Timestamp>2026-04-21T11:40:04</Timestamp>
    <Version>1.0</Version>
    <Priority>Normal</Priority>
    <RetryCount>0</RetryCount>
  </Metadata>

  <Orders>
    <Order>

      <ORDERID>422808696063</ORDERID>
      <TRANSPORTERORDERID>51026</TRANSPORTERORDERID>
      <CUSTOMERREF>8696063</CUSTOMERREF>
      <TRIPID>42280</TRIPID>
      <LITTERA>Utleverans - KO Bulk</LITTERA>
      <EXTRESANR>42280</EXTRESANR>

      <ORDERSTATUS>PLAN</ORDERSTATUS>
      <ECONOMYSTATUS>UTF</ECONOMYSTATUS>

      <DELIVERYCONDITIONS/>
      <LOADINFO/>
      <UNLOADINFO/>
      <REGNO>MDB01E</REGNO>

      <Sender>
        <NAMN>Vallberga Lantmän</NAMN>
        <ADDRESS>Lantmannaplan 5</ADDRESS>
        <CITY>Vallberga</CITY>
        <POSTCODE>312 50</POSTCODE>
        <ZONE/>
        <COUNTRY/>
        <ROADDESC/>
        <REFERENCE/>
        <CONTACT/>
        <PHONE/>
        <CUSTOMERID/>
      </Sender>

      <Receiver>
        <NAMN>AM SVINPRODUKTION AB</NAMN>
        <ADDRESS>EVERÖD 8</ADDRESS>
        <CITY>TOMELILLA</CITY>
        <POSTCODE>27393</POSTCODE>
        <ZONE/>
        <COUNTRY/>
        <ROADDESC/>
        <REFERENCE/>
        <CONTACT/>
        <PHONE>070 3231161, 070 3231161</PHONE>
        <CUSTOMERID/>
      </Receiver>

      <LOADDATE>2026-04-20</LOADDATE>
      <LOADTERMINALTIME>2026-04-20T07:15</LOADTERMINALTIME>
      <LOADWAITTIME>0</LOADWAITTIME>
      <LOADWAITINFO/>
      <LOADSTARTED>2026-04-20T07:15</LOADSTARTED>
      <LOADFINISHED>2026-04-20T08:30</LOADFINISHED>

      <UNLOADDATE>2026-04-20</UNLOADDATE>
      <UNLOADTERMINALTIME>2026-04-20T11:55</UNLOADTERMINALTIME>
      <UNLOADWAITTIME>0</UNLOADWAITTIME>
      <UNLOADWAITINFO/>
      <UNLOADSTARTED>2026-04-20T11:55</UNLOADSTARTED>
      <UNLOADFINISHED>2026-04-20T12:40</UNLOADFINISHED>

      <TOTALWEIGHT>40030</TOTALWEIGHT>
      <LOADEDWEIGHT>40030</LOADEDWEIGHT>
      <DELIVEREDWEIGHT>40030</DELIVEREDWEIGHT>
      <RETURNWEIGHT>0</RETURNWEIGHT>
      <ORDEREDWEIGHT>40000</ORDEREDWEIGHT>
      <FLM>0</FLM>
      <PPL>0</PPL>
      <M3>0</M3>
      <KM>169</KM>

      <WEIGHTBILLNO/>

      <Goods>
        <GodsRow>
          <VIKT>40030</VIKT>
          <ANTAL>0</ANTAL>
          <SORT/>
          <ANTAL2>0</ANTAL2>
          <SORT2/>
          <L>0</L>
          <B>0</B>
          <H>0</H>
          <KOLLI>0</KOLLI>
          <KOLLISLAG/>
          <MTRL>SLAKTFOR AM FAS 2 MJÖL BK</MTRL>
          <MTRLPLATS/>
          <MARKNING>286671</MARKNING>
          <INFO/>
          <GODSID/>
          <VAGSEDEL/>
          <VARUSLAG>SLAKTFOR AM FAS 2 MJÖL BK</VARUSLAG>
          <FLM>0</FLM>
          <PPL>0</PPL>
          <M3>0</M3>
          <BOKAD_VIKT>40000</BOKAD_VIKT>
          <LASTAD_VIKT>40030</LASTAD_VIKT>
          <LOSSAD_VIKT>40030</LOSSAD_VIKT>
          <RETUR_VIKT>0</RETUR_VIKT>
          <STAPELBAR>false</STAPELBAR>
          <TEMP_FROM>0</TEMP_FROM>
          <TEMP_TO>0</TEMP_TO>
          <ADR>false</ADR>
          <ADRKlass/>
          <UN/>
          <EWC/>
          <ADRVIKT>0</ADRVIKT>
          <TAGGID/>
          <BEHNR/>
          <UPPDRAGSTYP/>
        </GodsRow>
      </Goods>

    </Order>
  </Orders>

</OrderStatus>
```

---

## Notes

- `TRANSPORTERORDERID` is Dirigera's internal `ORDERS.PK` — useful as a support reference.
- `ORDERID` is the EDI identifier (`ORDERS.EDIORDERID`) that external systems use to reference the order.
- `WEIGHTBILLNO` (in the documents block) carries `ORDERS.FRAKTSEDELNR` — the freight document number.
- `LOADSTARTED` / `LOADFINISHED` are combined from `AVS_ANKDAG` (date) and `AVS_ANKTID` / `AVS_AVGTID` (time). Format: `YYYY-MM-DDTHH:MM`. If only the date is recorded, the time part is omitted.
- `UNLOADSTARTED` / `UNLOADFINISHED` follow the same pattern using `MOTT_ANKDAG` + `MOTT_ANKTID` / `MOTT_AVGTID`.
- `LASTTID` / `LASTTIDTOM` are the planned loading time window from the order booking. `LOSSTID` / `LOSSTIDTOM` are the same for unloading.
- `LOADTERMINALTIME` and `UNLOADTERMINALTIME` are the timestamps recorded by the driver in the transport record.
- `TOTALWEIGHT` is `ORDERS.VIKT` — the registered weight. `ORDEREDWEIGHT` is `ORDERS.BESTALLD_VIKT` — the booked weight. They may differ.
- `LOADWAITTIME` and `UNLOADWAITTIME` are in **minutes**.
- In compact mode (default), empty strings are omitted and zero numeric values are omitted. In full-structure mode, empty strings appear as self-closing tags (`<FIELD/>`) and zeros appear as `<FIELD>0</FIELD>`.
- `<CleaningJournal>` is only present when the order has a vehicle cleaning journal. The same journal can be fetched on its own with `GET /RengoringsJournal/{ORDERID}`.

---

## Best Practices

### Date and Time Fields
- Dates: `YYYY-MM-DD`
- Times: `HH:MM` (24-hour)
- Combined datetimes: `YYYY-MM-DDTHH:MM`

### Numeric Values
- Decimal point (`.`), no thousand separators
- Weight in kilograms (kg)
- Distance in kilometers (km)
- Volume in cubic meters (m³)
- Wait times in minutes

### Character Encoding
- Always UTF-8
- XML declaration: `<?xml version="1.0" encoding="UTF-8"?>`

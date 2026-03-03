# XML - Sending Order Status to Dirigera

This documentation describes the XML format for receiving order status updates to the Dirigera API.

## Overview

The OrderStatus XML message allows you to receive transport order information including loading/unloading details, weights, volumes, and status updates from the Dirigera platform.

## Requesting status for orders

If you are requesting the information yourself. Then this can be done with the Dirigera API.

### Endpoint

```
GET https://api.dirigera.se/v1/orderstatus/{orderId}
```

### Authentication

Include your API key in the request header:
```
Authorization: Bearer YOUR_API_KEY
Content-Type: application/xml
```

## XML Structure

### Complete Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OrderStatus xmlns="http://schemas.dirigera.se/order/v1">
  <!-- Metadata Section -->
  <Metadata>
    <MessageId>550e8400-e29b-41d4-a716-446655440000</MessageId>
    <MessageType>OrderStatus</MessageType>
    <SourceSystem>YourTMS</SourceSystem>
    <DestinationSystem>Dirigera</DestinationSystem>
    <Timestamp>2026-03-03T14:30:00Z</Timestamp>
    <Version>1.0</Version>
    <Priority>Normal</Priority>
    <RetryCount>0</RetryCount>
  </Metadata>
  
  <!-- Order Data Section -->
  <Orders>
    <Order>
      <!-- Order Identification -->
      <ORDERID>ORD-2026-001234</ORDERID>
      <TRANSPORTERORDERID>HNT-456789</TRANSPORTERORDERID>
      <TRIPID>TRIP-789012</TRIPID>
      <WAYBILLNO>123 456 789 1</WAYBILLNO>
      
      <!-- Status Information -->
      <ORDERSTATUS>IN_TRANSIT</ORDERSTATUS>
      <ECONOMYSTATUS>INVOICED</ECONOMYSTATUS>
      
      <!-- Delivery Conditions -->
      <DELIVERYCONDITIONS>100054-100R</DELIVERYCONDITIONS>
      <LOADINFO>Väg 45, infart från norr, grind kod 1234</LOADINFO>
      <UNLOADINFO>Industrivägen 12, bakre rampen</UNLOADINFO>
      
      <!-- Vehicle Information -->
      <REGNO>ABC123</REGNO>
      
      <!-- Loading Information -->
      <LOADDATE>2026-01-23</LOADDATE>
      <LOADTIMESTART>12:00</LOADTIMESTART>
      <LOADTIMEEND>13:00</LOADTIMEEND>
      <LOADWAITTIME>15.5</LOADWAITTIME>
      <LOADWAITINFO>Väntetid på grund av kö vid terminal</LOADWAITINFO>
      
      <!-- Unloading Information -->
      <UNLOADDATE>2026-01-24</UNLOADDATE>
      <UNLOADTIMESTART>08:00</UNLOADTIMESTART>
      <UNLOADTIMEEND>09:30</UNLOADTIMEEND>
      <UNLOADWAITTIME>20.0</UNLOADWAITTIME>
      <UNLOADWAITINFO>Fördröjning vid lastbrygga</UNLOADWAITINFO>
      
      <!-- Weight and Volume Information -->
      <LOADEDWEIGHT>15000.5</LOADEDWEIGHT>
      <DELIVEREDWEIGHT>14950.0</DELIVEREDWEIGHT>
      <RETURNWEIGHT>50.5</RETURNWEIGHT>
      <ORDEREDWEIGHT>15000.0</ORDEREDWEIGHT>
      <FLM>12.5</FLM>
      <PPL>33</PPL>
      <M3>45.8</M3>
      <KM>450.5</KM>
      
      <!-- Additional Documents -->
      <WEIGHTBILLNO>WB-2026-001234</WEIGHTBILLNO>
    </Order>
  </Orders>
</OrderStatus>
```

## Field Specifications

### Metadata Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `MessageId` | String (UUID) | Yes | Unique identifier for this message. Use UUID format (e.g., 550e8400-e29b-41d4-a716-446655440000) |
| `MessageType` | String | Yes | Type of message. Always "OrderStatus" for order status updates |
| `SourceSystem` | String | Yes | Name or identifier of the sending system |
| `DestinationSystem` | String | Yes | Name or identifier of the destination system (typically "Dirigera") |
| `Timestamp` | DateTime | Yes | Message creation timestamp in ISO 8601 format (YYYY-MM-DDTHH:MM:SSZ) |
| `Version` | String | Yes | API version (currently "1.0") |
| `Priority` | String | No | Message priority: "Normal", "High", "Low". Default: "Normal" |
| `RetryCount` | Integer | No | Number of retry attempts for this message. Default: 0 |

### Order Identification Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ORDERID` | String | Yes | Your unique order identifier/number |
| `TRANSPORTERORDERID` | String | No | HNT's order number (reference for support inquiries) |
| `TRIPID` | String | No | Trip/journey number |
| `WAYBILLNO` | String | No | Waybill or transport document number (e.g., "123 456 789 1") |

### Status Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `ORDERSTATUS` | String | Yes | Current status of the order |
| `ECONOMYSTATUS` | String | No | Financial/billing status |
<!-- 
#### Valid Order Status Values

- `CREATED` - Order created
- `PLANNED` - Order planned
- `ASSIGNED` - Assigned to vehicle/driver
- `IN_TRANSIT` - Currently in transit
- `LOADING` - Currently loading
- `LOADED` - Loading completed
- `UNLOADING` - Currently unloading
- `DELIVERED` - Delivery completed
- `CANCELLED` - Order cancelled
- `ON_HOLD` - Order on hold

#### Valid Economy Status Values

- `NOT_INVOICED` - Not yet invoiced
- `INVOICED` - Invoice sent
- `PAID` - Payment received
- `PARTIAL_PAYMENT` - Partial payment received
- `OVERDUE` - Payment overdue
-->
### Delivery Information Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `DELIVERYCONDITIONS` | String | No | Contract or delivery terms (e.g., "100054-100R") |
| `LOADINFO` | String | No | Loading instructions - road codes, access information, gate codes |
| `UNLOADINFO` | String | No | Unloading instructions - road codes, access information |
| `REGNO` | String | No | Vehicle registration number |

### Loading Information Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `LOADDATE` | Date | No | Loading date in format YYYY-MM-DD |
| `LOADTIMESTART` | Time | No | Start of loading time window in format HH:MM |
| `LOADTIMEEND` | Time | No | End of loading time window in format HH:MM |
| `LOADWAITTIME` | Float | No | Wait time at loading location in minutes (e.g., 15.5) |
| `LOADWAITINFO` | String | No | Additional information about loading wait time |

### Unloading Information Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `UNLOADDATE` | Date | No | Unloading date in format YYYY-MM-DD |
| `UNLOADTIMESTART` | Time | No | Start of unloading time window in format HH:MM |
| `UNLOADTIMEEND` | Time | No | End of unloading time window in format HH:MM |
| `UNLOADWAITTIME` | Float | No | Wait time at unloading location in minutes |
| `UNLOADWAITINFO` | String | No | Additional information about unloading wait time |

### Weight and Volume Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `LOADEDWEIGHT` | Float | No | Weight at point of loading in kilograms |
| `DELIVEREDWEIGHT` | Float | No | Weight at point of delivery in kilograms |
| `RETURNWEIGHT` | Float | No | Return weight (goods not delivered) in kilograms |
| `ORDEREDWEIGHT` | Float | No | Originally ordered weight in kilograms |
| `FLM` | Float | No | Loading meters (flakmeter) |
| `PPL` | Integer | No | Number of pallet places |
| `M3` | Float | No | Volume in cubic meters |
| `KM` | Float | No | Distance traveled in kilometers |

### Document Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `WEIGHTBILLNO` | String | No | Weight bill/certificate number if applicable |


## Best Practices

### Timestamp Format
- Use ISO 8601 format with UTC timezone: `2026-03-03T14:30:00`

### Date and Time Fields
- Dates: `YYYY-MM-DD` (e.g., 2026-01-23)
- Times: `HH:MM` in 24-hour format (e.g., 14:30)

### Numeric Values
- Use decimal point (.) for float values, not comma
- Don't include thousand separators
- Weight in kilograms (kg)
- Distance in kilometers (km)
- Volume in cubic meters (m³)
- Time in minutes

### Character Encoding
- Always use UTF-8 encoding
- Include XML declaration: `<?xml version="1.0" encoding="UTF-8"?>`

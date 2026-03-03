<html>
<body>
<!--StartFragment--><html><head></head><body><h1>XML - Sending Order Status to Dirigera</h1>
<p>This documentation describes the XML format for sending order status updates to the Dirigera API.</p>
<h2>Overview</h2>
<p>The OrderStatus XML message allows you to send transport order information including loading/unloading details, weights, volumes, and status updates to the Dirigera platform.</p>
<h2>Endpoint</h2>
<pre><code>POST https://api.dirigera.se/v1/orderstatus
</code></pre>
<h2>Authentication</h2>
<p>Include your API key in the request header:</p>
<pre><code>Authorization: Bearer YOUR_API_KEY
Content-Type: application/xml
</code></pre>
<h2>XML Structure</h2>
<h3>Root Element</h3>
<pre><code class="language-xml">&lt;OrderStatus xmlns="http://schemas.dirigera.se/order/v1"&gt;
</code></pre>
<h3>Complete Example</h3>
<pre><code class="language-xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;OrderStatus xmlns="http://schemas.dirigera.se/order/v1"&gt;
  &lt;!-- Metadata Section --&gt;
  &lt;Metadata&gt;
    &lt;MessageId&gt;550e8400-e29b-41d4-a716-446655440000&lt;/MessageId&gt;
    &lt;MessageType&gt;OrderStatus&lt;/MessageType&gt;
    &lt;SourceSystem&gt;YourTMS&lt;/SourceSystem&gt;
    &lt;DestinationSystem&gt;Dirigera&lt;/DestinationSystem&gt;
    &lt;Timestamp&gt;2026-03-03T14:30:00Z&lt;/Timestamp&gt;
    &lt;Version&gt;1.0&lt;/Version&gt;
    &lt;Priority&gt;Normal&lt;/Priority&gt;
    &lt;RetryCount&gt;0&lt;/RetryCount&gt;
  &lt;/Metadata&gt;
  
  &lt;!-- Order Data Section --&gt;
  &lt;Orders&gt;
    &lt;Order&gt;
      &lt;!-- Order Identification --&gt;
      &lt;ORDERID&gt;ORD-2026-001234&lt;/ORDERID&gt;
      &lt;TRANSPORTERORDERID&gt;HNT-456789&lt;/TRANSPORTERORDERID&gt;
      &lt;TRIPID&gt;TRIP-789012&lt;/TRIPID&gt;
      &lt;WAYBILLNO&gt;123 456 789 1&lt;/WAYBILLNO&gt;
      
      &lt;!-- Status Information --&gt;
      &lt;ORDERSTATUS&gt;IN_TRANSIT&lt;/ORDERSTATUS&gt;
      &lt;ECONOMYSTATUS&gt;INVOICED&lt;/ECONOMYSTATUS&gt;
      
      &lt;!-- Delivery Conditions --&gt;
      &lt;DELIVERYCONDITIONS&gt;100054-100R&lt;/DELIVERYCONDITIONS&gt;
      &lt;LOADINFO&gt;Väg 45, infart från norr, grind kod 1234&lt;/LOADINFO&gt;
      &lt;UNLOADINFO&gt;Industrivägen 12, bakre rampen&lt;/UNLOADINFO&gt;
      
      &lt;!-- Vehicle Information --&gt;
      &lt;REGNO&gt;ABC123&lt;/REGNO&gt;
      
      &lt;!-- Loading Information --&gt;
      &lt;LOADDATE&gt;2026-01-23&lt;/LOADDATE&gt;
      &lt;LOADTIMESTART&gt;12:00&lt;/LOADTIMESTART&gt;
      &lt;LOADTIMEEND&gt;13:00&lt;/LOADTIMEEND&gt;
      &lt;LOADWAITTIME&gt;15.5&lt;/LOADWAITTIME&gt;
      &lt;LOADWAITINFO&gt;Väntetid på grund av kö vid terminal&lt;/LOADWAITINFO&gt;
      
      &lt;!-- Unloading Information --&gt;
      &lt;UNLOADDATE&gt;2026-01-24&lt;/UNLOADDATE&gt;
      &lt;UNLOADTIMESTART&gt;08:00&lt;/UNLOADTIMESTART&gt;
      &lt;UNLOADTIMEEND&gt;09:30&lt;/UNLOADTIMEEND&gt;
      &lt;UNLOADWAITTIME&gt;20.0&lt;/UNLOADWAITTIME&gt;
      &lt;UNLOADWAITINFO&gt;Fördröjning vid lastbrygga&lt;/UNLOADWAITINFO&gt;
      
      &lt;!-- Weight and Volume Information --&gt;
      &lt;LOADEDWEIGHT&gt;15000.5&lt;/LOADEDWEIGHT&gt;
      &lt;DELIVEREDWEIGHT&gt;14950.0&lt;/DELIVEREDWEIGHT&gt;
      &lt;RETURNWEIGHT&gt;50.5&lt;/RETURNWEIGHT&gt;
      &lt;ORDEREDWEIGHT&gt;15000.0&lt;/ORDEREDWEIGHT&gt;
      &lt;FLM&gt;12.5&lt;/FLM&gt;
      &lt;PPL&gt;33&lt;/PPL&gt;
      &lt;M3&gt;45.8&lt;/M3&gt;
      &lt;KM&gt;450.5&lt;/KM&gt;
      
      &lt;!-- Additional Documents --&gt;
      &lt;WEIGHTBILLNO&gt;WB-2026-001234&lt;/WEIGHTBILLNO&gt;
    &lt;/Order&gt;
  &lt;/Orders&gt;
&lt;/OrderStatus&gt;
</code></pre>
<h2>Field Specifications</h2>
<h3>Metadata Fields</h3>

Field | Type | Required | Description
-- | -- | -- | --
MessageId | String (UUID) | Yes | Unique identifier for this message. Use UUID format (e.g., 550e8400-e29b-41d4-a716-446655440000)
MessageType | String | Yes | Type of message. Always "OrderStatus" for order status updates
SourceSystem | String | Yes | Name or identifier of the sending system
DestinationSystem | String | Yes | Name or identifier of the destination system (typically "Dirigera")
Timestamp | DateTime | Yes | Message creation timestamp in ISO 8601 format (YYYY-MM-DDTHH:MM:SSZ)
Version | String | Yes | API version (currently "1.0")
Priority | String | No | Message priority: "Normal", "High", "Low". Default: "Normal"
RetryCount | Integer | No | Number of retry attempts for this message. Default: 0


<h2>Best Practices</h2>
<h3>MessageId Generation</h3>
<ul>
<li>Always generate a unique UUID for each message</li>
<li>Store MessageIds to avoid duplicate submissions</li>
<li>Use UUIDv4 format: <code>xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx</code></li>
</ul>
<h3>Timestamp Format</h3>
<ul>
<li>Use ISO 8601 format with UTC timezone: <code>2026-03-03T14:30:00Z</code></li>
<li>Always include seconds</li>
<li>Always use UTC (Z suffix)</li>
</ul>
<h3>Date and Time Fields</h3>
<ul>
<li>Dates: <code>YYYY-MM-DD</code> (e.g., 2026-01-23)</li>
<li>Times: <code>HH:MM</code> in 24-hour format (e.g., 14:30)</li>
</ul>
<h3>Numeric Values</h3>
<ul>
<li>Use decimal point (.) for float values, not comma</li>
<li>Don't include thousand separators</li>
<li>Weight in kilograms (kg)</li>
<li>Distance in kilometers (km)</li>
<li>Volume in cubic meters (m³)</li>
<li>Time in minutes</li>
</ul>
<h3>Character Encoding</h3>
<ul>
<li>Always use UTF-8 encoding</li>
<li>Include XML declaration: <code>&lt;?xml version="1.0" encoding="UTF-8"?&gt;</code></li>
</ul>
<h3>Error Handling</h3>
<ul>
<li>Implement retry logic for network failures</li>
<li>Increment <code>RetryCount</code> for each retry attempt</li>
<li>Wait exponentially between retries (e.g., 1s, 2s, 4s, 8s)</li>
<li>Maximum 5 retry attempts recommended</li>
</ul>
<h2>Code Examples</h2>
<h3>C# Example</h3>
<pre><code class="language-csharp">using System;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;
using System.Xml.Linq;

public class DirigeraClient
{
    private readonly HttpClient _client;
    private readonly string _apiKey;

    public DirigeraClient(string apiKey)
    {
        _apiKey = apiKey;
        _client = new HttpClient();
        _client.DefaultRequestHeaders.Add("Authorization", $"Bearer {apiKey}");
    }

    public async Task&lt;bool&gt; SendOrderStatus(string orderId, string status)
    {
        var xml = new XDocument(
            new XDeclaration("1.0", "UTF-8", null),
            new XElement(XName.Get("OrderStatus", "http://schemas.dirigera.se/order/v1"),
                new XElement("Metadata",
                    new XElement("MessageId", Guid.NewGuid().ToString()),
                    new XElement("MessageType", "OrderStatus"),
                    new XElement("SourceSystem", "MyTMS"),
                    new XElement("DestinationSystem", "Dirigera"),
                    new XElement("Timestamp", DateTime.UtcNow.ToString("yyyy-MM-ddTHH:mm:ssZ")),
                    new XElement("Version", "1.0"),
                    new XElement("Priority", "Normal"),
                    new XElement("RetryCount", 0)
                ),
                new XElement("Orders",
                    new XElement("Order",
                        new XElement("ORDERID", orderId),
                        new XElement("ORDERSTATUS", status)
                    )
                )
            )
        );

        var content = new StringContent(xml.ToString(), Encoding.UTF8, "application/xml");
        var response = await _client.PostAsync(
            "https://api.dirigera.se/v1/orderstatus", 
            content
        );

        return response.IsSuccessStatusCode;
    }
}
</code></pre>
<h3>Python Example</h3>
<pre><code class="language-python">import requests
import uuid
from datetime import datetime
from xml.etree.ElementTree import Element, SubElement, tostring

def send_order_status(api_key, order_id, status):
    # Create XML structure
    root = Element('OrderStatus')
    root.set('xmlns', 'http://schemas.dirigera.se/order/v1')
    
    # Metadata
    metadata = SubElement(root, 'Metadata')
    SubElement(metadata, 'MessageId').text = str(uuid.uuid4())
    SubElement(metadata, 'MessageType').text = 'OrderStatus'
    SubElement(metadata, 'SourceSystem').text = 'MyTMS'
    SubElement(metadata, 'DestinationSystem').text = 'Dirigera'
    SubElement(metadata, 'Timestamp').text = datetime.utcnow().strftime('%Y-%m-%dT%H:%M:%SZ')
    SubElement(metadata, 'Version').text = '1.0'
    SubElement(metadata, 'Priority').text = 'Normal'
    SubElement(metadata, 'RetryCount').text = '0'
    
    # Orders
    orders = SubElement(root, 'Orders')
    order = SubElement(orders, 'Order')
    SubElement(order, 'ORDERID').text = order_id
    SubElement(order, 'ORDERSTATUS').text = status
    
    # Convert to string
    xml_data = tostring(root, encoding='utf-8', method='xml')
    xml_string = b'&lt;?xml version="1.0" encoding="UTF-8"?&gt;\n' + xml_data
    
    # Send request
    headers = {
        'Authorization': f'Bearer {api_key}',
        'Content-Type': 'application/xml'
    }
    
    response = requests.post(
        'https://api.dirigera.se/v1/orderstatus',
        data=xml_string,
        headers=headers
    )
    
    return response.status_code == 200

# Usage
api_key = 'your_api_key_here'
success = send_order_status(api_key, 'ORD-2026-001234', 'IN_TRANSIT')
print(f'Status update sent: {success}')
</code></pre>
<h3>PHP Example</h3>
<pre><code class="language-php">&lt;?php

class DirigeraClient {
    private $apiKey;
    private $endpoint = 'https://api.dirigera.se/v1/orderstatus';
    
    public function __construct($apiKey) {
        $this-&gt;apiKey = $apiKey;
    }
    
    public function sendOrderStatus($orderId, $status) {
        $messageId = $this-&gt;generateUUID();
        $timestamp = gmdate('Y-m-d\TH:i:s\Z');
        
        $xml = &lt;&lt;&lt;XML
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;OrderStatus xmlns="http://schemas.dirigera.se/order/v1"&gt;
  &lt;Metadata&gt;
    &lt;MessageId&gt;{$messageId}&lt;/MessageId&gt;
    &lt;MessageType&gt;OrderStatus&lt;/MessageType&gt;
    &lt;SourceSystem&gt;MyTMS&lt;/SourceSystem&gt;
    &lt;DestinationSystem&gt;Dirigera&lt;/DestinationSystem&gt;
    &lt;Timestamp&gt;{$timestamp}&lt;/Timestamp&gt;
    &lt;Version&gt;1.0&lt;/Version&gt;
    &lt;Priority&gt;Normal&lt;/Priority&gt;
    &lt;RetryCount&gt;0&lt;/RetryCount&gt;
  &lt;/Metadata&gt;
  &lt;Orders&gt;
    &lt;Order&gt;
      &lt;ORDERID&gt;{$orderId}&lt;/ORDERID&gt;
      &lt;ORDERSTATUS&gt;{$status}&lt;/ORDERSTATUS&gt;
    &lt;/Order&gt;
  &lt;/Orders&gt;
&lt;/OrderStatus&gt;
XML;
        
        $ch = curl_init($this-&gt;endpoint);
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
        curl_setopt($ch, CURLOPT_POST, true);
        curl_setopt($ch, CURLOPT_POSTFIELDS, $xml);
        curl_setopt($ch, CURLOPT_HTTPHEADER, [
            'Authorization: Bearer ' . $this-&gt;apiKey,
            'Content-Type: application/xml'
        ]);
        
        $response = curl_exec($ch);
        $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
        curl_close($ch);
        
        return $httpCode == 200;
    }
    
    private function generateUUID() {
        return sprintf('%04x%04x-%04x-%04x-%04x-%04x%04x%04x',
            mt_rand(0, 0xffff), mt_rand(0, 0xffff),
            mt_rand(0, 0xffff),
            mt_rand(0, 0x0fff) | 0x4000,
            mt_rand(0, 0x3fff) | 0x8000,
            mt_rand(0, 0xffff), mt_rand(0, 0xffff), mt_rand(0, 0xffff)
        );
    }
}

// Usage
$client = new DirigeraClient('your_api_key_here');
$success = $client-&gt;sendOrderStatus('ORD-2026-001234', 'IN_TRANSIT');
echo "Status update sent: " . ($success ? 'Yes' : 'No');
?&gt;
</code></pre>
<h2>Testing</h2>
<h3>Test Environment</h3>
<p>Use the test endpoint for development and testing:</p>
<pre><code>POST https://api-test.dirigera.se/v1/orderstatus
</code></pre>
<h3>Sample Test Data</h3>
<pre><code class="language-xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;OrderStatus xmlns="http://schemas.dirigera.se/order/v1"&gt;
  &lt;Metadata&gt;
    &lt;MessageId&gt;test-550e8400-e29b-41d4-a716-446655440000&lt;/MessageId&gt;
    &lt;MessageType&gt;OrderStatus&lt;/MessageType&gt;
    &lt;SourceSystem&gt;TestSystem&lt;/SourceSystem&gt;
    &lt;DestinationSystem&gt;Dirigera&lt;/DestinationSystem&gt;
    &lt;Timestamp&gt;2026-03-03T14:30:00Z&lt;/Timestamp&gt;
    &lt;Version&gt;1.0&lt;/Version&gt;
    &lt;Priority&gt;Normal&lt;/Priority&gt;
    &lt;RetryCount&gt;0&lt;/RetryCount&gt;
  &lt;/Metadata&gt;
  &lt;Orders&gt;
    &lt;Order&gt;
      &lt;ORDERID&gt;TEST-ORDER-001&lt;/ORDERID&gt;
      &lt;ORDERSTATUS&gt;IN_TRANSIT&lt;/ORDERSTATUS&gt;
    &lt;/Order&gt;
  &lt;/Orders&gt;
&lt;/OrderStatus&gt;
</code></pre>
<h2>Validation</h2>
<p>Before sending XML to the API, validate against these requirements:</p>
<ul>
<li>[ ] XML is well-formed and valid UTF-8</li>
<li>[ ] Root element is <code>&lt;OrderStatus&gt;</code> with correct namespace</li>
<li>[ ] <code>MessageId</code> is a valid UUID</li>
<li>[ ] <code>Timestamp</code> is in ISO 8601 format with UTC timezone</li>
<li>[ ] At least one <code>&lt;Order&gt;</code> element is present</li>
<li>[ ] Each order has a unique <code>ORDERID</code></li>
<li>[ ] Status values are from the allowed list</li>
<li>[ ] Date fields use YYYY-MM-DD format</li>
<li>[ ] Time fields use HH:MM format</li>
<li>[ ] Numeric values use decimal point notation</li>
</ul>
<h2>Support</h2>
<p>For technical support or questions about the API:</p>
<ul>
<li><strong>Email</strong>: api-support@dirigera.se</li>
<li><strong>Documentation</strong>: https://github.com/DirigeraPublic/Documentation</li>
<li><strong>API Status</strong>: https://status.dirigera.se</li>
</ul>
<h2>Changelog</h2>
<h3>Version 1.0 (2026-03-03)</h3>
<ul>
<li>Initial release of XML OrderStatus API</li>
<li>Support for order identification, status, loading/unloading details</li>
<li>Weight and volume information</li>
<li>Metadata for message tracking and routing</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
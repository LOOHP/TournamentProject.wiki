## Definitions
The tournament server accepts connections from TCP clients and communicates with them using packets. A packet is a sequence of bytes sent over the TCP connection. The meaning of a packet depends on its packet ID.

### Data Types
|Data Type|Size (Byte)|Encode|Notes|
|---|---|---|---|
|Byte|1|An integer between -128 and 127|Signed 8-bit integer, two's complement.|
|Int|4|An integer between -2147483648 and 2147483647|Signed 32-bit integer, two's complement.|
|String|≥ 4|A sequence of Unicode scalar values|UTF-8 string prefixed with its size in bytes as an Int.|
|Mapping|≥ 4|See below||
|Array of X|Count times size of X|Zero or more fields of type X|The count must be known from the context.|

\
**Mapping**
<table>
  <tr>
    <th>Field Name</td>
    <th colspan="2">Field Type</td>
    <th>Notes</td>
  </tr>
  <tr>
    <td>Size</td>
    <td colspan="2">Int</td>
    <td>Size of the following array (Size of the mapping)</td>
  </tr>
  <tr>
    <td rowspan="2">Entries</td>
    <td rowspan="2">Array</td>
    <td>String</td>
    <td>The key of an entry</td>
  </tr>
  <tr>
    <td>String</td>
    <td>The value of the previous key</td>
  </tr>
</table>

***

### Packet format
|Field Name|Field Type|Notes|
|---|---|---|
|Length|Int|Length of Packet ID + Data|
|Packet ID|Byte||
|Data|Byte Array|Depends on the packet ID, see the sections below|

***

### Clientbound
**Normal Console Output**
|Packet ID|Bound To|Fields|Description|
|---|---|---|---|
|0x00|Client|String|The text to append to the client console display|

**Send Report**
|Packet ID|Bound To|Fields|Description|
|---|---|---|---|
|0x01|Client|String|The text of the report sent|

Note: This packet is sent whenever a Request Report packet is received from the client.

**Finish Report**
|Packet ID|Bound To|Fields|Description|
|---|---|---|---|
|0x02|Client|String|The text of the report sent|

Note: A prompt asking the client to save the report will appear once a client receive this packet.

**Send Round Number**
|Packet ID|Bound To|Fields|Description|
|---|---|---|---|
|0x03|Client|Int|The number of rounds of the current competition|

Note: This packet is sent in response to Request Round Number packet and when a client first connects.

**Send Client Language**
|Packet ID|Bound To|Fields|Description|
|---|---|---|---|
|0x04|Client|Mapping of String key and String value|The Language Mapping to send to the client|

Note: This packet is sent when a client first connects, a prompt asking the user to apply the language pack or not will be created on the client.

***

### Serverbound
**Command Input**
|Packet ID|Bound To|Fields|Description|
|---|---|---|---|
|0x00|Server|String|The command to execute|

**Request Report**
|Packet ID|Bound To|Fields|Description|
|---|---|---|---|
|0x01|Server|*(No fields)*||

**Request Round Number**
|Packet ID|Bound To|Fields|Description|
|---|---|---|---|
|0x02|Server|*(No fields)*||
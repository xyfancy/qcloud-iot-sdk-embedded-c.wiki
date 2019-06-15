## MQTT控制包结构
MQTT控制包包括三部分：固定头部、可变头部和消息体。
![mqtt控制包结构](https://github.com/xyfancy/qcloud-iot-sdk-embedded-c/blob/master/docs/wiki/MQTT_Control_Packet_Structure.png)

## Fixed Header（固定头部）
### MQTT Control Packet type（控制包类型）
|名称|值|方向|描述|
|---|---|---|---|
|Reserved|0|Forbidden|Reserved|
|CONNECT|1|C2S|Client request to connect to Server|
|CONNACK|2|S2C|Connect acknowledgment|
|PUBLISH|3|C2S or S2C|Publish message|
|PUBACK|4|C2S or S2C|Publish acknowledgment (QoS 1)|
|PUBREC|5|C2S or S2C|Publish received (QoS 2 delivery part 1)|
|PUBREL|6|C2S or S2C|Publish release (QoS 2 delivery part 2)|
|PUBCOMP|7|C2S or S2C|Publish complete (QoS 2 delivery part 3)|
|SUBSCRIBE|8|C2S|Subscribe request|
|SUBACK|9|S2C|Subscribe acknowledgment|
|UNSUBSCRIBE|10|C2S|Unsubscribe request|
|UNSUBACK|11|S2C|Unsubscribe acknowledgment|
|PINGREQ|12|C2S|PING request|
|PINGRESP|13|S2C|PING response|
|DISCONNECT|14|C2S or S2C（v5.0中加入）|Disconnect notification|
|AUTH（v5.0中加入，v3.1.1中同Reserved）|15|C2S or S2C|Authentication exchange|

注：C2S表示Client to Server；S2C表示Server to Client。

客户端发送的包类型为：CONNECT、PUBLISH、PUBACK、PUBREC、PUBREL、PUBCOMP、SUBSCRIBE、UNSUBSCRIBE、PINGREQ、DISCONNECT、AUTH（v5.0中新加入）。

客户端接收的包类型为：CONNACK、PUBLISH、PUBACK、PUBREC、PUBREL、PUBCOMP、SUBACK、UNSUBACK、PINGRESP、DISCONNECT（v5.0中新加入）、AUTH（v5.0中新加入）。

### Flags（控制包标志）
|控制包类型|标志|Bit 3|Bit 2|Bit 1|Bit 0|
|---|---|---|---|---|---|
|CONNECT|Reserved|0|0|0|0|
|CONNACK|Reserved|0|0|0|0|
|PUBLISH|Used|DPU|QoS|QoS|RETAIN|
|PUBACK|Reserved|0|0|0|0|
|PUBREC|Reserved|0|0|0|0|
|PUBREL|Reserved|0|0|1|0|
|PUBCOMP|Reserved|0|0|0|0|
|SUBSCRIBE|Reserved|0|0|1|0|
|SUBACK|Reserved|0|0|0|0|
|UNSUBSCRIBE|Reserved|0|0|1|0|
|UNSUBACK|Reserved|0|0|0|0|
|PINGREQ|Reserved|0|0|0|0|
|PINGRESP|Reserved|0|0|0|0|
|DISCONNECT|Reserved|0|0|0|0|
|AUTH（v5.0中加入，v3.1.1中无该项）|Reserved|0|0|0|0|

标志为Reserved的Flags必须按照表中的值设置。

DPU、QoS和RETAIN含义详见PUBLISH控制包格式。

### Remaining Length（剩余长度）

剩余长度用来表示MQTT控制包除去固定头部外的剩余字节数量，编码为Variable Byte Integer。

Variable Byte Integer包含1到4个字节，每个字节加到0x7F向高字节进一，并且后续按照0x80~0xFF循环实现128进制，这样程序检测最高位为1时表明该字节并不是最后一个字节。比如129对应为0x81 0x01，检测到0x80中最高位为1，则后一个字节仍然属于剩余长度，最多不超过4个字节。**同样的，在v5.0中加入的可变头部的属性长度和属性标识符也用Variable Byte Integer表示。**

## Variable Header（可变头部）
### Packet Identifier（包标识符）
包标识符并不是所有类型的控制包都有的字段。

|控制包类型|是否有包标识符|
|---|---|
|CONNECT|NO|
|CONNACK|NO|
|PUBLISH|YES（if QoS > 0）|
|PUBACK|YES|
|PUBREC|YES|
|PUBREL|YES|
|PUBCOMP|YES|
|SUBSCRIBE|YES|
|SUBACK|YES|
|UNSUBSCRIBE|YES|
|UNSUBACK|YES|
|PINGREQ|NO|
|PINGRESP|NO|
|DISCONNECT|NO|
|AUTH（v5.0中加入，v3.1.1中无该项）|NO|

包标识符使用包括有以下几个规定：
* PUBLISH包当固定头部的QoS为0时，不能包含包标识符。
* 客户端发送一个新的SUBSCRIBE、UNSUBSCRIBE或者PUBLISH（QoS>0）类型的控制包时，必须包含一个当前未使用（即未收到相应的回复，此处v5.0和v3.1.1在PUBLISH QoS==2的情况下有区别）的非0标识符。
* 服务器发送一个新的PUBLISH（QoS>0）类型的控制包时，必须包含一个当前未使用（即未收到相应的回复，此处v5.0和v3.1.1在PUBLISH QoS==2的情况下有区别）的非0标识符。
* PUBACK、PUBREC、PUBCOMP类型的控制包需要和相应的PUBLISH类型的控制包包标识符一致；SUBACK、UNSUBACK类型的控制包需要分别和SUBSCIBE、UNSUBSCRIBE类型的控制包保持一致。

### Properties（属性，v5.0中加入）

包含属性字段的控制包类型有：CONNECT、CONNACK、PUBLISH、PUBACK、PUBREC、PUBREL、PUBCOMP、SUBSCRIBE、SUBACK、UNSUBSCRIBE、UNSUBACK、DISCONNECT和AUTH。特别的，对于CONNECT类型的控制包，在Payload（消息体）中的Will Properties（遗嘱属性）中也有可能包含相应的属性字段。

1. Property Length

与Remaining Length一样，使用Variable Byte Integer表示，用来表明属性包含的字节数。

2. Property

每条属性包括属性标识符和相应的属性值，属性标识符使用Variable Byte Integer表示，但目前只定义了1个字节。

|属性标识符|属性名称|值类型|控制包/遗嘱属性|
|---|---|---|---|
|0x01|Payload Format Indicator|Byte|PUBLISH, Will Properties|
|0x02|Message Expiry Interval|Four Byte Integer|PUBLISH, Will Properties|
|0x03|Content Type|UTF-8 Encoded String|PUBLISH, Will Properties|
|0x08|Response Topic|UTF-8 Encoded String|PUBLISH, Will Properties|
|0x09|Correlation Data|Binary Data|PUBLISH, Will Properties|
|0x0B|Subscription Identifier|Variable Byte Integer|PUBLISH, SUBSCRIBE|
|0x11|Session Expiry Interval|Four Byte Integer|CONNECT, CONNACK, DISCONNECT|
|0x12|Assigned Client Identifier|UTF-8 Encoded String|CONNACK|
|0x13|Server Keep Alive|Two Byte Integer|CONNACK|
|0x15|Authentication Method|UTF-8 Encoded String|CONNECT, CONNACK, AUTH|
|0x16|Authentication Data|Binary Data|CONNECT, CONNACK, AUTH|
|0x17|Request Problem Information|Byte|CONNECT|
|0x18|Will Delay Interval|Four Byte Integer|Will Properties|
|0x19|Request Response Information|Byte|CONNECT|
|0x1A|Response Information|UTF-8 Encoded String|CONNACK|
|0x1C|Server Reference|UTF-8 Encoded String|CONNACK, DISCONNECT|
|0x1F|Reason String|UTF-8 Encoded String|CONNACK, PUBACK, PUBREC, PUBREL, PUBCOMP, SUBACK, UNSUBACK, DISCONNECT, AUTH|
|0x21|Receive Maximum|Two Byte Integer|CONNECT, CONNACK|
|0x22|Topic Alias Maximum|Two Byte Integer|CONNECT, CONNACK|
|0x23|Topic Alias|Two Byte Integer|PUBLISH|
|0x24|Maximum QoS|Byte|CONNACK|
|0x25|Retain Available|Byte|CONNACK|
|0x26|User Property|UTF-8 Encoded String|CONNECT, CONNACK, PUBLISH, Will Properties, PUBACK, PUBREC, PUBREL, PUBCOMP, SUBSCRIBE, SUBACK, UNSUBSCRIBE, UNSUBACK, DISCONNECT, AUTH|
|0x27|Maximum Packet Size|Four Byte Integer|CONNECT, CONNACK|
|0x28|Wildcard Subscription Available|Byte|CONNACK|
|0x29|Subscription Identifier Available|Byte|CONNACK|
|0x2A|Shared Subscription Available|Byte|CONNACK|

## Payload（消息体）

消息体并不是所有类型的MQTT控制包都包含的，特别的对于PUBLISH类型的控制包，表示为Application Message，即应用消息。

|控制包类型|是否有消息体|
|---|---|
|CONNECT|Required|
|CONNACK|None|
|PUBLISH|Optional|
|PUBACK|None|
|PUBREC|None|
|PUBREL|None|
|PUBCOMP|None|
|SUBSCRIBE|Required|
|SUBACK|Required|
|UNSUBSCRIBE|Required|
|UNSUBACK|Required（v3.1.1中为None）|
|PINGREQ|None|
|PINGRESP|None|
|DISCONNECT|None|
|AUTH（v5.0中加入，v3.1.1中无该项）|None|

## Reason Code（v5.0中加入）

Reason Code长度为1个字节，表明操作的结果，低于0x80表明成功操作，通常为0。

CONNACK、PUBACK、PUBREC、PUBREL、PUBCOMP、DISCONNECT和AUTH类型的控制包包含一个Reason Code，位于可变头部。SUBACK和UNSUBACK类型的控制包包含一个或者多个Reason Code，位于Payload部分。

|Reason Code|名称|控制包|
|---|---|---|
|0x00|Success|CONNACK, PUBACK, PUBREC, PUBREL, PUBCOMP, UNSUBACK, AUTH|
|0x00|Normal disconnection|DISCONNECT|
|0x00|Granted QoS 0|SUBACK|
|0x01|Granted QoS 1|SUBACK|
|0x02|Granted QoS 2|SUBACK|
|0x04|Disconnect with Will Message|DISCONNECT|
|0x10|No matching subscribers|PUBACK, PUBREC|
|0x11|No subscription existed|UNSUBACK|
|0x18|Continue authentication|AUTH|
|0x19|Re-authenticate|AUTH|
|0x80|Unspecified error|CONNACK, PUBACK, PUBREC, SUBACK, UNSUBACK, DISCONNECT|
|0x81|Malformed Packet|CONNACK, DISCONNECT|
|0x82|Protocol Error|CONNACK, DISCONNECT|
|0x83|Implementation specific error|CONNACK, PUBACK, PUBREC, SUBACK, UNSUBACK, DISCONNECT|
|0x84|Unsupported Protocol Version|CONNACK|
|0x85|Client Identifier not valid|CONNACK|
|0x86|Bad User Name or Password|CONNACK|
|0x87|Not authorized|CONNACK, PUBACK, PUBREC, SUBACK, UNSUBACK, DISCONNECT|
|0x88|Server unavailable|CONNACK|
|0x89|Server busy|CONNACK, DISCONNECT|
|0x8A|Banned|CONNACK|
|0x8B|Server shutting down|DISCONNECT|
|0x8C|Bad authentication method|CONNACK, DISCONNECT|
|0x8D|Keep Alive timeout|DISCONNECT|
|0x8E|Session taken over|DISCONNECT|
|0x8F|Topic Filter invalid|SUBACK, UNSUBACK, DISCONNECT|
|0x90|Topic Name invalid|CONNACK, PUBACK, PUBREC, DISCONNECT|
|0x91|Packet Identifier in use|PUBACK, PUBREC, SUBACK, UNSUBACK|
|0x92|Packet Identifier not found|PUBREL, PUBCOMP|
|0x93|Receive Maximum exceeded|DISCONNECT|
|0x94|Topic Alias invalid|DISCONNECT|
|0x95|Packet too large|CONNACK, DISCONNECT|
|0x96|Message rate too high|DISCONNECT|
|0x97|Quota exceeded|CONNACK, PUBACK, PUBREC, SUBACK, DISCONNECT|
|0x98|Administrative action|DISCONNECT|
|0x99|Payload format invalid|CONNACK, PUBACK, PUBREC, DISCONNECT|
|0x9A|Retain not supported|CONNACK, DISCONNECT|
|0x9B|QoS not supported|CONNACK, DISCONNECT|
|0x9C|Use another server|CONNACK, DISCONNECT|
|0x9D|Server moved|CONNACK, DISCONNECT|
|0x9E|Shared Subscriptions not supported|SUBACK, DISCONNECT|
|0x9F|Connection rate exceeded|CONNACK, DISCONNECT|
|0xA0|Maximum connect time|DISCONNECT|
|0xA1|Subscription Identifiers not supported|SUBACK, DISCONNECT|
|0xA2|Wildcard Subscriptions not supported|SUBACK, DISCONNECT|










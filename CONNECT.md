## CONNECT-Connection Request
CONNECT类型的MQTT控制包用于客户端向服务器请求连接。

* 客户端向服务器发送的一个包必须为CONNECT类型
* 一次网络连接中，如果服务器接受到第二个CONNECT类型的MQTT控制包，将会当做Protocol Error（协议错误）并关闭网络连接。

## CONNECT类型MQTT控制包结构
CONNECT类型的MQTT控制包包括固定头部，可变头部和消息体。结构如图所示。

![](https://github.com/xyfancy/qcloud-iot-sdk-embedded-c/blob/master/docs/wiki/CONNECT_Packet_Structure.png)
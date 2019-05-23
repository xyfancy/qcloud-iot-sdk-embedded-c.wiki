针对客户端如何构建CONNECT包，对qcloud-iot-sdk-embedded-c中的源代码https://github.com/xyfancy/qcloud-iot-sdk-embedded-c/blob/master/src/mqtt/src/mqtt_client_connect.c进行分析。

## 固定头部
构造固定头部第一个字节，其中QoS设置为0即保证低4位为0。
```
rc = mqtt_init_packet_header(&header, CONNECT, QOS0, 0, 0);
mqtt_write_char(&ptr, header);
```

计算Remaining Length并写入。
```
rem_len = _get_packet_connect_rem_len(options);
ptr += mqtt_write_packet_rem_len(ptr, rem_len);
```

## 可变头部
输入Protocol Name和Protocol Level，其中MQTT是3.1.1版本规范。
```
if (4 == options->mqtt_version) {
    mqtt_write_utf8_string(&ptr, "MQTT");
    mqtt_write_char(&ptr, (unsigned char) 4);
} else {
    mqtt_write_utf8_string(&ptr, "MQIsdp");
    mqtt_write_char(&ptr, (unsigned char) 3);
}
```
```
flags |= (options->clean_session) ? MQTT_CONNECT_FLAG_CLEAN_SES : 0;
flags |= (options->username != NULL) ? MQTT_CONNECT_FLAG_USERNAME : 0;
#if defined(AUTH_WITH_NOTLS) && defined(AUTH_MODE_KEY)
flags |= MQTT_CONNECT_FLAG_PASSWORD;
#endif
mqtt_write_char(&ptr, flags);
```
```
mqtt_write_uint_16(&ptr, options->keep_alive_interval);
```
```
mqtt_write_utf8_string(&ptr, options->client_id);
```
  // 用户名
    if ((flags & MQTT_CONNECT_FLAG_USERNAME) && options->username != NULL) {
        mqtt_write_utf8_string(&ptr, options->username);
        HAL_Free(options->username);
    }

    if ((flags & MQTT_CONNECT_FLAG_PASSWORD) && options->password != NULL) {
    	mqtt_write_utf8_string(&ptr, options->password);
    	HAL_Free(options->password);
    }
```


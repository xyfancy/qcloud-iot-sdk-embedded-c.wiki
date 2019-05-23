针对客户端如何构建CONNECT包，对qcloud-iot-sdk-embedded-c中的源代码[mqtt_client_connect.c](https://github.com/xyfancy/qcloud-iot-sdk-embedded-c/blob/master/src/mqtt/src/mqtt_client_connect.c)相应部分进行理解。

## 固定头部
1. 构造固定头部第一个字节，其中QoS设置为0即保证低4位为0。
```
rc = mqtt_init_packet_header(&header, CONNECT, QOS0, 0, 0);
mqtt_write_char(&ptr, header);
```
2. 计算Remaining Length并写入。
```
rem_len = _get_packet_connect_rem_len(options);
ptr += mqtt_write_packet_rem_len(ptr, rem_len);
```

## 可变头部
1. 输入Protocol Name和Protocol Level，其中v3.1.1中Protocol Name中字符串为MQTT，Protocol Level为4；v3.1.0中Protocol Name中字符串为MQIsdp，Protocol Level为3。
```
if (4 == options->mqtt_version) {
    mqtt_write_utf8_string(&ptr, "MQTT");
    mqtt_write_char(&ptr, (unsigned char) 4);
} else {
    mqtt_write_utf8_string(&ptr, "MQIsdp");
    mqtt_write_char(&ptr, (unsigned char) 3);
}
```
2. 构造Connect Flags,并写入
```
    flags |= (options->clean_session) ? MQTT_CONNECT_FLAG_CLEAN_SES : 0;
    flags |= (options->username != NULL) ? MQTT_CONNECT_FLAG_USERNAME : 0;
#if defined(AUTH_WITH_NOTLS) && defined(AUTH_MODE_KEY)
    flags |= MQTT_CONNECT_FLAG_PASSWORD;
#endif
    mqtt_write_char(&ptr, flags);
```
3. 构造Keep Alive，并写入。
```
mqtt_write_uint_16(&ptr, options->keep_alive_interval);
```

## 消息体
1. 构造Client Identifier，并写入。
```
mqtt_write_utf8_string(&ptr, options->client_id);
```
2. 根据Connect Flags相应位判断是否存在User Name和Password字段，如果有则构造并写入。此处实现时，由于默认验证方式为sha1算法加密，所以Password为按照字符串形式写入，v3.1.1文档中Password为Binary Data。
```
    int username_len = strlen(options->client_id) + \
                       strlen(QCLOUD_IOT_DEVICE_SDK_APPID) + \
                       MAX_CONN_ID_LEN + cur_timesec_len + 4;
    options->username = (char*)HAL_Malloc(username_len);
    get_next_conn_id(options->conn_id);
    HAL_Snprintf(options->username, username_len, "%s;%s;%s;%ld", \
                 options->client_id, QCLOUD_IOT_DEVICE_SDK_APPID, options->conn_id, cur_timesec);

#if defined(AUTH_WITH_NOTLS) && defined(AUTH_MODE_KEY)
    if (options->device_secret != NULL && options->username != NULL) {
    	 char sign[41]   = {0};
    	 utils_hmac_sha1(options->username, strlen(options->username), \
                         sign, options->device_secret, options->device_secret_len);
    	 options->password = (char*) HAL_Malloc (51);
    	 if (options->password == NULL) IOT_FUNC_EXIT_RC(QCLOUD_ERR_INVAL);
		 HAL_Snprintf(options->password, 51, "%s;hmacsha1", sign);
     }
#endif

    if ((flags & MQTT_CONNECT_FLAG_USERNAME) && options->username != NULL) {
        mqtt_write_utf8_string(&ptr, options->username);
        HAL_Free(options->username);
    }

    if ((flags & MQTT_CONNECT_FLAG_PASSWORD) && options->password != NULL) {
    	mqtt_write_utf8_string(&ptr, options->password);
    	HAL_Free(options->password);
    }
```


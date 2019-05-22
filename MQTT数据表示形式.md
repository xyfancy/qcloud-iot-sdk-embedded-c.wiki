## Bits

Bits in a byte are labelled 7 to 0. Bit number 7 is the most significant bit, the least significant bit is assigned bit number 0.

## Two Byte Integer

16位无符号整数，大端存储。

## Four Byte Integer

32位无符号整数，大端存储

## UTF-8 Encoded String

符合UTF-8标准，不包含U+0000，U+D800-U+DFFF等，详情参考v5.0文档，主要在MQTT控制包的属性字段中被使用。

## Variable Byte Integer

Variable Byte Integer包含1到4个字节，每个字节加到0x7F向高字节进一，并且后续按照0x80~0xFF循环实现128进制，这样程序检测最高位为1时表明该字节并不是最后一个字节。比如129对应为0x81 0x01，检测到0x80中最高位为1，则后一个字节仍然属于剩余长度，最多不超过4个字节。

## Binary Data

开始两个字节用Two Byte Integer表示字节个数，后面跟着相应个数的字节，总长度限制为0~65535。

## UTF-8 String Pair

2个UTF-8字符串对，前面表示名字，后面表示值，均符合MQTT中对于UTF-8编码的要求。







## LWC 协议报文定义

### 版本

| 版本号 | 内容     | 日期       |         |
| ------ | -------- | ---------- | ------- |
| 01     | 结构定义 | 2020-12-30 | gaochun |
|        |          |            |         |
|        |          |            |         |

------

### 请求报文结构

`[数据包长度 4字节 | 协议版本号 2字节 | 客户端deviceid 32字节 | 数据hash 32字节] + [命令类型 1字节 | 请求数据 n字节] + [crc32]`

### 响应报文结构

`[数据包长度 4字节 | 协议版本号 2字节 | 请求数据hash ] + [命令类型 1字节 | 响应数据 n字节] + [crc32]`

### 报文内容

#### 1.获取UTXO

a.命令类型：*0x11*

b.请求数据

| 名称    | 描述                                   | Bytes |
| ------- | -------------------------------------- | ----- |
| nonce   | 非重复事务 ID ,由 LWC 分配非 0 唯一 ID | 4     |
| address | lwc钱包地址，0x01 + publickey          | 33    |
| forkid  | 订阅的分支id                           | 32    |

c.响应数据

| 名称       | 描述                     | Bytes |
| ---------- | ------------------------ | ----- |
| nonce      | 对应请求中的nonce        | 4     |
| error      | 错误码                   | 1     |
| blockhash  | 当前分支最后块hash       | 32    |
| blockhight | 当前分支最后区块高度     | 4     |
| blocktime  | 当前分支的最后区块时间戳 | 4     |
| utxo num   | utxo数量                 | 2     |
| utxo list  | utxo列表                 | n     |

d.UTXO相关结构和数据定义

| 名称        | 描述                                         | Bytes    |
| ----------- | -------------------------------------------- | -------- |
| txid        | 所属交易的hash值                             | 32       |
| out         | 对应UTXO的输出序号                           | 1        |
| blockheight | UTXO所处区块高度（0xFFFFFFFF表示在txpool中） | 4        |
| type        | 所属的tx类型                                 | 2        |
| amount      | UTXO的数值                                   | 8        |
| sender      | 发送tx的地址                                 | 33       |
| lockuntil   | UTXO的冻结高度                               | 4        |
| datasize    | tx data的长度                                | 2        |
| data        | tx data binary                               | datasize |


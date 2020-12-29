# 1 Overview
The general security hardware is a hardware signing and encrypting module for IoT applications developed by the BigBangCore blockchain team. It provides cilents with saving, encryption, decryption, and confidence-sharing solutions. This document recounts the hardware access interface and method of access of the BBC blockchain security module.

# 2 Communication Message
### 2.1 Request message(host->module)
Content of Message: [Total length of data pack(4byte uint32) | Request sequence number(4byte uint32) |Interface identifier(1byte uint8) |  Length of interface parameters(4byte uint32) | parameter sequence(0~nbyte) ]

`Explanation: “total length of data pack” covers the 4 bytes of the term itself; “length of interface parameters” does not cover the term’s own 4 bytes, and if there is no “parameter sequence”, then “length of interface parameters” is 0.`

### 2.2 Response Header Field(Module->Host)
Content of Message: [Total length of data pack(4byte uint32) | Response sequence number(4byte uint32) | Response status code(2byte uint16) | Interface identifier(1byte uint8) | Interface return value length(4byte uint32) | Return sequence(0~nbyte)]

`Explanation: “Total length of data pack” covers the 4 bytes of the term itself; “response sequence number” is equal to the “request sequence” in the corresponding request message; “interface return value length” does not cover the 4 bytes of the term itself. If there is no “return sequence”, then “interface return value length” is 0`

### 2.3 Response Status Code Meaning
2.3.1  If status code is 0x9000, request is being correctly responded;

2.3.2 If status code is larger than 0x9000, the system is malfunctioning;

2.3.3 If status code is less than 0x9000, it means request has already been processed and a corresponding processing status is returned. The status is relevant to certain request interface. Read the text below for more information about specific interfaces.

| Response Status Code | Corresponding Decimal | Implication            |
| ---------- | ---------- | -------------------- |
| 0x9000     | 36864      | Request correctly processed      |
| 0x9001     | 36965      | System occupied      |
| 0x9002     | 36866      | Invalid pack             |
| 0x9003     | 36867      | Pack command word of the location       |
| 0x9004     | 36868      | Incorrect pack length       |
| 0x9005     | 36869      | Invalid sequence number         |
| 0x9006     | 36870      | Verification failed    |
| 0x9007     | 36871      | Hardware failure   |
| 0x9008     | 36872      | illegal operation    |
|            |            |                      |
| 0x9045     | 36933      | Device not logged-in, service refused|
|            |            |                      |
| 0x9056     | 36950      |Incorrect parameter length   |
| 0x9057     | 36951      |Security Storage Error |


# 3 Interface List


| Sequence number | Interface Name      | Interface Identifier | Explanation                                   |Version support    |
| ---- | ---------------------------- | -------- | ---------------------------------------------- | ------------ |
|      | *Module-managing interface*               |          |                                                |              |
| 1    | get_about                    | 0x01     | Acquire information of module             | 0.1.0-Latest |
| 2    | device_status                | 0x02     | Check status of module                    | 0.2.0-Latest |
| 3    | set_pincode                  | 0x03     | Set(create or modify) key to hardware      | 0.2.0-Latest |
| 4    | access_by_pincode            | 0x04     | Verification for accessing hardware module    | 0.2.0-Latest |
| 5    | wirte_keypair                | 0x05     | Write private key                           | 0.2.0-Latest |
| 6    | erase_keypair                | 0x06     | Erase private key(re-verification of pincode needed)  | 0.2.0-Latest |
| 7    | write_secret                 | 0x07     | Write secret data                       | 0.2.0-Latest |
| 8    | erase_secret                 | 0x08     | Erase secret(verification of pincode needed)   | 0.2.0-Latest |
| 9    | read_secret                  | 0x09     | Read secret data                     | 0.2.0-Latest |
| 10   | get_id                       | 0x0a     | Acquire device id                   | 0.2.0-Latest |
| 11   | reset_device                 | 0x0b     | Reset device(verification needed)      | 0.2.0-Latest |
| --   | --                           | --       | --                                             | --           |
|      | *Wallet  operation interface*               |          |                                                |              |
| 1    | get_wallet_ed25519_pk        | 0x23     |Acquire public key for wallet of a certain sequence number      | 0.1.0-Latest |
| 2    | get_wallet_curve25519_pk     | 0x24     | Acquire curve2551 public key for wallet of a certain sequence number       | 0.1.0-Latest |
| 3    | get_wallet_curve25519_sk     | 0x25     | Acquire curve2551 private key for wallet of a certain sequence number  | 0.1.0-Latest |
| 4    | get_wallet_address           | 0x26     | Acquire address of wallet of a certain sequence number  | 0.1.0-Latest |
| --   | --                           | --       | --                                             | --           |
|      | *Transaction operation interface*               |          |                                                |              |
| 1    | wirte_keypair_v2             | 0x44     | keypair Write keypair of different coins    | --           |
| 2    | sign_transaction             | 0x45     | Sign on BBC original transaction sent from outside  | 0.1.0-Latest |
| 3    | sign_transaction_v2          | 0x46     | Support signing for multiple coins    | --           |
| --   | --                           | --       | --                                             | --           |
|      | *Encryption operation interface*               |          |                                                |              |
| 1    | crypto_box_beforenm          | 0x63     | Produce shared key compatible with wallet of certain sequence numbers and libsoudium | 0.1.0-Latest |
| 2    | crypto_curve25519_scalarmult | 0x64     |Create curve25519 shared key for wallet of a certain sequence number    | 0.1.0-Latest |
| --   | --                           | --       | --                                             | --           |
|      | *LWS protocol operation interface*            |          |                                                |              |
| 1    | lws_request_signature        | 0x80     | signing of every LWS request           | 0.1.0-Latest |
| 2    | lws_nonce                    | 0x81     | Acquire nonce                                | --           |
| 3    | lws_hash_blake2b             | 0x82     | blake2b hash                                   | --           |
| 4    | lws_sign_ed25519             | 0x83     | ed25519 sign                                   | --           |



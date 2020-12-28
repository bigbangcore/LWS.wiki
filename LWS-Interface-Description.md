# Interface Description
## 1.General Information
LWS (Light wallet service) is an extendable light wallet service platform. As the inter-service of the BigBang core network and IOT devices, it provides a network connection for IOT devices that runs LWC and thereafter achieves synchronization of the devices’ transaction data and transaction delivery. 

The IOT device network, in terms of its application, is characterized by low bandwidth, high concurrence, etc. It is quite demanding with regard to response delay and power consumption. Traditional internet technology prioritizes improvement in stability, safety and human-machine interaction experience, but in the case of IOT application excessive bandwidth is occupied. Additionally, it cannot support the multitude of devices connected and simultaneously achieve high concurrence and low network delay. 

For IOT applications, at the moment a variety of IOT network protocols, including MQTT, COAP, AMQP and DDS, are supported by many IOT enterprises. Network service providers such as Amazon, IBM, Alibaba Cloud, Tencent Cloud are starting their data access service on IOT devices, offering MQTT and COAP protocols for IOT devices’ access, verification and resource management, as well as TLS security protocol to guarantee link data security.
MQTT is the underlying transport protocol for the communication between LWS and IOT devices. This document is a description of MQTT’s transport requirements and application-layer protocol specifications.
## 2.Network Structure 
![](https://raw.githubusercontent.com/wiki/bigbangcore/LWS/image/lws-net.png)
## 3. Communication Protocol
Conform to MQTT v3.1.1 protocol specifications as follows:

1.QoS is set to QoS0 in Service Request; other commands are set to QoS1 with the maximum times of retransmission as 3.

2. Length of message is within 500B.

3. LWS, LWC agree MQTT’s topic format as follows:

{$LWS-ID}/lwc/{$FUNCTION}

{$LWC-ID}/lwc/{$FUNCTION}

4.The numerical variable in Payload is stored as little endian.
## 4. Protocol Message Structure
### 1. Service Request/Reply
* Service Request
> Topic: {$LWS-ID}/lws/ServiceReq

> Way of calling: LWC→LWS

> Description: Service Request after LWC is online

Payload：

**（此处差个表格）**

* Service Reply
> Topic: {$LWC-ID}/lwc/ServiceReply

> Way of calling: LWS→LWC

> Description: LWS’s reply to Service Request

Payload：

**（此处差个表格）**

### 2. Sync Request
> Topic: {$LWS-ID}/lws/SyncReq

> Way of calling: LWC→LWS

> Description: LWC’s request to synchronize UTXO list

Payload：

**（此处差个表格）**

Sync Reply

> Topic: {$LWC-ID}/lwc/SyncReply

> Way of calling: LWS→LWC

> Description: LWS’s reply to Sync Request

Payload：

**（此处差个表格）**

### 3. SendTx Request

* SendTx Request

> Topic: {$LWS-ID}/lws/SendTxReq

> Way of calling: :LWC→LWS

> Description: LWC sends Tx request

Payload：

**（此处差个表格）**

* SendTx Reply

> Topic: {$LWC-ID}/lwc/SendTxReply

> Way of calling: LWS→LWC

> Description: LWS’s reply to SendTx Request

Payload：

**（此处差个表格）**








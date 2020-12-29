# Brief Introduction
Light wallet service （a.k.a. LWS） is a bridge set up between the mainnet of the BigBang Core public blockchain and the data acquisition sensor. The BigBang Core‘s core wallet block and transaction data are instantly updated and cached in LWS’s built-in high-speed-memory database and local database. Based on those data, it will calculate the latest UTXO set of public key addresses corresponding to keys held by different end devices and will publish this information to Amazon cloud through the mqtt connection with AWS IoT Core. the message broker forwards it to the device that has subscribed to the information. Correspondingly, according to these UTXO lists related to themselves, the end devices will package that information into transactions after acquiring monitored and collected data and publish it on Amazon’s IoT Core through mqtt. The latter’s message broker makes transaction-themed LWS pushes to devices that have subscribed. The LWS will verify these transactions, Once verified successfully, it will pass on these transactions to BigBang Core’s core wallet through Socket API. The receiver will broadcast these transactions to BigBang Core through the P2P network after receiving it. The producer collects these transactions and finally completes the operation of its packaging block on the chain.

**White Paper：**[https://www.bigbangcore.com/whitepaper/BigBang_Technical_WhitePaper_EN.pdf](https://www.bigbangcore.com/whitepaper/BigBang_Technical_WhitePaper_EN.pdf)

## More Doc：
* **[LWS Interface Description](https://github.com/bigbangcore/LWS/wiki/LWS-Interface-Description)**

* **[LWS Deployment Document](https://github.com/bigbangcore/LWS/wiki/LWS-Deployment-Document)**

* **[LWS webApi Document](https://github.com/bigbangcore/LWS/wiki/LWS-webApi-Document)**

* **[SDK access of LWS Linux system](https://github.com/bigbangcore/LWS/wiki/SDK-access-of-LWS-Linux-system)**

* **[LWC Security Hardwaer Operation Interface](https://github.com/bigbangcore/LWS/wiki/LWC-Security-Hardwaer-Operation-Interface)**

* **[SDK access of bare LWC system(MCU)](https://github.com/bigbangcore/LWS/wiki/SDK-access-of-bare-LWC-system(MCU))**

* **[LWC Hardware interface diagram](https://github.com/bigbangcore/LWS/wiki/LWC-Hardware-interface-diagram)**






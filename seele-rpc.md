# seele-rpc
JSON is a lightweight data exchange format. It can represent numbers, strings, ordered value sequences and key-value pairs.

JSON-RPC is a stateless, lightweight Remote Procedure Call (RPC) protocol. It defines several data structures and the relevant rules to handle them. JSON-RPC is transmission-agnostic, because it can be used in situations like process, socket, HTTP, or different message transmission environments. It uses JSON(RFC 4627) as the data format.

## JSON-RPC Support
| Type | Supported? |
|-------|:------------:|
| JSON-RPC 1.0 | &#x2713; |
| JSON-RPC 2.0 | &#x2713; |
| Batch Requests | &#x2713; |
| HTTP | &#x2713; |
| WS | &#x2713; |

## JSON-RPC Port
Default port:

| Client | Type | Address |
|-------|-------|:------------|
| Go | jsonrpc-2.0 |http://localhost:8027 |
| Go | http |http://localhost:8037 |
| Go | websocket |http://localhost:8047 |

## JSON-RPC List
Currently, there are several RPCs with different namespaces：
- `seele`:node data manipulation and procurement / acquisition
- `txpool`:transaction pool management
- `download`:block synchronization processing
- `network`:connection management
- `miner`:miner manipulation
- `debug`:node debugging

## JSON-RPC Contents
- [Base API](#seele)
  - [GetInfo](#getinfo)
  - [GetBalance](#getbalance)
  - [AddTx](#addtx)
  - [GetAccountNonce](#getaccountnonce)
  - [GetBlockHeight](#getblockheight)
  - [GetBlock](#getblock)
  - [Call](#call)
  - [GetLogs](#getlogs)
- [txpool](#txpool)
  - [GetBlockTransactionCount](#getblocktransactioncount)
  - [GetTransactionByBlockIndex](#gettransactionbyblockindex)
  - [GetTransactionByHash](#gettransactionbyhash)
  - [GetReceiptByTxHash](#getreceiptbytxhash)
  - [GetDebtByHash](#getdebtbyhash)
- [network](#network)
  - [GetPeersInfo](#getpeersinfo)
  - [GetPeerCount](#getpeercount)
  - [GetNetworkVersion](#getnetworkversion)
  - [GetProtocolVersion](#getprotocolversion)
  - [GetNetworkID](#getnetworkid)
- [miner](#miner)
  - [Start](#start)
  - [Stop](#stop)
  - [Status](#status)
  - [GetCoinbase](#getcoinbase)
  - [SetThreads](#setthreads)
  - [SetCoinbase](#setcoinbase)
  - [GetEngineInfo](#getengineinfo)
- [debug](#debug)
  - [PrintBlock](#printblock) 
  - [GetTxPoolContent](#gettxpoolcontent)
  - [GetTxPoolTxCount](#gettxpooltxcount)
  - [GetPendingTransactions](#getpendingtransactions)
  - [GetPendingDebts](#getpendingdebts)
  - [dumpHeap](#dumpheap)

### seele
RPC collection provided for public for blockchain node and transaction manipulation.

***

#### GetInfo
This method returns information such as basic account address and current block height of the miner.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"seele_getInfo","params":[],"id":2}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")

##### Returns

- `Coinbase`:`string` - node address
- `CurrentBlockHeight`:`uint64` - current block height
- `HeaderHash`:`string` - block hash
- `MinerStatus`:`string` - miner status
- `Shard`:`uint64` - shard number

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele_getInfo","params":[],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "Coinbase": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
        "CurrentBlockHeight": 1722,
        "HeaderHash": "0x000001fa4cb11751fea2d4f7f9356303d44d2a02f37c3e62e657ffe29e5cb5fe",
        "Shard": 1,
        "MinerStatus": "Running"
    }
}
```
***

#### GetBalance

This method returns the account balance. If the account flag is null, the node address balance is returned.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"seele_getBalance","params":[string],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `account`:`string` - wallet address

##### Returns

- `Account`:`string` - account
- `Balance`:`big.Int` - account balance

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele_getBalance","params":["0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21"],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "Account": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
        "Balance": 265499990000
    }
}
```
***

#### AddTx

This method submits a transaction to the node.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"seele_addTx","params":[types.Transaction],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `from`:`types.Transaction.Data.From` - transaction 'from' address
- `to`:`types.Transaction.Data.To` - transaction 'to' address
- `amount`:`types.Transaction.Data.Amount` - transaction amount
- `fee`:`types.Transaction.Data.Fee` - transaction fee
- `payload`:`types.Transaction.Data.Payload` - transaction payload
- `nonce`:`types.Transaction.Data.AccountNonce` - transaction nonce


##### Returns

- `Hash`:`string` - transaction hash
- `From`:`types.Transaction.Data.From` - transaction 'from' address
- `To`:`types.Transaction.Data.To` - transaction 'to' address
- `Amount`:`types.Transaction.Data.Amount` - transaction amount
- `AccountNonce`:`types.Transaction.Data.AccountNonce` - transaction nonce
- `Fee`:`types.Transaction.Data.Fee` - transaction fee
- `Timestamp`:`int` - Time stamp
- `Payload`:`types.Transaction.Data.Payload` - transaction payload
- `Sig`:`string` - transaction signature

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele_addTx","params":[{"Data":{"From":"0x0a57a2714e193b7ac50475ce625f2dcfb483d741","To":"0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21","Amount":0,"AccountNonce":0,"Fee":0}}],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": true
}
```
***

#### GetAccountNonce

This method is used to obtain the nonce of the address.

| Type | Template|
|-------|-------|
| Console | `client.exe getnonce -a <rpc address> --account 0x<public address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele_getAccountNonce","params":[string],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `account`:`string` - wallet address

##### Returns

- `result`:`uint64` - nonce

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele_getAccountNonce","params":["0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21"],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": 3
}
```
***

#### GetBlockHeight

This method is used to obtain the height of the blockchain.

| Type | Template|
|-------|-------|
| Console | `client.exe getblockheight -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele_getBlockHeight","params":[string],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")

##### Returns

- `result`:`uint64` - nonce

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele_getBlockHeight","params":[],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": 1928
}
```
***

#### GetBlock

This method is used to obtain the block content based on block height or block hash.

| Type | Template|
|-------|-------|
| Console | `client.exe getblock --height -1 -f=true -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele_getBlock","params":[GetBlockByHeightRequest],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `hash`:`string` - block hash
- `height`:`string` - block height
- `fulltx, f`:`boll` - whether to include detailed transaction information 

##### Returns

- `debts`:`array` - debts in block
- `hash`:`string` - block hash
- `header`:`json` - block header
- `CreateTimestamp`:`uint64` - create timestamp
- `Creator`:`string` - creator address
- `DebtHash`:`string` - debts hash
- `Difficulty`:`big.Int` - block difficulty
- `ExtraData`:`string` - extra data
- `Height`:`unit64` - block height
- `Nonce`:`unit64` - block nonce
- `PreviousBlockHash`:`string` - previous block hash
- `ReceiptHash`:`string` - Receipts hash
- `stateHash`:`string` - state tree hash
- `TxDebtHash`:`string` - debts hash
- `TxHash`:`string` - tx hash
- `totalDifficulty`:`big.Int` - total difficulty
- `transactions`:`array` - transaction array
- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `fee`:`Int` - transaction fee
- `from`:`string` - transaction provider
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`big.Int` - timestamp
- `to`:`string` - transaction receiver
- `txDebts`:`array` - transaction debts

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele_getBlock","params":["",4202,true],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "debts": [],
        "hash": "0x0000015592fab87d6efa10e63d7722f6f359d90a1aff9e70930b291931c34922",
        "header": {
            "PreviousBlockHash": "0x0000020ee7950b6e3e2fcc15f2dc7ef635ea612085be2cd973029aeadfc5af8a",
            "Creator": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
            "StateHash": "0xdd0b0fc6605bbb2e76b8c22ccd466ea5eaa1a80e4860fbdf971be58ded3d782b",
            "TxHash": "0x52513b3993d3298127b16ee381a57a2b51a32c12646086b8e4b9b1138ba8a9b6",
            "ReceiptHash": "0x45a6b67de4024b067bc66f6138922adaf41478942f41be8f7fd9dd14662f9c5e",
            "TxDebtHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
            "DebtHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
            "Difficulty": 6429832,
            "Height": 4202,
            "CreateTimestamp": 1538112850,
            "Nonce": 3672263190368380473,
            "ExtraData": ""
        },
        "totalDifficulty": 28094691864,
        "transactions": [
            {
                "accountNonce": 0,
                "amount": 150000000,
                "fee": 0,
                "from": "0x0000000000000000000000000000000000000000",
                "hash": "0x81352b31ae84c8ede456013b8bb62718ca9a6623a7ceb9bfba8ca140b8ca144c",
                "payload": "",
                "timestamp": 1538112850,
                "to": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21"
            },
            {
                "accountNonce": 3,
                "amount": 10000,
                "fee": 1,
                "from": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
                "hash": "0xbd2ca4f9869c714e589ad6a3b16731c8cb066de40d0e27e220cc1e014577baff",
                "payload": "",
                "timestamp": 0,
                "to": "0x16fba5fcb9bc4ee7c3b7fed667e41c9a0248da71"
            }
        ],
        "txDebts": []
    }
}
```
***

#### Call

This method is used to execute a given transaction on a statedb of a given block height. It does not affect the statedb or blockchain and is useful for executing and retrieving values. However, the height currently does not support optional and will remove the from parameter in the next version or more.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"seele_call ","params":[CallRequest],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `Height`:`int64` - block height (default: -1)
- `payload`:`string` - transaction payload info
- `to`:`string` - to address

##### Returns

- `contract`:`string` - contract address
- `failed`:`bool` - contract executes successfully or not
- `poststate`:`string` - state trie root hash after transaction execution
- `result`:`string` - transaction result
- `totalFee`:`int64` - transaction fee
- `txhash`:`string` - transaction hash
- `usedGas`:`int64` - transaction gas


##### Example
When using the example below, the contract must be deployed first. The solidity code file:
```solidity
pragma solidity ^0.4.0;

contract SimpleStorage {
    uint storedData=23;

    function set(uint x) {
        storedData=x;
    }
    
    function get() constant returns(uint) {
        return storedData;
    }
}
```
As you can see, the example is testing the get function.
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele_call","params":["0x9df8ed11ea024183bd584480e80952c9b04e0122","0x6d4ce63c",-1],"id":1}' localhost:8037

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "contract": "0x",
        "failed": false,
        "poststate": "0xb724c37fd2047d26c7e22da0f43d8c520aa15d9fc9358872583eb4a11b9c6787",
        "result": "0x0000000000000000000000000000000000000000000000000000000000000005",
        "totalFee": 101,
        "txhash": "0xefaa679d7b6bbbf2b56b198f45156a82a737a352cb1d42f2f5357ed3a4f91a16",
        "usedGas": 424
    }
}
```
***

#### GetLogs

This method gets the event logs by block height, the contract address, and the event name.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"seele.GetLogs ","params":[GetLogsRequest],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `height`:`int64` - block height (default: -1)
- `contract`:`string` - contract code in hex
- `topic`:`string` - topic

##### Returns

- `response`:`GetLogsResponse` - response parameter struct
- `Txhash`:`string` - transaction hash
- `LogIndex`:`uint` - log index in receipt's logs 
- `Log`:`string` - log json

##### Example
When using the example below, the contract must be deployed first. The solidity code file:
```solidity
pragma solidity ^0.4.0;

contract simple_storage_1 {
    uint storedData=23;
    
    event getLog(address addr, string message);
    event getLog1(string message);
    event getLog2(string message);

    function set(uint x) public{
        getLog1("set getLog1");
        getLog2("set getLog2");
        storedData=x;
    }
    
    function get() constant public returns(uint) {
        getLog(msg.sender, "get getLog");
        getLog1("get getLog1");
        set(16);
        return storedData;
    }
}
```
As you can see, this example is testing the get function. In this situation, the height is the block height of the block containing the get transaction.
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele.GetLogs","params":[{"Height":299, "ContractAddress":"0x40bdd5ab58a26cf761607684bd0230b1ea8200f2","Topics":"0x978acaf30839c63aff19afed19ff8f3a430103773a67e3890aa1639af9a71bc4"}],"id":1}' 127.0.0.1:8037


// Result
{"jsonrpc":"2.0","id":1,"result":[{"Txhash":"0x2a06accc3739845451d50c74bc28a66c6152e9e536e263c3549a404abe8259fc","LogIndex":0,"Log":{"address":"0x40bdd5ab58a26cf761607684bd0230b1ea8200f2","topics":["0x978acaf30839c63aff19afed19ff8f3a430103773a67e3890aa1639af9a71bc4"],"data":"AAAAAAAAAAAAAAAACleicU4ZO3rFBHXOYl8tz7SD10EAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAKZ2V0IGdldExvZwAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=","blockNumber":299,"transactionIndex":1}}]}

```
***

### txpool
RPC collection provided for internal use for transaction pool inquiry manipulation.
***

#### GetBlockTransactionCount

This method is used to obtain the number of transactions in the transaction pool based on block height or hash.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"txpool_getBlockTransactionCount","params":[int64],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `hash`:`string` - hash value in hex
- `height`:`int64` - block height (default: -1)

##### Returns

- `result`:`int` - number of transaction

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool_getBlockTransactionCount","params":["0x0000015592fab87d6efa10e63d7722f6f359d90a1aff9e70930b291931c34922",-1],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": 2
}
```
***

#### GetTransactionByBlockIndex

This method is used to obtain the transaction content based on block height and transaction index.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"txpool_getTransactionByBlockIndex","params":[GetTxByBlockHeightAndIndexRequest],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `hash`:`string` - block height
- `height`:`int` - block height (default: -1)
- `index`:`int` - transaction index, start with 0 (default: 0)

##### Returns

- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `fee`:`Int` - transaction fee
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`string` - transaction timestamp

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool_getTransactionByBlockIndex","params":["0x0000015592fab87d6efa10e63d7722f6f359d90a1aff9e70930b291931c34922", -1, 1],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "accountNonce": 3,
        "amount": 10000,
        "fee": 1,
        "from": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
        "hash": "0xbd2ca4f9869c714e589ad6a3b16731c8cb066de40d0e27e220cc1e014577baff",
        "payload": "",
        "timestamp": 0,
        "to": "0x16fba5fcb9bc4ee7c3b7fed667e41c9a0248da71"
    }
}
```
***

#### GetTransactionByHash
This method returns tx information by hash.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"txpool_getTransactionByHash","params":[hash],"id":1}` |

##### Parameters

- `hash`:`string` - hash value in hex
- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")

##### Returns

- `blockHash`:`string` - block hash
- `blockHeight`:`int` - block height
- `status`:`string` - transaction status
- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `fee`:`Int` - transaction fee
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`int64` - transaction timestamp
- `txIndex`:`int` - transaction index in block

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool_getTransactionByHash","params":[0xbd2ca4f9869c714e589ad6a3b16731c8cb066de40d0e27e220cc1e014577baff],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "blockHash": "0x0000015592fab87d6efa10e63d7722f6f359d90a1aff9e70930b291931c34922",
        "blockHeight": 4202,
        "status": "block",
        "transaction": {
            "accountNonce": 3,
            "amount": 10000,
            "fee": 1,
            "from": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
            "hash": "0xbd2ca4f9869c714e589ad6a3b16731c8cb066de40d0e27e220cc1e014577baff",
            "payload": "",
            "timestamp": 0,
            "to": "0x16fba5fcb9bc4ee7c3b7fed667e41c9a0248da71"
        },
        "txIndex": 1
    }
}
```
***

#### GetReceiptByTxHash
This method is used to obtain the receipt contents based on transaction hash.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"txpool_getReceiptByTxHash","params":[string],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `hash`:`string` - hash value in hex

##### Returns

- `contract`:`string` - contract address
- `failed`:`bool` - transaction executes successfully or not
- `poststate`:`string` - state trie root hash after transaction execution
- `result`:`string` - transaction result
- `totalFee`:`int` - transaction fee
- `txhash`:`string` - transaction hash
- `usedGas`:`int` - transaction gas



##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool_getReceiptByTxHash","params":["0xbd2ca4f9869c714e589ad6a3b16731c8cb066de40d0e27e220cc1e014577baff"],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "contract": "0x",
        "failed": false,
        "poststate": "0xdd0b0fc6605bbb2e76b8c22ccd466ea5eaa1a80e4860fbdf971be58ded3d782b",
        "result": "0x",
        "totalFee": 1,
        "txhash": "0xbd2ca4f9869c714e589ad6a3b16731c8cb066de40d0e27e220cc1e014577baff",
        "usedGas": 0
    }
}
```
***

#### GetDebtByHash
This method is used to obtain the receipt contents based on transaction hash.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"txpool_getDebtByHash","params":[string],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `hash`:`string` - hash value in hex

##### Returns



##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool_getDebtByHash","params":[],"id":1}' url

// Result

```
***

### network
RPC collection provided for internal inquiry of network node information.

***

#### GetPeersInfo

This method returns the information of peer nodes.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"network_getPeersInfo","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `id`:`string` - node ID
- `caps`:`array` - peer node protocol and version array
- `network`:`struct` - network access address collection
- `localAddress`:`string` - local address
- `remoteAddress`:`string` - remote address
- `protocols`:`mao` - node collection, key is the node name
- `version`:`struct` - node protocal
- `difficulty`:`struct` - node difficulty
- `head`:`struct` - current block hash of the node 

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"network_getPeersInfo","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": [
              	{
              		"caps": [
              			"lightSeele/1",
              			"seele/1"
              		],
              		"id": "0x0ea2a45ab5a909c309439b0e004c61b7b2a3e831",
              		"network": {
              			"localAddress": "127.0.0.1:55239",
              			"remoteAddress": "127.0.0.1:8058"
              		},
              		"protocols": {
              			"lightSeele": "handshake",
              			"seele": "handshake"
              		},
              		"shard": 2
              	}
              ]
}
```
***

#### GetPeerCount

This method returns the number of peer nodes.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"network_getPeerCount","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`int` - Peer note quantity

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"network_getPeerCount","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": 1
}
```
***

#### GetNetworkVersion

This method returns the network version.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"network_getNetVersion","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - version number

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"network_getNetVersion","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": 1.0
}
```
***

#### GetProtocolVersion

This method returns the protocol version.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"network_getProtocolVersion","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - version number

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"network_getProtocolVersion","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": 1
}
```
***

#### GetNetworkID

This method returns the network id.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"network_getNetworkID","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`string` - network id

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"network_getNetworkID","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": seele
}
```
***

### miner
RPC collection provided for internal inquiry of miner information.
***

#### Start

This method starts the miner with an input number of threads.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"miner_start","params":[int],"id":2}` |

##### Parameters

- `threads`:`int` - number of threads

##### Returns

none

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner_start","params":[2],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": true
}
```
***

#### Stop

This method stops the miner.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"miner_stop","params":[],"id":2}` |

##### Parameters

none

##### Returns

none

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner_stop","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": true
}
```
***

#### Status

This method returns the miner's status.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"miner_status","params":[],"id":2}` |

##### Parameters

none

##### Returns

none

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner_status","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": running
}
```
***

#### GetCoinbase

This method is used to obtain the coinbase of miner consensus.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"miner_getCoinbase","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`string` - coinbase

##### Example
```js
curl -X POST --data '{"jsonrpc":"2.0","method":"miner.GetCoinbase","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21"
}
```

#### SetThreads

This method is used to set the threads of miner consensus.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"miner_setThreads","params":[],"id":2}` |

##### Parameters

- `threads`:`int` - miner threads (default: 0)

##### Returns

- `result`:`int` - threads

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner_setThreads","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": true
}
```
***

#### SetCoinbase

This method is used to set the coinbase

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"miner_setCoinbase","params":["string"],"id":2}` |

##### Parameters

- `coinbase`:`string` coinbase of the miner

##### Returns

- none

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner_setcoinbase","params":["0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21"],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": true
}
```
***

#### GetEngineInfo

This method returns engine information of miner

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"miner_getEngineInfo","params":[],"id":2}` |

##### Parameters

- `address, a`:`string` address for client to request (default: "127.0.0.1:8027")

##### Returns

- none

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner_getEngineInfo","params":[],"id":2}' url

// Result
{
	"hashrate": 495812.2433994204,
	"threads": 1
}
```
***

### debug
RPC collection provided for internal debugging.
***

#### GetTxPoolContent

This method is used to obtain the transaction pool content.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"debug_getTxPoolContent","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`string` - transaction timestamp
- `fee`:`int` - transaction fee

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug_getTxPoolContent","params":[],"id":2}' url

// Result
{
    "jsonrpc":"2.0",
    "id":2,
    "result":{
        "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21": [
        		{
        			"accountNonce": 4,
        			"amount": 10000,
        			"fee": 1,
        			"from": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
        			"hash": "0x1d9579c07e8cbcab36efdd810d2ebd27585c1b79eb379afde5e077c22ad46e44",
        			"payload": "",
        			"timestamp": 0,
        			"to": "0x16fba5fcb9bc4ee7c3b7fed667e41c9a0248da71"
        		}
        	]
        ]
    }
}
```
***

#### GetTxPoolTxCount

This method is used to obtain the number of transactions in the transaction pool.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"debug_getTxPoolTxCount","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - number of transactions

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug_getTxPoolTxCount","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": 1
}
```
***

#### GetPendingTransactions

This method is used to obtain pending transactions in the transaction pool.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"debug_getPendingTransactions","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`string` - transaction timestamp
- `fee`:`int` - transaction fee

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug_getPendingTransactions","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": [
              	{
              		"accountNonce": 6,
              		"amount": 10000,
              		"fee": 1,
              		"from": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
              		"hash": "0x4ad5843af174d32e31b54ef81ddcbfeec43f4eb5d01885dfe9828f9ce907fb80",
              		"payload": "",
              		"timestamp": 0,
              		"to": "0x16fba5fcb9bc4ee7c3b7fed667e41c9a0248da71"
              	}
              ]
}
```
***

#### GetPendingDebts

This method is used to obtain pending transactions in the transaction pool.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"debug_getPendingDebts","params":[],"id":2}` |

##### Parameters

none

##### Returns



##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug_getPendingDebts","params":[],"id":2}' url

// Result

```
***

#### dumpHeap

This method dump heap for profiling and returns the file path.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"debug_dumpHeap","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`string` file path

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug_dumpHeap","params":[],"id":2}' url

// Result
{
    "jsonrpc":"2.0",
    "id":2,
    "result":"C:\Users\dell-2\.seele\heap.dump"
}
```
***

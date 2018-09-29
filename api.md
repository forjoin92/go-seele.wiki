# JSON RPC API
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

## JSON-RPC Example
Currently three measures are supported for access: directly calling methods in Go, client access, and HTTP access.

- Client call
```bash
//On Windows:
.\client.exe getinfo -a 127.0.0.1:8027

//On Linux & Mac:
./client getinfo -a 127.0.0.1:8027
```
- RPC call
```bash
curl -X POST --data '{"jsonrpc":"2.0","method":"seele.GetInfo","params":[],"id":1}' localhost:8037
```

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
  - [SaveKey](#savekey)
  - [GetAccountShardNum](#getaccountshardnum)
  - [Call](#call)
  - [GetLogs](#getlogs)
- [txpool](#txpool)
  - [GetBlockTransactionCount](#getblocktransactioncount)
  - [GetTransactionByBlockIndex](#gettransactionbyblockindex)
  - [GetTransactionByHash](#gettransactionbyhash)
  - [GetPendingTransactions](#getpendingtransactions)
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
  - [Key](#key)
  - [Sign](#sign)

### seele
RPC collection provided for public for blockchain node and transaction manipulation.

***

#### GetInfo
This method returns information such as basic account address and current block height of the miner.

| Type | Template|
|-------|-------|
| Console | `client.exe getinfo -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele_getInfo","params":[],"id":2}` |

##### Parameters
none

##### Returns

- `Coinbase`:`[]byte` - node address
- `CurrentBlockHeight`:`uint64` - current block height
- `HeaderHash`:`[]byte` - block hash

##### Example
```js
Type:Console
// Request
client.exe getinfo

// Result
{
	"Coinbase": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
	"CurrentBlockHeight": 1697,
	"HeaderHash": "0x0000008ad39a1f7c31f3aa730210170b95129ba9c3f15b2cc8fa3ec0f92015b6",
	"MinerStatus": "Running",
	"Shard": 1
}


Type:RPC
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
| Console | `client.exe getbalance --account 0x<public address> -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"seele_getBalance","params":[string],"id":1}` |

##### Parameters

- `account`:`string` - wallet address

##### Returns

- `result`:`big.Int` - account balance

##### Example
```js
Type:Console
// Request
client.exe getbalance --account 0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21

// Result
{
	"Account": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
	"Balance": 261899990000
}


Type:RPC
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
| Console | `client.exe sendtx -a <rpc address> -m 0 --account 0x<public address> -f keyfile --fee 0` |
| RPC | `{"jsonrpc":"2.0","method":"seele_addTx","params":[types.Transaction],"id":1}` |

##### Parameters

- `tx`:`types.Transaction` - transaction struct
- `from`:`types.Transaction.Data.From` - transaction 'from' address
- `to`:`types.Transaction.Data.To` - transaction 'to' address
- `amount`:`types.Transaction.Data.Amount` - transaction amount
- `fee`:`types.Transaction.Data.Fee` - transaction fee
- `nonce`:`types.Transaction.Data.AccountNonce` - transaction nonce
- `payload`:`types.Transaction.Data.Payload` - transaction payload


##### Returns

- `result`:`bool` - submission result

##### Example
```js
Type:Console
// Request
client.exe sendtx -m 0 --account 0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21 -f .\keyfile\shard1-0x0a57a2714e193b7ac50475ce625f2dcfb483d741 --fee 0

// Result:
got the sender account 0x0a57a2714e193b7ac50475ce625f2dcfb483d741 nonce: 0
adding the tx succeeded.
{
    "accountNonce": 0,
    "amount": 0,
    "fee": 0,
    "from": "0x0a57a2714e193b7ac50475ce625f2dcfb483d741",
    "hash": "0x0ed7c1d985666d078d1ab9fd34cbd8f87104c82be7a1c2ea981761db9317cf6d",
    "payload": "",
    "timestamp": 0,
    "to": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21"
}

Type:RPC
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

- `account`:`string` - wallet address

##### Returns

- `result`:`uint64` - nonce

##### Example
```js
Type:Console
// Request
client.exe getnonce --account 0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21

// Result
3

Type:RPC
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
none

##### Returns

- `result`:`uint64` - nonce

##### Example
```js
Type:Console
// Request
client.exe getblockheight

// Result
1928

Type:RPC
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

- `request`:`GetBlockByHeightRequest` - parameter struct
- `height`:`GetBlockByHeightRequest.Height` - block height
- `fulltx`:`GetBlockByHeightRequest.FullTx` - whether to include detailed transaction information 

##### Returns

- `creator`:`string` - creator address
- `difficulty`:`big.Int` - block difficulty
- `hash`:`string` - block hash
- `height`:`unit64` - block height
- `nonce`:`unit64` - block nonce
- `parentHash`:`string` - front block hash
- `stateHash`:`string` - state tree hash
- `timestamp`:`big.Int` - timestamp
- `totalDifficulty`:`big.Int` - total difficulty
- `transactions`:`array` - transaction array
- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`string` - transaction timestamp

##### Example
```js
Type:Console
// Request
client.exe getblock --height 4202 --fulltx=true

// Result
{
	"debts": [],
	"hash": "0x0000015592fab87d6efa10e63d7722f6f359d90a1aff9e70930b291931c34922",
	"header": {
		"CreateTimestamp": 1538112850,
		"Creator": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
		"DebtHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
		"Difficulty": 6429832,
		"ExtraData": "",
		"Height": 4202,
		"Nonce": 3672263190368380400,
		"PreviousBlockHash": "0x0000020ee7950b6e3e2fcc15f2dc7ef635ea612085be2cd973029aeadfc5af8a",
		"ReceiptHash": "0x45a6b67de4024b067bc66f6138922adaf41478942f41be8f7fd9dd14662f9c5e",
		"StateHash": "0xdd0b0fc6605bbb2e76b8c22ccd466ea5eaa1a80e4860fbdf971be58ded3d782b",
		"TxDebtHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
		"TxHash": "0x52513b3993d3298127b16ee381a57a2b51a32c12646086b8e4b9b1138ba8a9b6"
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
// Request
client.exe getblock --hash 0x0000015592fab87d6efa10e63d7722f6f359d90a1aff9e70930b291931c34922 --fulltx=true

// Result
{
	"debts": [],
	"hash": "0x0000015592fab87d6efa10e63d7722f6f359d90a1aff9e70930b291931c34922",
	"header": {
		"CreateTimestamp": 1538112850,
		"Creator": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
		"DebtHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
		"Difficulty": 6429832,
		"ExtraData": "",
		"Height": 4202,
		"Nonce": 3672263190368380400,
		"PreviousBlockHash": "0x0000020ee7950b6e3e2fcc15f2dc7ef635ea612085be2cd973029aeadfc5af8a",
		"ReceiptHash": "0x45a6b67de4024b067bc66f6138922adaf41478942f41be8f7fd9dd14662f9c5e",
		"StateHash": "0xdd0b0fc6605bbb2e76b8c22ccd466ea5eaa1a80e4860fbdf971be58ded3d782b",
		"TxDebtHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
		"TxHash": "0x52513b3993d3298127b16ee381a57a2b51a32c12646086b8e4b9b1138ba8a9b6"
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


Type:RPC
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

#### SaveKey

This method saves the private key.

| Type | Template|
|-------|-------|
| Console | `client.exe savekey --privatekey 0x<privatekey> --file <filename> |

##### Parameters

- `privatekey`:`string` - private key for account
- `file`:`string` -  key store file name (default: ".keystore")


##### Returns

- none

##### Example
```js
Type:Console
// Request
client.exe savekey --privatekey 0x52117b49022b246ee3921a7ff6771df065594a0dde555e40d8ce940a3ecfb654

```
***

#### GetAccountShardNum
This method is used to get the account shard number with the specified account.

| Type | Template|
|-------|-------|
| Console | `client.exe getshardnum --account <string>` <br>`client.exe getshardnum --privatekey <string>` |

##### Parameters

- `account`:`string` - account address
- `privatekey`:`string` - private key for account

##### Returns

- `shard number`:`int` - shard number

##### Example
```js
Type:Console
// Request
client.exe getshardnum --account 0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21

// Result
shard number: 1

// Request
client.exe getshardnum --privatekey 0xf65e40c6809643b25ce4df33153da2f3338876f181f83d2281c6ac4a987b1479

// Result
shard number: 1

```
***

#### Call

This method is used to execute a given transaction on a statedb of a given block height. It does not affect the statedb or blockchain and is useful for executing and retrieving values. However, the height currently does not support optional and will remove the from parameter in the next version or more.

| Type | Template|
|-------|-------|
| Console | `client.exe call -a <rpc address> --payload 0x<abi bytecode> --to <string> --height <int>` |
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
Type:Console
// Request
client.exe call --payload 0x6d4ce63c --to 0x9df8ed11ea024183bd584480e80952c9b04e0122 --height -1

// Result
succeeded in calling a contract
{
        "contract": "0x",
        "failed": false,
        "poststate": "0x7c8b22f29b0f9e4db9d61264d3ea6bb8fdff412fc667d411a5e9e98205d36197",
        "result": "0x0000000000000000000000000000000000000000000000000000000000000005",
        "totalFee": 101,
        "txhash": "0x16330ce64136bd756491d4685b4fadd1d81fc36e88eff7987d1784bec466da77",
        "usedGas": 424
}

Type:RPC
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"seele_call","params":["0x9df8ed11ea024183bd584480e80952c9b04e0122","0x6d4ce63c",-1],"id":1}' 127.0.0.1:8037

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
| Console | `client.exe getlogs --height <block height> --address 0x<contract address> --topic 0x<event name hash>` |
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
Type:Console
// Request
client.exe getlogs --height 299 --address 0x40bdd5ab58a26cf761607684bd0230b1ea8200f2 --topic 0x978acaf30839c63aff19afed19ff8f3a430103773a67e3890aa1639af9a71bc4

// Result
[
        {
                "Log": {
                        "address": "0x40bdd5ab58a26cf761607684bd0230b1ea8200f2",
                        "blockNumber": 299,
                        "data": "AAAAAAAAAAAAAAAACleicU4ZO3rFBHXOYl8tz7SD10EAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAKZ2V0IGdldExvZwAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
                        "topics": [
                                "0x978acaf30839c63aff19afed19ff8f3a430103773a67e3890aa1639af9a71bc4"
                        ],
                        "transactionIndex": 1
                },
                "LogIndex": 0,
                "Txhash": "0x2a06accc3739845451d50c74bc28a66c6152e9e536e263c3549a404abe8259fc"
        }
]

Type:RPC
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
| Console | `client.exe getblocktxcount --height -1 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool_getBlockTransactionCount","params":[int64],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `hash`:`string` - hash value in hex
- `height`:`int64` - block height (default: -1)

##### Returns

- `result`:`int` - number of transaction

##### Example
```js
Type:Console
// Request
client.exe getblocktxcount --height 4202

// Result
2

// Request
client.exe getblocktxcount --hash 0x0000015592fab87d6efa10e63d7722f6f359d90a1aff9e70930b291931c34922

// Result
2

Type:RPC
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
| Console | `client.exe gettxinblock --height -1 --index 0 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool_getTransactionByBlockIndex","params":[GetTxByBlockHeightAndIndexRequest],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `hash`:`string` - block height
- `height`:`int` - block height (default: -1)
- `index`:`int` - transaction index, start with 0 (default: 0)

##### Returns

- `accountNonce`:`unit64` - account nonce
- `amount`:`Int` - transaction amount
- `from`:`string` - transaction provider
- `to`:`string` - transaction receiver
- `hash`:`string` - transaction hash
- `payload`:`array` - transaction payload
- `timestamp`:`string` - transaction timestamp

##### Example
```js
Type:Console
// Request
client.exe gettxinblock --hash 0x0000015592fab87d6efa10e63d7722f6f359d90a1aff9e70930b291931c34922 --height -1 --index 1

// Result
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
Type:RPC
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
| Console | `client.exe gettxbyhash --hash <string> -a <rpc address>` |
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
Type:Console
// Request
client.exe gettxbyhash --hash 0xbd2ca4f9869c714e589ad6a3b16731c8cb066de40d0e27e220cc1e014577baff -a 172.16.0.197:8027

// Result
{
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


Type:RPC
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

#### GetPendingTransactions
This method is used to obtain all the pending state transactions.

| Type | Template|
|-------|-------|
| RPC | `{"jsonrpc":"2.0","method":"txpool.GetPendingTransactions","params":[string],"id":1}` |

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

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool.GetPendingTransactions","params":[""],"id":1}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "accountNonce": 0,
            "amount": 20000000000,
            "from": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
            "hash": "0x033d3e6d8e01260806ee06e4757708b54aca6b2727a8134a06071655388f8ce0",
            "payload": "",
            "timestamp": 1527573495023217300,
            "to": "0x23ddfb54a488f906cdb9cbd257eac5663a4c74ba25619bb902651602a4491be4ce437907fcc567b31be6746a014931f4670ac116c0010e5beb28b0dce2c6eaad"
        }
    ]
    
}
```
***

#### GetReceiptByTxHash
This method is used to obtain the receipt contents based on transaction hash.

| Type | Template|
|-------|-------|
| Console | `client.exe getreceipt --hash <string> -a <rpc address>` |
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
Type:Console
// Request
client.exe getreceipt --hash 0xbd2ca4f9869c714e589ad6a3b16731c8cb066de40d0e27e220cc1e014577baff

// Result
{
	"contract": "0x",
	"failed": false,
	"poststate": "0xdd0b0fc6605bbb2e76b8c22ccd466ea5eaa1a80e4860fbdf971be58ded3d782b",
	"result": "0x",
	"totalFee": 1,
	"txhash": "0xbd2ca4f9869c714e589ad6a3b16731c8cb066de40d0e27e220cc1e014577baff",
	"usedGas": 0
}

Type:RPC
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
| Console | `client.exe getdebtbyhash --hash <string> -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"txpool_getDebtByHash","params":[string],"id":1}` |

##### Parameters

- `address, a`:`string` - address for client to request (default: "127.0.0.1:8027")
- `hash`:`string` - hash value in hex

##### Returns



##### Example
```js
Type:Console
// Request
client.exe getdebtbyhash --hash 

// Result


Type:RPC
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"txpool_getReceiptByTxHash","params":[""],"id":1}' url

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
| Console | `client.exe peersinfo -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network_getPeerCount","params":[],"id":2}` |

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
Type:Console
// Request
client.exe getpeersinfo

// Result
[
    {
        "caps": [
            "seele/1"
        ],
        "id": "0x0ea2a45ab5a909c309439b0e004c61b7b2a3e831",
        "network": {
            "localAddress": "127.0.0.1:39007",
            "remoteAddress": "127.0.0.1:61137"
        },
        "protocols": {
            "seele": {
                "difficulty": 8000000,
                "head": "5ac094fbbb5649b0087dec672820188f3da9f930500c8abe3f782be0416b0a2b",
                "version": 1
            }
        },
        "shard": 2
    }
]

Type:RPC
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"network.GetPeersInfo","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": [
        {
            "id": "0x0ea2a45ab5a909c309439b0e004c61b7b2a3e831",
            "caps": [
                "seele/1"
            ],
            "network": {
                "localAddress": "127.0.0.1:39007",
                "remoteAddress": "127.0.0.1:61137"
            },
            "protocols": {
                "seele": {
                    "version": 1,
                    "difficulty": 8000000,
                    "head": "5ac094fbbb5649b0087dec672820188f3da9f930500c8abe3f782be0416b0a2b"
                }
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
| Console | `client.exe peers -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network_getPeerCount","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`int` - Peer note quantity

##### Example
```js
Type:Console
// Request
client.exe peers

// Result
1

Type:RPC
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
| Console | `client.exe netversion -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network_getNetVersion","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - version number

##### Example
```js
Type:Console
// Request
client.exe netversion

// Result
1.0

Type:RPC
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
| Console | `client.exe protocolversion -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network_getProtocolVersion","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - version number

##### Example
```js
Type:Console
// Request
client.exe protocolversion

// Result
1

Type:RPC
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
| Console | `client.exe networkid -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"network_getNetworkID","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`string` - network id

##### Example
```js
Type:Console
// Request
client.exe networkid

// Result
seele

Type:RPC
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
| Console | `client.exe miner start --threads <miner threads num> -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"miner_start","params":[int],"id":2}` |

##### Parameters

- `threads`:`int` - number of threads

##### Returns

none

##### Example
```js
Type:Console
// Request
client.exe miner start --threads 2

// Result
true

Type:RPC
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner_start","params":[2],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": ""
}
```
***

#### Stop

This method stops the miner.

| Type | Template|
|-------|-------|
| Console | `client.exe miner stop -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"miner_stop","params":[],"id":2}` |

##### Parameters

none

##### Returns

none

##### Example
```js
Type:Console
// Request
client.exe miner stop

// Result
true

Tyle:RPC
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner_stop","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": ""
}
```
***

#### Status

This method returns the miner's status.

| Type | Template|
|-------|-------|
| Console | `client.exe miner status -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"miner_status","params":[],"id":2}` |

##### Parameters

none

##### Returns

none

##### Example
```js
Type:Console
// Request
client.exe miner status

// Result
true

Tyle:RPC
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner_status","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": ""
}
```
***

#### GetCoinbase

This method is used to obtain the coinbase of miner consensus.

| Type | Template|
|-------|-------|
| Console | `client.exe miner getcoinbase -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"miner_getCoinbase","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`string` - coinbase

##### Example
```js
Type:Console
// Request
client.exe miner getcoinbase

// Result
"0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21"

Type:RPC
// Request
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
| Console | `client.exe miner setthreads --threads <int> -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"miner_setThreads","params":[],"id":2}` |

##### Parameters

- `threads`:`int` - miner threads (default: 0)

##### Returns

- `result`:`int` - threads

##### Example
```js
Type:Console
// Request
client.exe miner setthreads --threads 2

// Result
true

Type:RPC
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner_setThreads","params":[],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": 2
}
```
***

#### SetCoinbase

This method is used to set the coinbase

| Type | Template|
|-------|-------|
| Console | `client.exe miner setcoinbase --coinbase <string> -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"miner_setCoinbase","params":["string"],"id":2}` |

##### Parameters

- `coinbase`:`string` coinbase of the miner

##### Returns

- none

##### Example
```js
Type:Console
// Request
client.exe miner setcoinbase --coinbase 0x16fba5fcb9bc4ee7c3b7fed667e41c9a0248da71

// Result
true

Type:RPC
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"miner_setcoinbase","params":["0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21"],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": null
}
```
***

#### GetEngineInfo

This method returns engine information of miner

| Type | Template|
|-------|-------|
| Console | `client.exe getengineinfo -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"miner_getEngineInfo","params":[],"id":2}` |

##### Parameters

- `address, a`:`string` address for client to request (default: "127.0.0.1:8027")

##### Returns

- none

##### Example
```js
Type:Console
// Request
client.exe getengineinfo

// Result
{
	"hashrate": 495812.2433994204,
	"threads": 1
}

Type:RPC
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

#### PrintBlock

This method is used to print block information in dump format based on block height.

| Type | Template|
|-------|-------|
| Go | `debug.PrintBlock(height *int64, result *string) error` |
| Console | `client.exe printblock --height -1 -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"debug.PrintBlock","params":[int64],"id":2}` |

##### Parameters

- `height`:`int64` - block height

##### Returns

- `result`:`string` - dump format of block information

##### Example
```js
Type:Console
// Request
client.exe printblock --height -1

// Result
{
    "Header": {
        "CreateTimestamp": 1530076587,
        "Creator": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
        "Difficulty": 7415612,
        "ExtraData": null,
        "Height": 402,
        "Nonce": 13168111950631305000,
        "PreviousBlockHash": "0x000001df9632899fe30be024a4a61deaa0be07faf1892f2c34f52da504523a02",
        "ReceiptHash": "0x47a12382fd8a097b6ca3278bac46f9ca66083146384e472b823b43e5949443ae",
        "StateHash": "0xcaa7a365daff5dc2bc9e2cd1d2cfc5263ed0b6887f4697313b5ac18cad279d7d",
        "TxHash": "0x74b6e7a673153fa7492cb45bb356321c27d2824a9d4c04e47e200a87c87ce4bd"
    },
    "HeaderHash": "0x0000004103346c4697b6f1d21db674d75f07dd8af046ff0136de3c63524dff5d",
    "Transactions": [
        {
            "Data": {
                "AccountNonce": 0,
                "Amount": 150000000,
                "Fee": 0,
                "From": "0x0000000000000000000000000000000000000000",
                "Payload": "",
                "Timestamp": 1530076587,
                "To": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21"
            },
            "Hash": "0x6a0d48d71563ed601d5234f2102e4871ef4aee499efa119205cd29a20ff146af",
            "Signature": {
                    "Sig": ""
            }
        }
    ]
}

Type:RPC
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug.PrintBlock","params":[-1],"id":2}' url

// Result
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "HeaderHash": "0x0000005caf32077dff28f174babd29b69959179aa6e41b9520acc26d025b55cf",
        "Header": {
            "PreviousBlockHash": "0x0000010c44b787b748146b72244106624648380c86cd9260810342e13dffab53",
            "Creator": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
            "StateHash": "0x187cef2e05a513027a1f28a607900e8b1e967071cb3c278def8a4a409aa12933",
            "TxHash": "0xd89a57c23a17356beba342e682822c792ba886f5960b77a971974f9d0d189260",
            "ReceiptHash": "0x095d6abc9238e0378b55feae3bc6001b6b45fc89fd36cdab57e2369c04241214",
            "Difficulty": 7448251,
            "Height": 417,
            "CreateTimestamp": 1530076705,
            "Nonce": 17984735537552168760,
            "ExtraData": null
        },
        "Transactions": [
            {
                "Hash": "0xecccd49cc4a118751c9b90a38e7ca97068f21a55feac8d37a69e97ae1fde8626",
                "Data": {
                    "From": "0x0000000000000000000000000000000000000000",
                    "To": "0x4c10f2cd2159bb432094e3be7e17904c2b4aeb21",
                    "Amount": 150000000,
                    "AccountNonce": 0,
                    "Fee": 0,
                    "Timestamp": 1530076705,
                    "Payload": ""
                },
                "Signature": {
                    "Sig": ""
                }
            }
        ]
    }
}
```
***

#### GetTxPoolContent

This method is used to obtain the transaction pool content.

| Type | Template|
|-------|-------|
| Console | `client.exe gettxpoolcontent -a <rpc address>` |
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
Type:Console
// Request
client.exe gettxpoolcontent

// Result
{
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
}

Type:RPC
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
| Console | `client.exe gettxpoolcount -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"debug_getTxPoolTxCount","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`uint64` - number of transactions

##### Example
```js
Type:Console
// Request
client.exe gettxpoolcount

// Result
1

Type:RPC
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
| Console | `client.exe getpendingtxs -a <rpc address>` |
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
Type:Console
// Request
client.exe getpendingtxs

// Result
[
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

Type:RPC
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
| Console | `client.exe getdebts -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"debug_getPendingDebts","params":[],"id":2}` |

##### Parameters

none

##### Returns



##### Example
```js
Type:Console
// Request
client.exe getdebts

// Result


Type:RPC
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"debug_getPendingDebts","params":[],"id":2}' url

// Result

```
***

#### dumpHeap

This method dump heap for profiling and returns the file path.

| Type | Template|
|-------|-------|
| Console | `client.exe dumpheap -a <rpc address>` |
| RPC | `{"jsonrpc":"2.0","method":"debug_dumpHeap","params":[],"id":2}` |

##### Parameters

none

##### Returns

- `result`:`string` file path

##### Example
```js
Type:Console
// Request
client.exe dumpheap

// Result
C:\Users\dell-2\.seele\heap.dump

Type:RPC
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

#### Key

This method is used to generate a public/private key pair and print them with hex values.

| Type | Template|
|-------|-------|
| Console | `client.exe key --shard 1 -a <rpc address>` |

##### Parameters

- `shard`:`uint` shard number

##### Returns

- `public key`:`string` - public key
- `private key`:`string` - private key

##### Example
```js
Type:Console
// Request
client.exe key

// Result
public key:  0xf66b94477311556da1767e267e0a5782045eea61
private key: 0x52117b49022b246ee3921a7ff6771df065594a0dde555e40d8ce940a3ecfb654
```

#### Sign

This method is used to sign data with your private key.

| Type | Template|
|-------|-------|
| Console | `client.exe sign -m 0 -t 0x<public address> -fee 0 -k privatekey -a <rpc address>` |

##### Parameters

- `amount`:`string` the amount of the transferred coins
- `fee`:`struct` transaction fee
- `key`:`string`  private key
- `payload`:`string` transaction payload
- `to`:`string` public address of the receiver

##### Returns

- `Hash`:`string` transaction hash
- `Data`:`struct` transaction data
- `From`:`string`  transaction provider
- `To`:`string` transaction receiver
- `Amount`:`string` public address of the receiver
- `AccountNonce`:`unit64`  account nonce
- `Fee`:`string` transaction fee
- `Timestamp`:`string` transaction timestamp
- `Payload`:`string` transaction payload
- `Signature`:`string` transaction signature
- `Sig`:`string` transaction sig

##### Example
```js
Type:Console
// Request
client.exe sign -m 0 -t 0xcb20a956d6391b3389a1f4876f7dc7b805c4c561 --fee 0 -k 0x244942d66ea82f3dc998848c1be563809ed63f156d5a2d36e2aeabf8bc935067

// Result
got the sender account 0xcb20a956d6391b3389a1f4876f7dc7b805c4c561 nonce: 0
out: {
        "Hash": "0xc207490b23c43a4be37e7440260835b1f63b6726a8ab6e18fa70ae840252df0b",
        "Data": {
            "From": "0xcb20a956d6391b3389a1f4876f7dc7b805c4c561",
            "To": "0xcb20a956d6391b3389a1f4876f7dc7b805c4c561",
            "Amount": 0,
            "AccountNonce": 0,
            "Fee": 0,
            "Timestamp": 0,
            "Payload": null
        },
        "Signature": {
            "Sig": "SZaxYZynP9zksK2ZJ3FR3qUvnpVtC32aH8xL+VyCB2Iej3dfkez/Cn/aRRHlvIVCNRcFvoc+5RibpPU83MdcAQE="
        }
    }
```
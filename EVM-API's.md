# EVM API

For more information on EVM/Ethereum JSON-RPC check out the [Ethereum Wiki](https://eth.wiki/json-rpc/API).

## 📦 Retrieving Blocks
Calls related to retrieving blocks and block information. 

```
eth_blockNumber
eth_getBlockByHash
eth_getBlockByNumber
```

## 🧾 Reading Transactions

Returns the information about a transaction requested by transaction hash. In the response object, blockHash, blockNumber, and transactionIndex are null when the transaction is pending.

```
eth_getTransactionByHash
eth_getTransactionCount
eth_getTransactionReceipt
eth_getBlockTransactionCountByHash
eth_getBlockTransactionCountByNumber
eth_getTransactionByBlockHashAndIndex
eth_getTransactionByBlockNumberAndIndex
```

## ✍ Writing Transactions 

Call to write to the blockchain. 

```
eth_sendRawTransaction
```

## 📂 Account Information 

Calls to get information about an account. 

```
eth_getBalance
eth_getCode
eth_getStorageAt
eth_accounts
eth_getProof
```

## 🧠 EVM/Smart Contract Execution

Executes a new message call immediately without creating a transaction on the block chain. 

```
eth_call
```

## 📑 Event Logs

Returns an array of all logs matching a given filter object. For more information about eth_getLogs check out our Deep Dive into eth_getLogs page. 


```
eth_getLogs
```

## ⛓ Chain Information

Calls to receive information about the current blockchain. 

```
eth_protocolVersion
eth_gasPrice
eth_estimateGas
eth_feeHistory
eth_maxPriorityFeePerGas
eth_chainId
net_version
net_listening
eth_syncing
```

## 🧔 Retrieving Uncles

Calls to get information about uncles.

```
eth_getUncleByBlockNumberAndIndex
eth_getUncleByBlockHashAndIndex
eth_getUncleCountByBlockHash
eth_getUncleCountByBlockNumber
```

## 🔦 Filters

Calls related to creating, getting, and reading from filters. 

```
eth_getFilterChanges
eth_getFilterLogs
eth_newBlockFilter
eth_newFilter
eth_newPendingTransactionFilter
eth_uninstallFilter
```

## 🖥 Web3

Returns the current client version.

```
web3_clientVersion
web3_sha3
```

## ⏰ Real Time Events

It works by subscribing to particular events where the node will return a subscription id. For each event that matches the subscription, a notification with relevant data is sent together with the subscription id.

```
eth_subscribe
eth_unsubscribe
```

## 🏊 Txpool

The txpool API gives you access to several non-standard RPC methods to inspect the contents of the transaction pool containing all the currently pending transactions as well as the ones queued for future processing.

```
txpool_content
txpool_inspect
txpool_status
```

## ⚙️ Tracing / Debug

The debug API gives you access to several non-standard RPC methods, which will allow you to inspect, debug and set certain debugging flags during runtime.

```
WIP
```

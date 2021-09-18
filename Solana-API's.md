# Solana API

For more information on Solana JSON-RPC check out the [Solana Docs](https://docs.solana.com/developing/clients/jsonrpc-api).

## 📦 Retrieving Blocks
Calls related to retrieving blocks and block information. 

```
getBlock
getBlockHeight
getBlockProduction
getBlockCommitment
getBlocks
getBlocksWithLimit
getBlockTime
getRecentBlockhash
getFeeCalculatorForBlockhash
getFirstAvailableBlock
```

## 🧾 Reading Transactions

Returns the information about a transaction requested by transaction hash.

```
getTransaction
getTransactionCount
```

## ✍ Writing Transactions 

Call to write to the blockchain. 

```
simulateTransaction (does not write)
sendTransaction
requestAirdrop
```

## 📂 Account Information 

Calls to get information about an account. 

```
getAccountInfo
getTokenAccountBalance
getTokenAccountsByDelegate
getTokenAccountsByOwner
getTokenLargestAccounts
getVoteAccounts
getLargestAccounts
getMultipleAccounts
getProgramAccounts
getBalance
```

## ⛓ Chain Information

Calls to receive information about the current blockchain. 

```
getMaxRetransmitSlot
getMaxShredInsertSlot
getSlot
getSlotLeader
getSlotLeaders
getSnapshotSlot
minimumLedgerSlot
getClusterNodes
getEpochInfo
getHealth
getVersion
getEpochSchedule
getFeeRateGovernor
getFees
getGenesisHash
getIdentity
getInflationGovernor
getInflationRate
getInflationReward
getLeaderSchedule
getMinimumBalanceForRentExemption
getRecentPerformanceSamples
getSignaturesForAddress
getSignatureStatuses
getStakeActivation
getSupply
getTokenSupply
```

## ⏰ Real Time Events

It works by subscribing to particular events where the node will return a subscription id. For each event that matches the subscription, a notification with relevant data is sent together with the subscription id.

```
accountSubscribe
accountUnsubscribe
logsSubscribe
logsUnsubscribe
programSubscribe
programUnsubscribe
signatureSubscribe
signatureUnsubscribe
slotSubscribe
slotUnsubscribe	
```

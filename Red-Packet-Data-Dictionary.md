# Database Dictionary
## RedPacket

|Name|Type|Required|Note|
|---|---|---|---|
|id|String|Yes|UUID PRIMARY KEY|
|aes_version|UInt8|Yes|Start from 1|
|contract_version|UInt8|Yes|Start from 1|
|contract_address|String|Yes|   |
|password|String|Yes|   |
|is_random|Bool|Yes|`true` if 'Random Mode'. `false` if 'Average Mode'|
|create_nonce|Int|   |`create` transaction nonce when send|
|create_transaction_hash|String|   |`create` transaction hash|
|block_creation_time|UInt64|   |Read from `create` transaction result|
|duration|UInt64|Yes|Available time after `block_creation_time`. In seconds. Default 86400 (24hrs)|
|red_packet_id|String|   |Read from `create` transaction result|
|raw_payload|String|   |JSON payload. See `raw_payload` below|
|enc_payload|String|   |   |
|sender_address|String|Yes|Red packet sender address|
|sender_name|String|Yes|Trimmed not empty single line string. Max 30 chars|
|send_total|BigUInt|Yes|Red packet total value in Wei if ETH. In minimal unit if ERC20 token|
|send_message|String|Yes|Trimmed single line string. Allow empty input. Max 140 chars. Replace inline break with space|
|last_share_time|Date|   |Last in-app share action time|
|claim_address|String|   |Address for the wallet to `claim`|
|claim_transaction_hash|String|   |`claim` transaction hash|
|claim_amount|BigUInt|   |Read from `claim` result|
|refund_transaction_hash|String|   |   |
|refund_amount|BigUInt|   |   |
|status|`RedPacketStatus`|Yes|Red packet status machine marker. See `RedPacketStatus` below|
|network|`EthereumNetwork`|Yes|web3 network tag enum. `Mainnet` or `Rinkeby`|
|token_type|`RedPacketTokenType`|Yes|token type tag for red packet. `eth` or `erc20`|
|erc20_token|`ERC20Token`|   |ERC20Token object if erc20 token type|
|erc20_approve_transaction_nonce|Int|   |ERC20 approve transaction nonce|
|erc20_approve_transaction_hash|String|   |ERC20 approve transaction hash|
|erc20_approve_value|BigUInt|   |ERC20 approve transaction event value|
|received_time|Date|   |incoming red packet time|
|shares|Int|Yes|Number of red packet shares|

## Wallet

|Name|Type|Required|Note|
|---|---|---|---|
|id|String|Yes|UUID PRIMARY KEY|
|address|String|Yes|ethereum hex address|
|name|String|Yes|User define wallet name. Default `address.prefix(6)`|
|eth_balance|BigUInt|   |Wallet ethereum balance on Mainnet|
|eth_rinkeby_balance|BigUInt|   |Wallet ethereum balance on Rinkeby|
|eth_ropsten_balance|BigUInt|   |Wallet ethereum balance on Ropsten|

## ERC20Token

|Name|Type|Required|Note|
|---|---|---|---|
|id|String|Yes|same to address|
|address|String|Yes|token address|
|name|String|Yes|token name|
|decimals|UInt|Yes|token decimals|
|symbol|String|Yes|token symbol|
|network|EthereumNetwork|Yes|   |
|is_user_defind|Bool|Yes|Yes if user added token|
|deleted_at|Date|   |Delete time for soft delete|

## WalletToken

|Name|Type|Required|Note|
|---|---|---|---|
|id|String|Yes|UUID PRIMARY KEY|
|wallet_id|String|Yes|Wallet id|
|token_id|String|Yes|ERC20Token id|
|index|Int|Yes|token order index on wallet_id. From 0 to N|
|token_balance|BigUInt|   |Wallet token balance|

# FSM

## RedPacketStatus
|Status Name|Next Available Status|Note|
|---|---|---|
|initial [START]|pending, fail|Red packet ready to send|
|pending|fail, normal|After read `create` transaction hash|
|fail|   |Fail to send. [END]|
|normal|claim_pending, expired, empty|   |
|incoming [START]|claim_pending, expired, empty|   |
|claim_pending|normal, incoming, claimed|After read `claim` transaction hash|
|claimed|refund_pending, expired|After read `claim` success result|
|expired|refund_pending|   |
|empty|   |[END]|
|refund_pending|expired|   |
|refunded|   |[END]|

Note:
The refund action precondition is the red packet `expired`. The `expired` status could read from `check_available`

|Status / Action|A(approve)|A(create)|A(claim)|A(check_receipt)|A(check_availability)|A(refund)|
|---|---|---|---|---|---|---|
|S(initial)|S(pending)|S(pending)| | | | |
|S(pending)| | | |create success -> S(normal)<br/>failure -> S(fail)| | | 
|S(fail)|-|-|-|-|-|-|
|S(normal)| | |S(claim_pending)| |expired -> S(expired)<br/>empty -> S(empty)| |
|S(incoming)| | |S(claim_pending)| |expired -> S(expired)<br/>empty -> S(empty)| |
|S(claim_pending)| | | | |success -> S(claimed)<br/>failure -> S(normal) or S(incoming)| |
|S(claimed)| | | | |expired -> S(expired)<br/>empty -> S(empty)
|S(expired)| | | | | |S(refund_pending)|
|S(empty)|-|-|-|-|-|-|
|S(refund_pending)| | | | |success -> S(refunded)<br/>failure -> S(expired)| |
|S(refunded)|-|-|-|-|-|-|

P.S.
The action is successful and transfers to the next state if no notes.

# JSON payload

### raw_payload
JSON encode payload

|Name|Type|Required|Note|
|---|---|---|---|
|contract_version|UInt8|Yes|Start from 1|
|contract_address|String|Yes|   |
|rpid|String|Yes|Same to `red_packet_id`|
|password|String|Yes|Password|
|sender|Sender|Yes|See `Sender` below|
|is_random|Bool|Yes|Same to `is_random `|
|total|String|Yse|BigUInt string. Same to `send_total`|
|creation_time|Number|Yes|UInt64. Same to `block_creation_time`|
|duration|Number|Yes|UInt64. Same to `duration`|
|network|`EthereumNetwork`|   |String Value. Set when not `Mainnet`|
|token_type|`RedPacketTokenType`|Yes|   |
|token|`ERC20Token`|   |See `ERC20Token` below|
|shares|Int|Yes|Number of red packet shares|

### Sender
|Name|Type|Required|Note|
|---|---|---|---|
|address|String|Yes|Same to `sender_address`|
|name|String|Yes|Same to `sender_name`|
|message|String|Yes|Same to `send_message`|

### ERC20Token
|Name|Type|Required|Note|
|---|---|---|---|
|address|String|Yes|   |
|name|String|Yes|   |
|decimals|UInt|Yes|   |
|symbol|String|Yes|   |

### enc_payload
```
---Begin Smart Text---
Claim this red packet with tessercube.com

<enc_payload>
---End Smart Text---
```

## Changelog
|Date|Reason|Authror|
|---|---|---|
|2019-12-16|Initial commit|CMK, Tlaster, yisiliu|
|2019-12-16|Rename `ifrandom` to `is_random`|Tlaster|
|2019-12-16|Add missing refund status. Add claim and refund data entry. Remove `is_sent_from_me` entry|CMK, Tlaster, neruthes|
|2019-12-17|Set `status` required to Yes|CMK|
|2019-12-19|Add not empty string requirement for `sender_name`|CMK|
|2019-12-19|Add allow empty string requirement for `send_message`|CMK|
|2019-12-20|Add `contract_version` field to raw_payload|CMK, Tlaster|
|2019-12-23|Change `total` field type in raw_payload to `String` type|CMK, Tlaster|
|2019-12-24|Add `enc_payload` section|CMK, yisiliu|
|2020-01-03|Add ERC20 token define. Update `RedPacket`, `RedPacketStatus`, `raw_payload` define.|CMK, Tlaster|
|2020-01-08|Rename `RedPacketNetwork`to `EthereumNetwork`. Add it into `ERC20Token`|CMK, Tlaster|
|2020-01-13|Add `erc20_approve_transaction_nonce` in RedPacket|CMK, Tlaster|
|2020-01-13|Add `erc20_approve_value` in RedPacket|CMK, Tlaster|
|2020-01-14|Add missing 's' for `dicimals` property|CMK, Tlaster|
|2020-01-15|Add state/action table for FSM|CMK|
|2020-01-17|Add `received_time` into `RedPacket`|CMK, Tlaster|
|2020-01-18|Add `eth_rinkeby_balance` into `Wallet`|CMK, Tlaster|
|2020-01-19|Add `eth_ropsten_balance` into `Wallet`|CMK, Tlaster|
|2020-01-19|Add `shares` and change `password` in `raw_payload` and `RedPacket`|CMK, Tlaster|
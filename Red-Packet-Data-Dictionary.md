|Name|Type|Required|Note|
|---|---|---|---|
|id|String|Yes|UUID PRIMARY KEY|
|aes_version|UInt8|Yes|Start from 1|
|contract_version|UInt8|Yes|Start from 1|
|contract_address|String|Yes|   |
|uuids|[String]|Yes|   |
|is_random|Bool|Yes|`true` if 'Random Mode'. `false` if 'Average Mode'|
|create_nonce|Int|   |`create` transaction nonce when send|
|create_transaction_hash|String|   |`create` transaction hash|
|block_creation_time|UInt64|   |Read from `create` transaction result|
|duration|UInt64|Yes|Available time after `block_creation_time`. In seconds|
|red_packet_id|String|   |Read from `create` transaction result|
|raw_payload|String|   |JSON payload. See `raw_payload` below|
|enc_payload|String|   |   |
|sender_address|String|Yes|Red packet sender address|
|sender_name|String|Yes|Trimmed not empty single line string. Max 30 chars|
|send_total|BigUInt|Yes|Red packet total value in Wei|
|send_message|String|Yes|Trimmed single line string. Allow empty input. Max 140 chars. Replace inline break with space|
|last_share_time|Date|   |Last in-app share action time|
|claim_address|String|   |Address for the wallet to `claim`|
|claim_transaction_hash|String|   |`claim` transaction hash|
|claim_amount|BigUInt|   |Read from `claim` result|
|refund_transaction_hash|String|   |   |
|refund_amount|BigUInt|   |   |
|status|`RedPacketStatus`|Yes|Red packet status machine marker. See `RedPacketStatus` below|

### RedPacketStatus
|Status Name|Next Available Status|Note|
|---|---|---|
|initial|pending, fail|Red packet ready to send|
|pending|fail, normal|After read `create` transaction hash|
|fail|   |Fail to send. [END]|
|normal|claim_pending, expired, empty|   |
|incoming|claim_pending, expired, empty|   |
|claim_pending|normal, incoming, claimed, expired, empty|After read `claim` transaction hash|
|claimed|refund_pending, empty|After read `claim` success result|
|expired|refund_pending|   |
|empty|   |[END]|
|refund_pending|refunded, claimed, expired|   |
|refunded|   |[END]|

Note:
The refund action precondition is the red packet `expired`. The `expired` status could guess from `block_creation_time` and `duration`.

### raw_payload
JSON encode payload

|Name|Type|Required|Note|
|---|---|---|---|
|contract_version|UInt8|Yes|Start from 1|
|contract_address|String|Yes|   |
|rpid|String|Yes|Same to `red_packet_id`|
|passwords|[String]|Yes|Same to `uuids`|
|sender|Sender|Yes|See `Sender` below|
|is_random|Bool|Yes|Same to `is_random `|
|total|String|Yse|BigUInt string. Same to `send_total`|
|creation_time|Number|Yes|UInt64. Same to `block_creation_time`|
|duration|Number|Yes|UInt64. Same to `duration`|

### Sender
|Name|Type|Required|Note|
|---|---|---|---|
|address|String|Yes|Same to `sender_address`|
|name|String|Yes|Same to `sender_name`|
|message|String|Yes|Same to `send_message`|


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
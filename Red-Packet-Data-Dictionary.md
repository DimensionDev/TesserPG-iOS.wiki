|Name|Type|Required|Note|
|---|---|---|---|
|id|String|Yes|UUID PRIMARY KEY|
|aes_version|UInt8|Yes|   |
|contract_version|UInt8|Yes|   |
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
|sender_name|String|Yes|   |
|send_total|BigUInt|Yes|Red packet total value in Wei|
|send_message|String|Yes|One line message. Trim and replace inline break with space|
|is_sent_from_me|Bool|   |`false` if is received red packet|
|last_share_time|Date|   |Last in-app share action time|
|status|`RedPacketStatus`|   |Red packet status machine marker. See `RedPacketStatus` below|


### RedPacketStatus
|Status Name|Next Available Status|Note|
|---|---|---|
|initial|pending, fail|   |
|pending|fail, normal|   |
|fail|   |   |fail to send|
|normal|claim_pending, expired, empty|   |
|incoming|claim_pending, expired, empty|   |
|claim_pending|normal, incoming, claimed, expired, empty|
|claimed|
|expired|
|empty|

### raw_payload
JSON encode payload

|Name|Type|Required|Note|
|---|---|---|---|
|contract_address|String|Yes|   |
|rpid|String|Yes|Same to `red_packet_id`|
|passwords|[String]|Yes|Same to `uuids`|
|sender|Sender|Yes|See `Sender` below|
|is_random|Bool|Yes|Same to `is_random `|
|total|Number|Yse|BigUInt. Same to `send_total`|
|creation_time|Number|Yes|UInt64. Same to `block_creation_time`|
|duration|Number|Yes|UInt64. Same to `duration`|

### Sender
|Name|Type|Required|Note|
|---|---|---|---|
|address|String|Yes|Same to `sender_address`|
|name|String|Yes|Same to `sender_name`|
|message|String|Yes|Same to `send_message`|

## Changelog
|Date|Reason|Authror|
|---|---|---|
|2019-12-16|Initial commit|CMK, Tlaster, yisiliu|
|2019-12-16|Rename `ifrandom` to `is_random`|Tlaster|
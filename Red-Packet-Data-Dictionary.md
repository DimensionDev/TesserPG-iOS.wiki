|Name|Type|Required|Note|
|---|---|---|---|
|id|String|Yes|UUID PRIMARY KEY|
|aes_version|UInt8|Yes|   |
|contract_version|UInt8|Yes|   |
|contract_address|String|Yes|   |
|uuids|[String]|Yes|   |
|create_nonce|Int|   |`create` transaction nonce when send|
|create_transaction_hash|String|   |`create` transaction hash|
|block_creation_time|UInt64|   |Read from `create` transaction result|
|duration|UInt64|Yes|Available time after `block_creation_time`. In seconds|
|red_packet_id|String|   |Read from `create` transaction result|
|raw_payload|String|   |   |
|enc_payload|String|   |   |
|sender_address|String|Yes|Red packet sender address|
|sender_name|String|Yes|   |
|send_total|BigUInt|Yes|Red packet total value in Wei|
|send_message|String|Yes|One line message. Trim and replace inline break with space|
|is_sent_from_me|Bool|   |`false` if is received red packet|
|last_share_time|Date|   |Last in-app share action time|
|status|RedPacketStatus|   |Red packet status machine marker|


### RedPacketStatus
|Status Name|Next Available Status|Note|
|---|---|---|
|initial|pending, fail|   |
|pending|fail, normal|   |
|fail|   |   |fail to send|
|normal|claim_pending, expired, empty|   |
|incoming|*same as normal*|   |
|claim_pending|normal/incoming, claimed, expired, empty|
|claimed|
|expired|
|empty|


## Changelog
|Date|Reason|Authror|
|---|---|---|
|2019-12-16|Initial commit|CMK, Tlaster, yisiliu|
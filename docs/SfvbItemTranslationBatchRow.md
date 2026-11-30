

# SfvbItemTranslationBatchRow


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**currentSha256** | **String** | The current_sha256 the dry run answered for this row.  Required to apply. |  [optional] |
|**field** | [**FieldEnum**](#FieldEnum) | title or extended_description. |  [optional] |
|**language** | **String** | The language code.  To apply, send the code the dry run answered. |  [optional] |
|**merchantItemId** | **String** | The item by its merchant item id, for a dry run.  Send this or merchant_item_oid, not both. |  [optional] |
|**merchantItemOid** | **Integer** | The item.  Required to apply; the dry run answers it for a row that named merchant_item_id. |  [optional] |
|**text** | **String** | The hand translation.  Must not be empty. |  [optional] |



## Enum: FieldEnum

| Name | Value |
|---- | -----|
| TITLE | &quot;title&quot; |
| EXTENDED_DESCRIPTION | &quot;extended_description&quot; |




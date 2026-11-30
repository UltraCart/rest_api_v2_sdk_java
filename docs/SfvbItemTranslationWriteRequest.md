

# SfvbItemTranslationWriteRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**field** | [**FieldEnum**](#FieldEnum) | title or extended_description. |  [optional] |
|**language** | **String** | The language code, such as CHI, or its two-letter code.  Must be enabled on the storefront. |  [optional] |
|**merchantItemId** | **String** | The item by its merchant item id. |  [optional] |
|**merchantItemOid** | **Integer** | The item.  Send this or merchant_item_id, not both. |  [optional] |
|**text** | **String** | The hand translation.  An empty string removes the translation in both stores so machine translation fills it again. |  [optional] |



## Enum: FieldEnum

| Name | Value |
|---- | -----|
| TITLE | &quot;title&quot; |
| EXTENDED_DESCRIPTION | &quot;extended_description&quot; |




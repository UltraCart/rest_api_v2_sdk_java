

# SfvbItemTranslationsResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**fields** | [**List&lt;SfvbItemTranslationField&gt;**](SfvbItemTranslationField.md) | title, then extended_description. |  [optional] |
|**hashSha256** | **String** | Over the English and every enabled language of both fields, even when one language was asked for.  Send it as If-Match to change a translation. |  [optional] |
|**languages** | **List&lt;String&gt;** | The languages reported - the storefront&#39;s enabled languages other than English, or the one asked for. |  [optional] |
|**merchantItemId** | **String** | The item&#39;s merchant item id. |  [optional] |
|**merchantItemOid** | **Integer** | The item. |  [optional] |




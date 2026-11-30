

# SfvbItemTranslationBatchResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**applied** | **Boolean** | True after an apply. |  [optional] |
|**change** | **Integer** | Rows that would be stored, from a dry run. |  [optional] |
|**deferred** | **Integer** | Rows the apply ran out of time for.  Nothing about them changed; send them again as a new batch. |  [optional] |
|**error** | **Integer** | Rows that could not be stored, after an apply. |  [optional] |
|**fields** | **List&lt;String&gt;** | The fields of the rows that would be stored, or were. |  [optional] |
|**invalid** | **Integer** | Rows refused by the checks. |  [optional] |
|**itemCount** | **Integer** | Distinct items with at least one row that would be stored, or was. |  [optional] |
|**languages** | **List&lt;String&gt;** | The languages of the rows that would be stored, or were. |  [optional] |
|**notFound** | **Integer** | Rows naming an item that does not exist. |  [optional] |
|**planHash** | **String** | The hash of the rows answered as change, with their current_sha256.  Apply exactly those rows with this hash. |  [optional] |
|**rows** | [**List&lt;SfvbItemTranslationBatchRowResult&gt;**](SfvbItemTranslationBatchRowResult.md) | One result per row, in request order. |  [optional] |
|**skippedHand** | **Integer** | Rows left alone because a hand translation is already there. |  [optional] |
|**stale** | **Integer** | Rows skipped because the translation changed since the dry run. |  [optional] |
|**total** | **Integer** | Rows checked. |  [optional] |
|**updated** | **Integer** | Rows stored, after an apply. |  [optional] |






# SfvbContentTranslationBatchRowResult


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**blogPostOid** | **Integer** | The blog post, on the batch for blog posts. |  [optional] |
|**currentSha256** | **String** | The state of this field and language now.  Send it back to apply. |  [optional] |
|**currentSource** | [**CurrentSourceEnum**](#CurrentSourceEnum) | What shoppers see now in this language. |  [optional] |
|**field** | **String** | The field, normalized. |  [optional] |
|**language** | **String** | The language code. |  [optional] |
|**message** | **String** | Why a row is invalid, skipped, stale, error or deferred. |  [optional] |
|**path** | **String** | The page path, normalized, on the batch for pages. |  [optional] |
|**result** | [**ResultEnum**](#ResultEnum) | change from a dry run, updated after an apply, skipped_hand (a hand translation is there and is never overwritten), stale (changed since the dry run), not_found, invalid, error when it could not be stored, or deferred when the apply ran out of time before reaching it (nothing changed, send it again). |  [optional] |
|**row** | **Integer** | The row&#39;s position in the request, from 1. |  [optional] |



## Enum: CurrentSourceEnum

| Name | Value |
|---- | -----|
| HAND | &quot;hand&quot; |
| MACHINE | &quot;machine&quot; |
| PENDING | &quot;pending&quot; |
| NONE | &quot;none&quot; |



## Enum: ResultEnum

| Name | Value |
|---- | -----|
| CHANGE | &quot;change&quot; |
| SKIPPED_HAND | &quot;skipped_hand&quot; |
| UPDATED | &quot;updated&quot; |
| STALE | &quot;stale&quot; |
| NOT_FOUND | &quot;not_found&quot; |
| INVALID | &quot;invalid&quot; |
| ERROR | &quot;error&quot; |
| DEFERRED | &quot;deferred&quot; |




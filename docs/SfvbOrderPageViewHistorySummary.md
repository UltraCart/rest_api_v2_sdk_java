

# SfvbOrderPageViewHistorySummary


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**capiCount** | **Integer** | Events with a server to server leg, including errors and skips. |  [optional] |
|**entrySource** | **String** | The first utm_source seen, or Direct. |  [optional] |
|**errorCount** | **Integer** | Events whose server to server send failed. |  [optional] |
|**eventCount** | **Integer** | Analytics provider events. |  [optional] |
|**identityMismatchCount** | **Integer** | Identity values sent that do not match the order. |  [optional] |
|**pagesViewed** | **Integer** | Pages viewed, not counting upsell closer rows. |  [optional] |
|**platforms** | **List&lt;String&gt;** | The providers with at least one event. |  [optional] |
|**referrerHost** | **String** | The host the session came from, or null for a direct visit. |  [optional] |
|**sessionSpanSeconds** | **Long** | Seconds from the first row to the last. |  [optional] |
|**skipCount** | **Integer** | Events whose server to server send was deliberately skipped. |  [optional] |






# SfvbOrderPageViewHistoryResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**analyticsEvents** | [**List&lt;SfvbOrderAnalyticsEvent&gt;**](SfvbOrderAnalyticsEvent.md) | One per platform and event id. |  [optional] |
|**analyticsEventsAvailable** | **Boolean** | False when analytics provider events are not recorded completely for this session, which is the case for sessions that started before December 1 2026 (America New York time). |  [optional] |
|**approvalExpiresDts** | **String** | When that approval stops covering reads, as an ISO 8601 date and time. |  [optional] |
|**approvalId** | **String** | The approval that covered this read, when pii_included is true. |  [optional] |
|**customerEmail** | **String** | The order&#39;s email.  Only with a customer details approval. |  [optional] |
|**hint** | **String** | What to read next, or why something is missing. |  [optional] |
|**orderId** | **String** | The order. |  [optional] |
|**pageViews** | [**List&lt;SfvbOrderPageView&gt;**](SfvbOrderPageView.md) | Pages in time order, then any upsell closer rows. |  [optional] |
|**piiIncluded** | **Boolean** | True when a customer details approval covered this read, so URLs, the referrer, meta data and payloads are exactly as recorded and customer_email is set. |  [optional] |
|**referrer** | **String** | The full referring URL.  Only with a customer details approval; summary.referrer_host has the host. |  [optional] |
|**sessionFound** | **Boolean** | False when no analytics session could be found for the order, for example an order placed without the storefront&#39;s tracking or one whose session has not been processed yet. |  [optional] |
|**sessionStartDts** | **String** | When the session started, as an ISO 8601 date and time. |  [optional] |
|**storefrontOid** | **Integer** | The storefront the order belongs to. |  [optional] |
|**summary** | [**SfvbOrderPageViewHistorySummary**](SfvbOrderPageViewHistorySummary.md) |  |  [optional] |




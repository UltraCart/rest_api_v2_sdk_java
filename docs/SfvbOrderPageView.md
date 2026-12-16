

# SfvbOrderPageView


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**host** | **String** | The host name of the page.  Null on an upsell_closer row. |  [optional] |
|**kind** | **String** | page, checkout, receipt or upsell_closer.  An upsell_closer row is the abandoned cart closer turning the cart into this order (or failing to), not a page. |  [optional] |
|**metaData** | [**List&lt;SfvbOrderPageViewParam&gt;**](SfvbOrderPageViewParam.md) | Meta data recorded with the page view, or the upsell closer&#39;s payment, route and error. |  [optional] |
|**params** | [**List&lt;SfvbOrderPageViewParam&gt;**](SfvbOrderPageViewParam.md) | The query string parameters.  Sign in and cart tokens are always hidden. |  [optional] |
|**path** | **String** | The path of the page, without the query string.  On an upsell_closer row, what the closer did. |  [optional] |
|**timeOnPageSeconds** | **Integer** | Seconds on the page, when the browser reported it. |  [optional] |
|**url** | **String** | The whole URL as recorded, with its query string.  Only with a customer details approval; null otherwise. |  [optional] |
|**viewDts** | **String** | When, as an ISO 8601 date and time. |  [optional] |






# SfvbOrderAnalyticsEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**capiPayload** | **String** | The server to server payload as JSON.  Identity data is masked unless customer details are approved, when it is exactly as sent. |  [optional] |
|**capiResponse** | **String** | The provider&#39;s response to the server to server send.  Null when skipped. |  [optional] |
|**capiStatus** | **String** | The server to server leg&#39;s status, SENT, DEDUPED, ERROR or SKIPPED, or null when there was none.  DEDUPED is healthy, the provider merged it with the pixel. |  [optional] |
|**contentIds** | **String** | The content or product ids, as a JSON array. |  [optional] |
|**currency** | **String** | The currency of value. |  [optional] |
|**eventDts** | **String** | When the first leg was recorded, as an ISO 8601 date and time. |  [optional] |
|**eventId** | **String** | The correlation id shared by the two legs.  A purchase uses the order id. |  [optional] |
|**eventName** | **String** | The provider&#39;s event name, such as Purchase or AddToCart. |  [optional] |
|**identityChecks** | [**List&lt;SfvbOrderIdentityCheck&gt;**](SfvbOrderIdentityCheck.md) | Each email or phone value either leg sent, and whether it matches the order. |  [optional] |
|**numItems** | **String** | The number of items, when the payload has it. |  [optional] |
|**pixelFired** | **Boolean** | True when the browser pixel leg was recorded. |  [optional] |
|**pixelPayload** | **String** | The browser pixel payload as JSON.  Identity data is masked, and UltraCart&#39;s own underscore keys are dropped, unless customer details are approved, when it is exactly as recorded. |  [optional] |
|**platform** | **String** | The provider, such as Facebook, GA4, TikTok, Pinterest, BingAds, Klaviyo, Northbeam, TagManager, Iterable, Converge or Snapchat. |  [optional] |
|**skipReason** | **String** | Why the server to server send was deliberately not made, when capi_status is SKIPPED. |  [optional] |
|**url** | **String** | The page the event was sent from, without its query string. |  [optional] |
|**value** | **String** | The event value, read the same way for every provider. |  [optional] |




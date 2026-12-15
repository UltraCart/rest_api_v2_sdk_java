

# SfvbTransactionalEmailUpdateRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**deliveryOptions** | [**List&lt;SfvbTransactionalDeliveryOption&gt;**](SfvbTransactionalDeliveryOption.md) | Options to turn on or off, each by name with selected. |  [optional] |
|**dryRun** | **Boolean** | True to check the change and show it without writing anything or using an approval. |  [optional] |
|**sendingDomainUuid** | **String** | A sending domain on this account. |  [optional] |
|**sendingName** | **String** | The from name. |  [optional] |
|**sendingUser** | **String** | The part of the from address before the at sign. |  [optional] |
|**smsContent** | **String** | The text message, using only this notification&#39;s tokens. |  [optional] |
|**smsEnabled** | **Boolean** | True to send the text message, false to stop.  Turning it on with no number uses the storefront&#39;s SMS number, and with no message saves the stock one. |  [optional] |
|**smsPhoneNumber** | **String** | A phone number (E.164) on the account&#39;s Twilio account to send the text from. |  [optional] |
|**subject** | **String** | The subject line, 1 to 150 characters. |  [optional] |






# SfvbTransactionalEmailDetail


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**deliveryOptions** | [**List&lt;SfvbTransactionalDeliveryOption&gt;**](SfvbTransactionalDeliveryOption.md) | Its delivery options.  Empty for an email that has none. |  [optional] |
|**fileName** | **String** | The HTML template file, such as receipt_html.vm. |  [optional] |
|**hashSha256** | **String** | The hash of the subject, the options, the sender and the text message.  Send it as If-Match to change them. |  [optional] |
|**name** | **String** | The display name, such as Order - Receipt. |  [optional] |
|**sender** | [**SfvbTransactionalSender**](SfvbTransactionalSender.md) |  |  [optional] |
|**senderSharedWith** | **List&lt;String&gt;** | Every storefront on this account that shares the sender, this one included. |  [optional] |
|**sms** | [**SfvbTransactionalSms**](SfvbTransactionalSms.md) |  |  [optional] |
|**subject** | **String** | The subject line. |  [optional] |




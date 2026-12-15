

# SfvbEmailRenderSms


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**draft** | **Boolean** | True when sms_content was rendered instead of the saved message. |  [optional] |
|**emptyTokens** | **List&lt;String&gt;** | Tokens the message uses that came out empty for this order. |  [optional] |
|**encoding** | **String** | GSM-7, or UCS-2 when a character isn&#39;t in the GSM alphabet (fewer characters fit in each message). |  [optional] |
|**length** | **Integer** | Its length in characters. |  [optional] |
|**notes** | **List&lt;String&gt;** | What to know about this preview. |  [optional] |
|**segments** | **Integer** | How many messages it is sent as; carriers bill each. |  [optional] |
|**text** | **String** | The message with its tokens filled in.  Links are shown in full; a send shortens them. |  [optional] |




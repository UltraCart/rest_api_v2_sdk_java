

# AutoOrder


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**addOns** | [**List&lt;AutoOrderAddonItem&gt;**](AutoOrderAddonItem.md) | Array of addon objects instructing which items to add to auto order and how many times they should be added. |  [optional] |
|**autoOrderCode** | **String** | Unique code assigned to this auto order |  [optional] |
|**autoOrderOid** | **Integer** | Auto order object identifier |  [optional] |
|**cancelAfterNextXOrders** | **Integer** | Number of additional successful rebills before this auto order ends.  Each successful rebill reduces it by one; declines do not.  When it reaches 0 the auto order is disabled (enabled false, disabled_dts set, canceled_dts null) and auto_order_disable fires, not auto_order_cancel.  On update this field is always written from the request, so omitting it clears a pending count, so send the current value back unless you mean to change it.  UltraCart may set it to 1 itself to allow one final rebill attempt after payment retries are exhausted. |  [optional] |
|**cancelDowngrade** | **Boolean** | True if the auto order was canceled because the customer purchased a downgrade item |  [optional] |
|**cancelReason** | **String** | The reason this auto order was canceled by either merchant or customer. Supplying this when setting enabled to false records the change as a cancellation rather than a disable. |  [optional] |
|**cancelUpgrade** | **Boolean** | True if the auto order was canceled because the customer purchased an upgrade item |  [optional] |
|**canceledByUser** | **String** | The user that canceled the auto order. Supplying this when setting enabled to false records the change as a cancellation rather than a disable. |  [optional] |
|**canceledDts** | **String** | The date/time that the auto order was canceled. Supply this to record an explicit cancellation time, otherwise it is stamped automatically when enabled is set to false along with cancel_reason or canceled_by_user. |  [optional] |
|**completed** | **Boolean** | True if the auto order ran successfully to completion |  [optional] |
|**creditCardAttempt** | **Integer** | The number of credit card attempts that have taken place |  [optional] |
|**disabledDts** | **String** | The date/time the auto order was disabled, either by a failed rebill or by setting enabled to false without a cancellation |  [optional] |
|**emails** | [**List&lt;AutoOrderEmail&gt;**](AutoOrderEmail.md) | Email delivery records associated with this auto order. |  [optional] |
|**enabled** | **Boolean** | True if this auto order is enabled. Setting this to false along with cancel_reason or canceled_by_user records the change as a cancellation and fires the auto order cancel notifications. Setting it to false without either field records a disable instead. |  [optional] |
|**failureReason** | **String** | The reason this auto order failed during the last rebill attempt |  [optional] |
|**items** | [**List&lt;AutoOrderItem&gt;**](AutoOrderItem.md) | The items that are setup to rebill |  [optional] |
|**logs** | [**List&lt;AutoOrderLog&gt;**](AutoOrderLog.md) | Logs associated with this auto order |  [optional] |
|**management** | [**AutoOrderManagement**](AutoOrderManagement.md) |  |  [optional] |
|**merchantId** | **String** | UltraCart merchant ID owning this order |  [optional] |
|**mergedDts** | **String** | The date/time the auto order was merged into another auto order |  [optional] |
|**mergedIntoAutoOrderOid** | **Integer** | The auto order that this auto order was merged into |  [optional] |
|**nextAttempt** | **String** | The next time that the auto order will be attempted for processing |  [optional] |
|**originalOrder** | [**Order**](Order.md) |  |  [optional] |
|**originalOrderId** | **String** | The original order id that this auto order is associated with. |  [optional] |
|**overrideAffiliateId** | **Integer** | Override the affiliate id given credit for rebills of this auto order |  [optional] |
|**properties** | [**List&lt;AutoOrderProperty&gt;**](AutoOrderProperty.md) | Array of property objects |  [optional] |
|**rebillOrders** | [**List&lt;Order&gt;**](Order.md) | Rebill orders that have taken place on this auto order |  [optional] |
|**rotatingTransactionGatewayCode** | **String** | The RTG code associated with this order for future rebills |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) | The status of the auto order |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| ACTIVE | &quot;active&quot; |
| CANCELED | &quot;canceled&quot; |
| DISABLED | &quot;disabled&quot; |
| MERGED | &quot;merged&quot; |




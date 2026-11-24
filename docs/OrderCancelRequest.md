

# OrderCancelRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**lockSelfShipOrders** | **Boolean** | Flag to prevent a order shipping during a refund process |  [optional] |
|**rejectReason** | **String** | Reason stored on the order when it is rejected without a refund (Accounts Receivable, Pre-order, Quote or Hold), the same as the reject reason in the UI. |  [optional] |
|**skipRefundAndHold** | **Boolean** | Skip refund and move order to Held Orders department |  [optional] |




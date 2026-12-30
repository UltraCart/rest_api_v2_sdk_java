

# SfvbCouponItemBatchResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**appliable** | **Boolean** | False when an item the operations add is missing or not spelled exactly, or no coupon would change. |  [optional] |
|**applied** | **Boolean** | True after an apply. |  [optional] |
|**change** | **Integer** | Coupons that would change, from a dry run. |  [optional] |
|**coupons** | [**List&lt;SfvbCouponItemBatchCouponResult&gt;**](SfvbCouponItemBatchCouponResult.md) | One result per coupon, ordered by merchant code. |  [optional] |
|**differentStructure** | **Integer** | Coupons of another type, or lacking a group the operations name.  Never changed. |  [optional] |
|**error** | **Integer** | Coupons that could not be saved, after an apply. |  [optional] |
|**expired** | **Integer** | Of total, coupons whose expiration date has passed. |  [optional] |
|**invalid** | **Integer** | Coupons the operations would leave invalid, such as an empty group. |  [optional] |
|**itemsCheck** | [**List&lt;SfvbCouponItemCheck&gt;**](SfvbCouponItemCheck.md) | Each item the operations add, checked against the items on this account. |  [optional] |
|**missingItems** | **Integer** | Coupons where an item to replace or remove is not in its group.  Never changed. |  [optional] |
|**notStarted** | **Integer** | Of total, coupons whose start date is ahead. |  [optional] |
|**planHash** | **String** | The hash of the change coupons with their current_sha256 and the operations.  Apply exactly those coupons with this hash. |  [optional] |
|**stale** | **Integer** | Coupons changed since the dry run, so not written. |  [optional] |
|**total** | **Integer** | Coupons whose code starts with the prefix, whatever their dates, or the coupons an apply sent. |  [optional] |
|**unchanged** | **Integer** | Coupons already as the operations leave them. |  [optional] |
|**updated** | **Integer** | Coupons written, after an apply. |  [optional] |
|**warnings** | **List&lt;String&gt;** | What a write would also change, such as auto order rebills. |  [optional] |




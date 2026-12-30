

# SfvbCouponItemBatchCouponResult


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**after** | [**List&lt;SfvbCouponItemGroup&gt;**](SfvbCouponItemGroup.md) | The discount groups after this batch, or as they would be. |  [optional] |
|**before** | [**List&lt;SfvbCouponItemGroup&gt;**](SfvbCouponItemGroup.md) | The coupon&#39;s discount groups before this batch. |  [optional] |
|**couponOid** | **Integer** | The coupon. |  [optional] |
|**couponType** | **String** | The coupon&#39;s type. |  [optional] |
|**currentSha256** | **String** | The hash of the coupon before this batch.  Send it back to apply. |  [optional] |
|**expired** | **Boolean** | True when the coupon&#39;s expiration date has passed.  A batch still changes it. |  [optional] |
|**merchantCode** | **String** | The coupon&#39;s code. |  [optional] |
|**message** | **String** | Why a coupon is missing_items, different_structure, invalid, stale or error. |  [optional] |
|**notStarted** | **Boolean** | True when the coupon&#39;s start date is still ahead.  A batch still changes it. |  [optional] |
|**result** | **String** | change or unchanged from a dry run, updated after an apply, different_structure (not a multiple amounts off items coupon, or it lacks a group the operations name), missing_items (an item to replace or remove is not in its group), invalid, stale (changed since the dry run, so not written), or error. |  [optional] |




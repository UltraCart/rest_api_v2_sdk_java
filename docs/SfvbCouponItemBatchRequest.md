

# SfvbCouponItemBatchRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**coupons** | [**List&lt;SfvbCouponItemBatchRow&gt;**](SfvbCouponItemBatchRow.md) | For a dry run, optionally just these coupons (coupon_oid only), to check a few first.  To apply, exactly the coupons the dry run answered as change, with current_sha256.  Up to 1,000. |  [optional] |
|**merchantCodePrefix** | **String** | Every coupon whose code starts with this, matched without regard to case.  At least 2 characters. |  [optional] |
|**operations** | [**List&lt;SfvbCouponItemBatchOperation&gt;**](SfvbCouponItemBatchOperation.md) | The changes, applied in order to every coupon.  Up to 50. |  [optional] |
|**planHash** | **String** | To apply, the plan_hash the dry run answered for exactly these coupons and operations. |  [optional] |




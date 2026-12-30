

# SfvbApprovalCreateRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**action** | [**ActionEnum**](#ActionEnum) | The gated action to approve. |  [optional] |
|**affiliateNetwork** | [**SfvbAffiliateNetworkRequest**](SfvbAffiliateNetworkRequest.md) |  |  [optional] |
|**commsListImport** | [**SfvbCommsProviderImportRequest**](SfvbCommsProviderImportRequest.md) |  |  [optional] |
|**commsSettings** | [**SfvbCommsSettingsUpdateRequest**](SfvbCommsSettingsUpdateRequest.md) |  |  [optional] |
|**content** | **String** | For a file.put_script write, the exact script to be written, at most 256 KB, and for a file.put_template write the exact template.  For tracking_html.put, the exact HTML the write will send, at most 256 KB.  UltraCart reviews it and keeps only its hash, so send the same bytes again on the write.  Leave it out for a revert, which names params.version. |  [optional] |
|**contentTranslationRows** | [**List&lt;SfvbContentTranslationBatchRow&gt;**](SfvbContentTranslationBatchRow.md) | For content.translation_batch, exactly the rows the batch will send - the dry run&#39;s change rows, each with blog_post_oid or path, field, language, text and current_sha256.  UltraCart keeps only their hash. |  [optional] |
|**couponItemBatch** | [**SfvbCouponItemBatchRequest**](SfvbCouponItemBatchRequest.md) |  |  [optional] |
|**couponWrite** | [**SfvbCouponWrite**](SfvbCouponWrite.md) |  |  [optional] |
|**delegateEmail** | **String** | Optional.  The email of a colleague on this account who should decide the request instead of the person who signed in.  They must hold an admin permission that covers the action; they get an email with a link and decide with their own authenticator code.  Any colleague who can&#39;t be used is refused with sfvb.delegate_not_allowed, for every reason alike.  The approval stays yours to poll and use. |  [optional] |
|**experimentStart** | [**SfvbExperimentStartRequest**](SfvbExperimentStartRequest.md) |  |  [optional] |
|**flowBackfill** | [**SfvbFlowBackfillRequest**](SfvbFlowBackfillRequest.md) |  |  [optional] |
|**itemAttributeRows** | [**List&lt;SfvbItemAttributeBatchRow&gt;**](SfvbItemAttributeBatchRow.md) | For item.attribute_batch, exactly the rows the batch will send - the dry run&#39;s change rows, each with merchant_item_oid and current_sha256.  UltraCart keeps only their hash. |  [optional] |
|**itemDefaultPageRows** | [**List&lt;SfvbItemDefaultPageRow&gt;**](SfvbItemDefaultPageRow.md) | For item.default_page, exactly the rows the apply will send - the dry run&#39;s ready rows, each with merchant_item_oid, page_oid and current_sha256.  UltraCart keeps only their hash. |  [optional] |
|**itemPreorder** | [**SfvbItemPreorderRequest**](SfvbItemPreorderRequest.md) |  |  [optional] |
|**itemPreorderChildren** | [**SfvbItemPreorderChildrenRequest**](SfvbItemPreorderChildrenRequest.md) |  |  [optional] |
|**itemPricing** | [**SfvbItemPricingRequest**](SfvbItemPricingRequest.md) |  |  [optional] |
|**itemTranslationRows** | [**List&lt;SfvbItemTranslationBatchRow&gt;**](SfvbItemTranslationBatchRow.md) | For item.translation_batch, exactly the rows the batch will send - the dry run&#39;s change rows, each with merchant_item_oid, field, language, text and current_sha256.  UltraCart keeps only their hash. |  [optional] |
|**itemVariations** | [**SfvbItemVariationsRequest**](SfvbItemVariationsRequest.md) |  |  [optional] |
|**params** | [**SfvbApprovalParams**](SfvbApprovalParams.md) |  |  [optional] |
|**postcardTestMail** | [**SfvbCommsTestPostcardRequest**](SfvbCommsTestPostcardRequest.md) |  |  [optional] |
|**reason** | **String** | Why the agent wants to do this, in a sentence.  Shown to the person as unverified text, capped at 500 characters. |  [optional] |
|**redirectRows** | [**List&lt;SfvbRedirectDeleteRow&gt;**](SfvbRedirectDeleteRow.md) | For redirect.delete_batch, exactly the rows the batch delete will send, up to 5,000, each with its hash_sha256.  UltraCart keeps only their hash. |  [optional] |
|**segmentUpdate** | [**SfvbCommsSegmentWriteRequest**](SfvbCommsSegmentWriteRequest.md) |  |  [optional] |
|**siteSeo** | [**SfvbSiteSeoRequest**](SfvbSiteSeoRequest.md) |  |  [optional] |
|**smartAttribution** | [**SfvbSmartAttributionRequest**](SfvbSmartAttributionRequest.md) |  |  [optional] |
|**trackingProvider** | [**SfvbTrackingProviderRequest**](SfvbTrackingProviderRequest.md) |  |  [optional] |
|**transactionalEmail** | [**SfvbTransactionalEmailUpdateRequest**](SfvbTransactionalEmailUpdateRequest.md) |  |  [optional] |



## Enum: ActionEnum

| Name | Value |
|---- | -----|
| FILE_DELETE | &quot;file.delete&quot; |
| BLOG_POST_DELETE | &quot;blog_post.delete&quot; |
| FILE_PUT_SCRIPT | &quot;file.put_script&quot; |
| FILE_PUT_TEMPLATE | &quot;file.put_template&quot; |
| REDIRECT_DELETE_BATCH | &quot;redirect.delete_batch&quot; |
| EXPERIMENT_START | &quot;experiment.start&quot; |
| EXPERIMENT_END | &quot;experiment.end&quot; |
| UPSELL_ENABLE | &quot;upsell.enable&quot; |
| ITEM_ATTRIBUTE_BATCH | &quot;item.attribute_batch&quot; |
| ITEM_PRICING | &quot;item.pricing&quot; |
| ITEM_PREORDER | &quot;item.preorder&quot; |
| ITEM_VARIATIONS | &quot;item.variations&quot; |
| ITEM_DEFAULT_PAGE | &quot;item.default_page&quot; |
| ITEM_TRANSLATION_BATCH | &quot;item.translation_batch&quot; |
| TWILIO_ACCOUNT_DELETE | &quot;twilio_account.delete&quot; |
| SENDING_DOMAIN_DELETE | &quot;sending_domain.delete&quot; |
| SEQUENCE_STEP_DELETE | &quot;sequence_step.delete&quot; |
| SEQUENCE_STEP_MOVE | &quot;sequence_step.move&quot; |
| SEQUENCE_STEP_ENABLE_POSTCARD | &quot;sequence_step.enable_postcard&quot; |
| SEGMENT_UPDATE | &quot;segment.update&quot; |
| SMART_ATTRIBUTION_CHANGE | &quot;smart_attribution.change&quot; |
| SMART_ATTRIBUTION_DELETE | &quot;smart_attribution.delete&quot; |
| TRACKING_PROVIDER_CHANGE | &quot;tracking_provider.change&quot; |
| TRACKING_PROVIDER_CLEAR | &quot;tracking_provider.clear&quot; |
| TRACKING_HTML_PUT | &quot;tracking_html.put&quot; |
| AFFILIATE_NETWORK_CHANGE | &quot;affiliate_network.change&quot; |
| AFFILIATE_NETWORK_DELETE | &quot;affiliate_network.delete&quot; |
| SITE_SEO_CHANGE | &quot;site_seo.change&quot; |
| TRANSACTIONAL_EMAIL_UPDATE | &quot;transactional_email.update&quot; |
| COMMS_SETTINGS_UPDATE | &quot;comms_settings.update&quot; |
| COMMS_LIST_IMPORT | &quot;comms_list.import&quot; |
| POSTCARD_TEST_MAIL | &quot;postcard.test_mail&quot; |
| FLOW_BACKFILL | &quot;flow.backfill&quot; |
| PAGE_MOVE | &quot;page.move&quot; |
| STOREFRONT_CACHE_FLUSH | &quot;storefront_cache.flush&quot; |
| CLI_LOCATION | &quot;cli.location&quot; |
| CONTENT_TRANSLATION_BATCH | &quot;content.translation_batch&quot; |
| ORDER_PII_READ | &quot;order.pii_read&quot; |
| COUPON_CREATE | &quot;coupon.create&quot; |
| COUPON_UPDATE | &quot;coupon.update&quot; |
| COUPON_DELETE | &quot;coupon.delete&quot; |
| COUPON_ITEM_BATCH | &quot;coupon.item_batch&quot; |






# SfvbSmartAttribution


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**assistPercent** | **BigDecimal** | The global assist credit, 0 to 1. |  [optional] |
|**attributionModel** | **String** | position_based, linear, time_decay or custom. |  [optional] |
|**availablePlatforms** | [**List&lt;SfvbSmartAttributionPlatform&gt;**](SfvbSmartAttributionPlatform.md) | Platforms detected from the storefront&#39;s tracking integrations that are not configured yet, with suggested settings. |  [optional] |
|**closerPercent** | **BigDecimal** | The global closer credit, 0 to 1. |  [optional] |
|**configured** | **Boolean** | True when the storefront has a saved configuration.  When false, the other fields are the defaults an enable would save. |  [optional] |
|**hashSha256** | **String** | The hash of the configuration.  Send it as If-Match when changing or deleting it. |  [optional] |
|**lookbackDays** | **Integer** | How many days of a shopper&#39;s visits count toward an order, 7 to 365. |  [optional] |
|**mode** | **String** | disabled, report_only (decisions are recorded but every platform reports as before) or active (Smart Attribution decides whether each platform&#39;s conversion fires and what value it reports). |  [optional] |
|**navigationSources** | **List&lt;String&gt;** | utm_source values treated as navigation within the storefront&#39;s own site, which take no credit. |  [optional] |
|**originatorPercent** | **BigDecimal** | The global originator credit, 0 to 1.  The three global percentages total exactly 1. |  [optional] |
|**paidMediums** | **List&lt;String&gt;** | The utm_medium values that count as paid for a recognized source with needs_paid_medium. |  [optional] |
|**platforms** | [**List&lt;SfvbSmartAttributionPlatform&gt;**](SfvbSmartAttributionPlatform.md) | The configured platforms. |  [optional] |
|**recognizedSources** | [**List&lt;SfvbSmartAttributionRecognizedSource&gt;**](SfvbSmartAttributionRecognizedSource.md) | Every click Smart Attribution recognizes on its own, in the order it checks them.  Click identifiers come first, then sources that need a paid medium, then the rest.  A click none of them match is credited by a platform&#39;s utm_sources, or counts as organic. |  [optional] |
|**storefrontOid** | **Integer** | The storefront this configuration belongs to. |  [optional] |




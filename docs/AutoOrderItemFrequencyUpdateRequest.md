

# AutoOrderItemFrequencyUpdateRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**arbitraryScheduleDays** | **Integer** | The number of days to rebill if the frequency is set to Every... |  [optional] |
|**fireFlowTrigger** | **Boolean** | True to fire the auto order frequency change flow trigger if the frequency changed |  [optional] |
|**frequency** | [**FrequencyEnum**](#FrequencyEnum) | Frequency of the rebill |  [optional] |



## Enum: FrequencyEnum

| Name | Value |
|---- | -----|
| WEEKLY | &quot;Weekly&quot; |
| BIWEEKLY | &quot;Biweekly&quot; |
| EVERY_ | &quot;Every...&quot; |
| EVERY_10_DAYS | &quot;Every 10 Days&quot; |
| EVERY_24_DAYS | &quot;Every 24 Days&quot; |
| EVERY_28_DAYS | &quot;Every 28 Days&quot; |
| MONTHLY | &quot;Monthly&quot; |
| EVERY_45_DAYS | &quot;Every 45 Days&quot; |
| EVERY_2_MONTHS | &quot;Every 2 Months&quot; |
| EVERY_3_MONTHS | &quot;Every 3 Months&quot; |
| EVERY_4_MONTHS | &quot;Every 4 Months&quot; |
| EVERY_5_MONTHS | &quot;Every 5 Months&quot; |
| EVERY_6_MONTHS | &quot;Every 6 Months&quot; |
| YEARLY | &quot;Yearly&quot; |
| EVERY_4_WEEKS | &quot;Every 4 Weeks&quot; |
| EVERY_6_WEEKS | &quot;Every 6 Weeks&quot; |
| EVERY_8_WEEKS | &quot;Every 8 Weeks&quot; |




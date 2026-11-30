

# SfvbItemTranslation


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**editorSource** | [**EditorSourceEnum**](#EditorSourceEnum) | What the item editor&#39;s translation dialog shows, which a save there copies to shoppers. |  [optional] |
|**editorText** | **String** | The text the item editor&#39;s translation dialog shows. |  [optional] |
|**handProtected** | **Boolean** | True when either store holds a hand translation.  A batch skips this field and language. |  [optional] |
|**language** | **String** | The three-letter language code, such as CHI or JPN. |  [optional] |
|**source** | [**SourceEnum**](#SourceEnum) | Where shoppers&#39; text comes from now. |  [optional] |
|**text** | **String** | The text shoppers see in this language.  Absent when pending or none. |  [optional] |



## Enum: EditorSourceEnum

| Name | Value |
|---- | -----|
| HAND | &quot;hand&quot; |
| MACHINE | &quot;machine&quot; |
| NONE | &quot;none&quot; |



## Enum: SourceEnum

| Name | Value |
|---- | -----|
| HAND | &quot;hand&quot; |
| MACHINE | &quot;machine&quot; |
| PENDING | &quot;pending&quot; |
| NONE | &quot;none&quot; |






# OrderWorkflowTags


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accountsReceivableTags** | [**List&lt;OrderTag&gt;**](OrderTag.md) | Accounts receivable tags.  While the order is in accounts receivable the built-in tags (Bad Transaction, High Fraud Score, Test Order, Capture Authorization) are included.  Built-in tags are ignored on update.  At most one other tag may be specified and it must be configured on the accounts receivable tags screen. |  [optional] |
|**holdTags** | [**List&lt;OrderTag&gt;**](OrderTag.md) | Hold tags.  While the order is in hold the built-in tags (Bad Transaction, High Fraud Score, Test Order, Capture Authorization) are included.  Built-in tags are ignored on update.  At most one other tag may be specified and it must be configured on the hold tags screen. |  [optional] |
|**preorderTags** | [**List&lt;OrderTag&gt;**](OrderTag.md) | Preorder tags.  At most one tag may be specified and it must be configured on the preorder tags screen. |  [optional] |




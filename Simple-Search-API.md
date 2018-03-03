This page describes a proposed flow-library query API.

## GET /api/v1/search

Search for nodes and flow gists that match query parameters

### Parameters

The following query parameters are supported.

Parameter | Type | Description | Default Value 
----------|------|-------|--------------
term | string | text to search for in name, description and other fields | (empty)
page | integer | page to show (starting with page 1) | 1
per_page | integer | number of things to show per page | 18
view | full&#124;summary&#124;counts | return all information, only summary information, only total and count that match query | full
type | flow&#124;node&#124;all | show flows or nodes | all
sort | recent&#124;rating&#124;downloads | sort in descending order by recently added, user rating, and weekly downloads | recent

### Response






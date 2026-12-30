# \AlertAPI

All URIs are relative to *https://api.notefile.net*

| Method                                 | HTTP request                                      | Description |
| -------------------------------------- | ------------------------------------------------- | ----------- |
| [**GetAlerts**](AlertAPI.md#GetAlerts) | **Get** /v1/projects/{projectOrProductUID}/alerts | List alerts |

## GetAlerts

> GetAlerts200Response GetAlerts(ctx, projectOrProductUID).PageSize(pageSize).PageNum(pageNum).Cursor(cursor).MonitorUID(monitorUID).Execute()

List alerts

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/blues/notehub-go"
)

func main() {
	projectOrProductUID := "app:2606f411-dea6-44a0-9743-1130f57d77d8" // string | ProjectUID, e.g. `app:2606f411-dea6-44a0-9743-1130f57d77d8`, or one of the project's ProductUIDs.
	pageSize := int32(56) // int32 | How many results to return per page. (optional) (default to 1000)
	pageNum := int32(56) // int32 | Page number, starting at 1. Can't be combined with `cursor`. (optional) (default to 1)
	cursor := "cursor_example" // string | Read in ascending modification order. Start with `0` for the beginning, or a Unix time in microseconds (inclusive), e.g. now minus 30 days. To resume, pass back `next_cursor` or `X-Next-Cursor` unchanged; its `.N` suffix ensures no row repeats or is skipped. (optional)
	monitorUID := "monitorUID_example" // string | Return only this monitor's alerts. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.AlertAPI.GetAlerts(context.Background(), projectOrProductUID).PageSize(pageSize).PageNum(pageNum).Cursor(cursor).MonitorUID(monitorUID).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `AlertAPI.GetAlerts``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAlerts`: GetAlerts200Response
	fmt.Fprintf(os.Stdout, "Response from `AlertAPI.GetAlerts`: %v\n", resp)
}
```

### Path Parameters

| Name                    | Type                | Description                                                                                                     | Notes |
| ----------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------- | ----- |
| **ctx**                 | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.                                     |
| **projectOrProductUID** | **string**          | ProjectUID, e.g. &#x60;app:2606f411-dea6-44a0-9743-1130f57d77d8&#x60;, or one of the project&#39;s ProductUIDs. |

### Other Parameters

Other parameters are passed through a pointer to a apiGetAlertsRequest struct via the builder pattern

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |

**pageSize** | **int32** | How many results to return per page. | [default to 1000]
**pageNum** | **int32** | Page number, starting at 1. Can&#39;t be combined with &#x60;cursor&#x60;. | [default to 1]
**cursor** | **string** | Read in ascending modification order. Start with &#x60;0&#x60; for the beginning, or a Unix time in microseconds (inclusive), e.g. now minus 30 days. To resume, pass back &#x60;next_cursor&#x60; or &#x60;X-Next-Cursor&#x60; unchanged; its &#x60;.N&#x60; suffix ensures no row repeats or is skipped. |
**monitorUID** | **string** | Return only this monitor&#39;s alerts. |

### Return type

[**GetAlerts200Response**](GetAlerts200Response.md)

### Authorization

[personalAccessToken](../README.md#personalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

# RouteTransformSettings

## Properties

| Name          | Type                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Notes      |
| ------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| **Format**    | Pointer to **string** | How each event is shaped. Omitted sends the full event JSON. - &#x60;flatten&#x60;: the full event with nested keys flattened to one level - &#x60;simple&#x60;: an array of &#x60;{key, value, lat, lon, epoch}&#x60; objects, one per &#x60;body&#x60; field - &#x60;bridge&#x60;: the format the Azure IoT Central Device Bridge expects - &#x60;body&#x60;: only the note&#39;s &#x60;body&#x60; - &#x60;payload&#x60;: only the note&#39;s &#x60;payload&#x60;, as base64 text - &#x60;text&#x60;: &#x60;{\&quot;text\&quot;: \&quot;&lt;body as a JSON string&gt;\&quot;}&#x60; - &#x60;jsonata&#x60;: the output of &#x60;jsonata&#x60; | [optional] |
| **Jsonata**   | Pointer to **string** | JSONata expression whose output is delivered instead of the event, when &#x60;format&#x60; is &#x60;jsonata&#x60;. On proxy routes, it reshapes the request body.                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | [optional] |
| **JsonataIn** | Pointer to **string** | Proxy routes only: JSONata expression applied to a JSON response before it&#39;s returned to the Notecard, when &#x60;format&#x60; is &#x60;jsonata&#x60;.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | [optional] |

## Methods

### NewRouteTransformSettings

`func NewRouteTransformSettings() *RouteTransformSettings`

NewRouteTransformSettings instantiates a new RouteTransformSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRouteTransformSettingsWithDefaults

`func NewRouteTransformSettingsWithDefaults() *RouteTransformSettings`

NewRouteTransformSettingsWithDefaults instantiates a new RouteTransformSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFormat

`func (o *RouteTransformSettings) GetFormat() string`

GetFormat returns the Format field if non-nil, zero value otherwise.

### GetFormatOk

`func (o *RouteTransformSettings) GetFormatOk() (*string, bool)`

GetFormatOk returns a tuple with the Format field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFormat

`func (o *RouteTransformSettings) SetFormat(v string)`

SetFormat sets Format field to given value.

### HasFormat

`func (o *RouteTransformSettings) HasFormat() bool`

HasFormat returns a boolean if a field has been set.

### GetJsonata

`func (o *RouteTransformSettings) GetJsonata() string`

GetJsonata returns the Jsonata field if non-nil, zero value otherwise.

### GetJsonataOk

`func (o *RouteTransformSettings) GetJsonataOk() (*string, bool)`

GetJsonataOk returns a tuple with the Jsonata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJsonata

`func (o *RouteTransformSettings) SetJsonata(v string)`

SetJsonata sets Jsonata field to given value.

### HasJsonata

`func (o *RouteTransformSettings) HasJsonata() bool`

HasJsonata returns a boolean if a field has been set.

### GetJsonataIn

`func (o *RouteTransformSettings) GetJsonataIn() string`

GetJsonataIn returns the JsonataIn field if non-nil, zero value otherwise.

### GetJsonataInOk

`func (o *RouteTransformSettings) GetJsonataInOk() (*string, bool)`

GetJsonataInOk returns a tuple with the JsonataIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJsonataIn

`func (o *RouteTransformSettings) SetJsonataIn(v string)`

SetJsonataIn sets JsonataIn field to given value.

### HasJsonataIn

`func (o *RouteTransformSettings) HasJsonataIn() bool`

HasJsonataIn returns a boolean if a field has been set.

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

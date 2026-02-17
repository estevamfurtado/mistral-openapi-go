# ToolChoice1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to [**ToolTypes**](ToolTypes.md) |  | [optional] [default to FUNCTION]
**Function** | [**FunctionName**](FunctionName.md) |  | 

## Methods

### NewToolChoice1

`func NewToolChoice1(function FunctionName, ) *ToolChoice1`

NewToolChoice1 instantiates a new ToolChoice1 object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewToolChoice1WithDefaults

`func NewToolChoice1WithDefaults() *ToolChoice1`

NewToolChoice1WithDefaults instantiates a new ToolChoice1 object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ToolChoice1) GetType() ToolTypes`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ToolChoice1) GetTypeOk() (*ToolTypes, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ToolChoice1) SetType(v ToolTypes)`

SetType sets Type field to given value.

### HasType

`func (o *ToolChoice1) HasType() bool`

HasType returns a boolean if a field has been set.

### GetFunction

`func (o *ToolChoice1) GetFunction() FunctionName`

GetFunction returns the Function field if non-nil, zero value otherwise.

### GetFunctionOk

`func (o *ToolChoice1) GetFunctionOk() (*FunctionName, bool)`

GetFunctionOk returns a tuple with the Function field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunction

`func (o *ToolChoice1) SetFunction(v FunctionName)`

SetFunction sets Function field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



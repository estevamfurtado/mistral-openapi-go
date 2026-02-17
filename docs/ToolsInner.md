# ToolsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** |  | [optional] [default to "function"]
**Function** | [**Function**](Function.md) |  | 
**LibraryIds** | **[]string** | Ids of the library in which to search. | 

## Methods

### NewToolsInner

`func NewToolsInner(function Function, libraryIds []string, ) *ToolsInner`

NewToolsInner instantiates a new ToolsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewToolsInnerWithDefaults

`func NewToolsInnerWithDefaults() *ToolsInner`

NewToolsInnerWithDefaults instantiates a new ToolsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ToolsInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ToolsInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ToolsInner) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *ToolsInner) HasType() bool`

HasType returns a boolean if a field has been set.

### GetFunction

`func (o *ToolsInner) GetFunction() Function`

GetFunction returns the Function field if non-nil, zero value otherwise.

### GetFunctionOk

`func (o *ToolsInner) GetFunctionOk() (*Function, bool)`

GetFunctionOk returns a tuple with the Function field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunction

`func (o *ToolsInner) SetFunction(v Function)`

SetFunction sets Function field to given value.


### GetLibraryIds

`func (o *ToolsInner) GetLibraryIds() []string`

GetLibraryIds returns the LibraryIds field if non-nil, zero value otherwise.

### GetLibraryIdsOk

`func (o *ToolsInner) GetLibraryIdsOk() (*[]string, bool)`

GetLibraryIdsOk returns a tuple with the LibraryIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLibraryIds

`func (o *ToolsInner) SetLibraryIds(v []string)`

SetLibraryIds sets LibraryIds field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



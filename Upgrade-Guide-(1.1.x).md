# Ultimate DLC Toolkit - Upgrade Guide (To 1.1.x)
This short guide will cover the necessary steps for upgrading your version of Ultimate DLC toolkit to version 1.1.x, addressing the breaking changes and how they should be resolved. This guide is only required if upgrading from a previous version

# Breaking Changes  
We try to avoid breaking changes at all costs between non-major updates, but sometimes it is in the best interest of the asset for feature support or usability that we need to change, remove or replace API’s within the code base.
This means that importing an update that includes breaking changes can introduce compile time errors that need to be resolved manually. The aim of this guide to walk through each of those changes and how to resolve it.  
  
___
### IDRMProvider.IsDLCAvailable
* **API Type:** Member instance method
* **Change Type:** Modify method return type
* **Reason for change:** Aim to avoid user confusion, where it could be possible to misuse the API leading the user to believe the functionality is incorrect  

**Previous Signature:** `DLCAsync<bool> IsDLCAvailableAsync(IDLCAsyncProvider, string)`  
**Updated Signature:** `DLCAsync IsDLCAvailableAsync(IDLCAsyncProvider, string)`  

**Previous Usage:**
```cs
DLCAsync<bool> request = IDRMProvider.IsDLCAvailableAsync(...);

// Check if the DRM call was successful or not
bool didRequestComplete = request.IsSuccessful;

// Check if the DLC is actually available
bool isDlcAvailable = request.Result;
```
**Updated Usage:**
```cs
DLCAsync request = IDRMProvider.IsDLCAvailableAsync(...);

// Check if the DRM call was successful, and if the DLC is available. 
// If the DRM call failed, that error will be reflected in the `request.Status` property.
bool isDlcAvailable = request.IsSuccessful;
```

___
### DLC.IsDLCAvailable
* **API Type:** Member static method
* **Change Type:** Modify method return type
* **Reason for change:** Aim to avoid user confusion, where it could be possible to misuse the API leading the user to believe the functionality is incorrect  

**Previous Signature:** `DLCAsync<bool> IsAvailable(string)`  
**Updated Signature:** `DLCAsync IsAvailable(string)`  

**Previous Usage:**
```cs
DLCAsync<bool> request = DLC.IsAvailable(...);

// Check if the DRM call was successful or not
bool didRequestComplete = request.IsSuccessful;

// Check if the DLC is actually available
bool isDlcAvailable = request.Result;
```
**Updated Usage:**
```cs
DLCAsync request = DLC.IsAvailable(...);

// Check if the DRM call was successful, and if the DLC is available. 
// If the DRM call failed, that error will be reflected in the `request.Status` property.
bool isDlcAvailable = request.IsSuccessful;
```

___
### DLC.LocalDLCUniqueKeys
* **API Type:** Member static property
* **Change Type:** Replace property with method
* **Reason for change:** DLC Toolkit will now use a manifest file to store information about DLC known to the game at build time, which is included as a streaming asset file. The API is modified to now be async to support all platforms, and to use the manifest as the new source of the unique keys.

**Previous Signature:** `string[] LocalDLCUniqueKeys {get}`  
**Updated Signature:** `DLCAsync<string[]> FetchLocalDLCUniqueKeys()`  

**Previous Usage:**
```cs
// Get unique keys know about by the game
string[] uniqueKeys = DLC.LocalDLCUniqueKeys;
```
**Updated Usage:**
```cs
DLCAsync<string[]> request = DLC.FetchLocalDLCUniqueKeys();

// Wait for request to be completed in a coroutine
// Note - This will always complete instantly on all platforms except web (This step can be skipped on other platforms)
yield return request;

// Get the unique keys
string[] uniqueKeys = request.Result;
```

___
### DLC.RemoteDLCUniqueKeysAsync
* **API Type:** Member static property
* **Change Type:** Replace property with method
* **Reason for change:** Remain consistent with above local API for ease of use

**Previous Signature:** `DLCAsync<string[]> RemoteDLCUniqueKeysAsync {get}`  
**Updated Signature:** `DLCAsync<string[]> FetchRemoteDLCUniqueKeys()`  

**Previous Usage:**
```cs
// Get unique keys know about by the game
DLCAsync<string[]> request = DLC.RemoteDLCUniqueKeysAsync;

// Wait for complete in a coroutine
yield return request;

// Get unique keys
string[] uniqueKeys = request.Result;
```
**Updated Usage:**
```cs
DLCAsync<string[]> request = DLC.FetchRemoteDLCUniqueKeys();

// Wait for request to be completed in a coroutine
yield return request;

// Get the unique keys
string[] uniqueKeys = request.Result;
```

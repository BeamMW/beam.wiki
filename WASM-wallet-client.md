# Overview
WASM wallet client is a thin wrapper around Beam client library build into WASM using Emscripten toolchain. This wrapper allows to run BEAM wallet inside any browser supporting WebAssembly and it provides the regular [BEAM wallet API](Beam-wallet-protocol-API) to communicated with it from external(javascript) code.

# API
WASM wallet client module exports following classes:
* [WasmWalletClient](#WasmWalletClient) - the main object provides a set of static and member methods to control the wallet. It could be used to implement BEAM wallet as a browser extension
* [AppAPI](#AppAPI) - a proxy API object, it gives limited wallet API for external web applications, which want to work with BEAM wallet 
* [AppAPICallback](#AppAPICallback) - a callback object for applications, it allows the wallet to control the action which application want to perform.

# WasmWalletClient

## GeneratePhrase
```javascript
WasmWalletClient.GeneratePhrase()
```
Generates new seed phrase

### Return value
* seed phrase, a string of 12 words from the dictionary separated separated by `;`

### Example 
```javascript
 var phrase = Module.WasmWalletClient.GeneratePhrase()
 console.log('seed phrase is: ', phrase);
```

## IsAllowedWord
```javascript
WasmWalletClient.IsAllowedWord(word)
```
Checks if given word is in the dictionary of the words allowed to be used in seed phrases

### Parameters
* `word` : the word to be checked 

### Return value
* `true` if `word` is in the dictionary otherwise `false`

### Example 
```javascript
  if (Module.WasmWalletClient.IsAllowedWord('hurdle')) {
      console.log("Word is allowed");
  }
```

## IsValidPhrase
```javascript
WasmWalletClient.IsValidPhrase(phrase)
```
Validates given seed `phrase` 

### Parameters
* `phrase` : a string of the words separated by `;`

### Return value
* `true` if seed `phrase` is valid otherwise `false`


## ConvertTokenToJson
```javascript
WasmWalletClient.ConvertTokenToJson(token)
```
Converts given BEAM address to json

### Parameters
* `token` : address to to unpack data

### Return value
* json object with address parameters unpacked from given string

### Notes
* in beam address(token) is binary packed set the key-value parameters presented as `base58` string


## ConvertJsonToToken
```javascript
WasmWalletClient.ConvertJsonToToken(json)
```
Packs transaction parameters presented as JSON object into BEAM address

### Parameters
* `json` : parameters of the transaction

### Return value
* `base58` encoded string of packed parameters

## CreateWallet
```javascript
WasmWalletClient.CreateWallet(seedPhrase, database, password)
```
Create new wallet database

### Parameters
* `seedPhrase`: seed pharse for the wallet
* `database` : path to the database in IndexedDB
* `password` : password to the new wallet database

### Return value
* none

### Example 
```javascript
 let phrase = Module.WasmWalletClient.GeneratePhrase();
 Module.WasmWalletClient.CreateWallet(phrase, "/beam_wallet/wallet.db", "123");
```

## MountFS
```javascript
WasmWalletClient.MountFS(callback)
```
Asynchronously mounts WASM filesystem to the rool of IndexDB

### Parameters
* `callback` : mounting completion handler

### Return value
* none

### Notes
* This method should be called before any action which implies work with filesystem

### Example 
```javascript
 Module.WasmWalletClient.MountFS(function() {
   console.log("mounted");
   var walletClient = new Module.WasmWalletClient("/beam_wallet/wallet.db", "123", "eu-node01.masternet.beam.mw:8200");
 }
```

## DeleteWallet
```javascript
WasmWalletClient.DeleteWallet(database)
```
Deletes given wallet database from IndexDB

### Parameters
* `database` : path to the database file

### Return value
* none

### Notes
* Ensure that `MountFS()` has been called before

## IsInitialized
```javascript
WasmWalletClient.IsInitialized(database)
```
Ensures that database was created

### Parameters
* `database` : the path to the database

### Return value
* none

## CheckPassword
```javascript
WasmWalletClient.CheckPassword(database, password)
```
Tests if given password fits to the database

### Parameters
* `database` : path to the database
* `password` : password to test

### Return value
* `true` if password fits, otherwise `false`


## Constructor
```javascript
WasmWalletClient(database, password, nodeURL)
```
Creates new wallet client object

### Parameters
* `database` : path to encrypted database in browser's IndexDB
* `password` : password to the database
* `nodeURL` : URL to BEAM node to communicate with

### Return value
* object of the wallet client

### Notes
* wallet client can communicate with node over Web Sockets only, ensure that node located by `nodeURL` has WebSocket proxy enabled

### Example 
```javascript
 var walletClient = new Module.WasmWalletClient("/beam_wallet/wallet.db", "123", "eu-node01.masternet.beam.mw:8200");
```

## startWallet
```javascript
function startWallet()
```
Starts the wallet in the background thread

### Notes
* wallet client can communicate with node over Web Sockets only, ensure that node located by `nodeURL` has WebSocket proxy enabled

## stopWallet
```javascript
function stopWallet(callback)
```
Asynchronously stops the wallet running in the background

### Parameters
* `callback` : calls when wallet has stopped. In this callback it is safe to delete the wallet database

### Return value
* none

### Example 
```javascript
  wc.stopWallet(()=> {
    console.log("is running: " + wc.isRunning()) // false
  }
```

## isRunning
```javascript
function isRunning()
```
Checks if the wallet is running

### Parameters
* none

### Return value
* `true` if the wallet is running, `false` otherwise


## sendRequest
```javascript
function sendRequest(jsonRequest)
```
Sends [API](Beam-wallet-protocol-API) request to the wallet 

### Parameters
* `jsonRequest` : API request

### Return value
* none

### Notes
* to get response you have to [subscribe](#subscribe) before

### Example 
```javascript
 walletClient.sendRequest(JSON.stringify({
     jsonrpc: '2.0',
     id: 5,
     method: 'wallet_status'
 }));
```

## subscribe
```javascript
function subscribe(database, password, nodeURL)
```
Creates new wallet client object

### Parameters
* `database` : path to encrypted database in browser's IndexDB
* `password` : password to the database
* `nodeURL` : URL to BEAM node to communicate with

### Return value
* object of the wallet client

### Notes
* wallet client can communicate with node over Web Sockets only, ensure that node located by `nodeURL` has WebSocket proxy enabled

### Example 
```javascript
 var walletClient = new Module.WasmWalletClient("/beam_wallet/wallet.db", "123", "eu-node01.masternet.beam.mw:8200");
```

## unsubscribe
```javascript
function unsubscribe(database, password, nodeURL)
```
Creates new wallet client object

### Parameters
* `database` : path to encrypted database in browser's IndexDB
* `password` : password to the database
* `nodeURL` : URL to BEAM node to communicate with

### Return value
* object of the wallet client

### Notes
* wallet client can communicate with node over Web Sockets only, ensure that node located by `nodeURL` has WebSocket proxy enabled

### Example 
```javascript
 var walletClient = new Module.WasmWalletClient("/beam_wallet/wallet.db", "123", "eu-node01.masternet.beam.mw:8200");
```

## setSyncHandler
```javascript
function setSyncHandler(database, password, nodeURL)
```
Creates new wallet client object

### Parameters
* `database` : path to encrypted database in browser's IndexDB
* `password` : password to the database
* `nodeURL` : URL to BEAM node to communicate with

### Return value
* object of the wallet client

### Notes
* wallet client can communicate with node over Web Sockets only, ensure that node located by `nodeURL` has WebSocket proxy enabled

### Example 
```javascript
 var walletClient = new Module.WasmWalletClient("/beam_wallet/wallet.db", "123", "eu-node01.masternet.beam.mw:8200");
```

## setApproveSendHandler
```javascript
function setApproveSendHandler(database, password, nodeURL)
```
Creates new wallet client object

### Parameters
* `database` : path to encrypted database in browser's IndexDB
* `password` : password to the database
* `nodeURL` : URL to BEAM node to communicate with

### Return value
* object of the wallet client

### Notes
* wallet client can communicate with node over Web Sockets only, ensure that node located by `nodeURL` has WebSocket proxy enabled

### Example 
```javascript
 var walletClient = new Module.WasmWalletClient("/beam_wallet/wallet.db", "123", "eu-node01.masternet.beam.mw:8200");
```

## setApproveContractInfoHandler
```javascript
function setApproveContractInfoHandler(database, password, nodeURL)
```
Creates new wallet client object

### Parameters
* `database` : path to encrypted database in browser's IndexDB
* `password` : password to the database
* `nodeURL` : URL to BEAM node to communicate with

### Return value
* object of the wallet client

### Notes
* wallet client can communicate with node over Web Sockets only, ensure that node located by `nodeURL` has WebSocket proxy enabled

### Example 
```javascript
 var walletClient = new Module.WasmWalletClient("/beam_wallet/wallet.db", "123", "eu-node01.masternet.beam.mw:8200");
```

## createAppAPI
```javascript
function createAppAPI(appid, appname, callback)
```
Asynchronously creates new application wallet API for given application

### Parameters
* `appid` : ID of the application
* `appname` : the name of the app
* `callback` : the callback with API object in the case of success

### Example 
```javascript
 console.log("calling API...");
 wc.createAppAPI("appid", "appname", (api)=>{
    api.setHandler((r)=> {
       console.log("API response: " + r)
    })
    api.callWalletApi(JSON.stringify({
       jsonrpc: '2.0',
        id: 5,
        method: 'wallet_status'
    }));        
 });
```

# AppAPI
## callWalletApi
## setHandler

# AppAPICallback
## sendApproved
## sendRejected
## contractInfoApproved
## contractInfoRejected

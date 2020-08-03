Beam wallet service allows to implement lightweight wallets using BEAM API.

## How to build

Wallet service and related projects are supposed to be run on Linux only. It is possible to build everything for Windows and using Windows but it is not oficially supported. Releases are also provided only for Linux.

1. Install required tools to build the generic BEAM project. Refer [BEAM build instructions](https://github.com/BeamMW/beam/wiki/How-to-build) for detals. For example if you're using Ubuntu 18.04 Desktop you need to execute steps `1. Install dependencies` & `2. Install cmake` from the `Ubuntu 18.04 Desktop` section.

2. Install golang. You need at least v1.13.0 to build the project. If the relevant package is provided with your OS it is better to use it. For example `sudo dnf install golang` on Fedora. If your OS doesn't not provide recent golang packages (like Ubuntu 18.04) use instructions [from the official website](https://golang.org/doc/install).

3. Clone the repository

    ```
    git clone https://github.com/BeamMW/wallet-service.git
    ```

4. Checkout the necessary branch. We use the `master` branch for development. To be able to connect to the testnet you have to checkout the `testnet` branch. To be able to connect to the mainnet you have to checkout the `mainnet` branch.

    ```
    cd wallet-service
    git checkout testnet
    ```

5. Init submodules
    
    ```
    git submodule update --init --recursive
    ```

6. Build `wallet-service` & `sbbs-monitor`. Use build commands from the [BEAM build instructions](https://github.com/BeamMW/beam/wiki/How-to-build) according to your OS. 

    For example for Fedora
    ```
    cmake -DCMAKE_BUILD_TYPE=Release . && make -j4
    ```

    For Ububtu 18.04 Desktop
    ```
    export CC=gcc-8 && export CXX=g++-8
    cmake -DCMAKE_BUILD_TYPE=Release && make -j4
    ```

    After the build process completes you would have `wallet-service(-testnet/-masternet)` & `sbbs-monitor(-testnet/-masternet)` binaries in the `wallet-service/service` folder. Mainnet binaries do not have the `-BRANCHNAME` postfix.

7. Build `service-balancer`

   ```
   cd service-balancer && go build && cd ..
   ```

    After the build process completes you would have the `service-balancer` binary in the `wallet-service/service-balancer` folder. N.B. At the moment manual builds do not add `-masternet/-testnet` postfix to the `service-balancer` executable.

## Prebuilt binaries

You can get the latest prebuilt wallet service binaries here.

1. Testnet

   * https://builds.beam-mw.com/files/testnet/latest/Release/linux/service-balancer-testnet.tar.gz
   * https://builds.beam-mw.com/files/testnet/latest/Release/linux/wallet-service-testnet.tar.gz
   * https://builds.beam-mw.com/files/testnet/latest/Release/linux/sbbs-monitor-testnet.tar.gz

2. Masternet

   * https://builds.beam-mw.com/files/masternet/latest/Release/linux/service-balancer-masternet.tar.gz
   * https://builds.beam-mw.com/files/masternet/latest/Release/linux/wallet-service-masternet.tar.gz
   * https://builds.beam-mw.com/files/masternet/latest/Release/linux/sbbs-monitor-masternet.tar.gz

## Deployment

At the moment it is advised to use our public API enpoints until the deployment procedure is stabilized and made public. Docker would be available as well as the detailed deployment guide. 

## <a name="how-to-try">How to try</a>

Currently the Wallet Service is deployed for masternet & testnet and provides the following public Service Balancer endpoints

1. Testnet

   wss://web-wallet-testnet.beam.mw/ws

2. Masternet

   wss://web-wallet-masternet.beam.mw/ws

## API Guide

Wallet service exposes its API only via JSONRpc v2.0 over WebSockets. To access the API you should

1. Login to the balancer and get the API enpoint. Check the [how to try section](#how-to-try) for the list of our public balancer endpoints.
2. Communicate with the API enpoint using the Wallet Service API.

Too keep user 'secrets' at the user's side Wallet Service doesn't ask for the seed phrase. Instead it expects the client to implement a set of methods that deal with secrets/outputs creation/signing, i.e. user-side keykeeper. We provide default WebAssembly implementation of the keykeeper for JS/Web usage. Check the [key keeper](#wasm-key-keeper) section for details.

### Service Balancer API

Service Balancer API provides the following methods:

- [login](#login)
- [logout](#logout)
- [subscribe](#subscribe)
- [unsubscribe](#unsubscribe)

In addition to the Web Sockets API Service Balancer provides the following HTTP(S) endpoints:

- [/](#balancer-hello)
- [/status](#balancer-status)

### login

Login to the service balancer and get the wallet service endpoint

```json
<--
{
    "jsonrpc": "2.0",
    "id": "123",
    "method": "login",
    "params":
    {
        "WalletID": "wallet id",
        "SbbsAddress": "",
        "SbbsAddressPrivate": ""
    }
}
```
 * WalletID - wallet id, get it from `keykeeper.getWalletID` method based on the generated seed 
 * SbbsAddress - reserved for future use, leave empty for now
 * SbbsAddressPrivate - reserved for future use, leave empty for now
  
```json
-->
{
    "jsonrpc": "2.0",
    "id": "123",
    "result": {
        "endpoint": "web-wallet-testnet.beam.mw?service=30000"
    }
}
```
   * endpoint - returns wallet service endpoint used to access Walet Service API & Beam Wallet API. You should manually append the web socket protocol prefix `wss://` in front of it.

### subscribe

Subscribe to the BBS address notifications to be notified about incoming transaction. Reserved for future use

### unsubscribe

Unsubsribe from the BBS address notifications. Reserved for future use

**<a name="balancer-hello">balancer root (/)</a>**

Just a 'hello world' endpoint. Returns the `Hello! This is the wallet service balancer` string. It is intended to be used for alive checks.

**<a name="balancer-status">/status</a>**

Status endpoint. Returns json with the internal service balancer methods.

```
/status?secret=secret
```

Expects secret (password) to be provided. Secret is configured in the balancer's `config.json` file. For testent & masternet this endpoint is public and can be accessed by anyone:

   * https://web-wallet-testnet.beam.mw/status?secret=secret
   * https://web-wallet-masternet.beam.mw/status?secret=secret

### Wallet Service API

Wallet Service API provides the following methods:

- [create_wallet](#create_wallet)
- [open_wallet](#open_wallet)
- [change_password](#change_password)
- [calc_change](#calc_change)
- [release](#release)
- [ping](#ping)
- [Wallet API methdos](#wallet-api-methods)

Wallet service expect a set of keykeper-related methods to be implemented by the client. Check the [Wallet Service Client keykeeper methods](#keykeeper-client-metods) for details.

### create_wallet 

Create new wallet

```json
<--
{
    "jsonrpc": "2.0",
    "id": "123",
    "method": "create_wallet",
    "params":
    {
        "pass": "wallet password",
        "ownerkey": "wallet owner key",
    }
}
```
 * pass - initial wallet password
 * ownerkey - wallet owner key, get it from key keeper

```json
-->
{
    "jsonrpc": "2.0",
    "id": "123",
    "result": "wallet id"
}
```
   * result - returns wallet id used to identify the wallet in other API calls   
    
### open_wallet

Open wallet with the given ID and password.


```json
<--
{
    "jsonrpc": "2.0",
    "id": "123",
    "method": "open_wallet",
    "params":
    {
        "id": "<wallet ID>",
        "pass": "<wallet password>"
    }
}
````
   * id - wallet id returned by the [create_wallet](#create_wallet) method or by the `keykeeper.getWalletID` method
   * pass - wallet password used to create wallet

```json
-->
{
    "jsonrpc": "2.0",
    "id": "123",
    "result": "adc18c1afbb74674b5853fb4350df70a"
}
```
   * result - unique session id. Reserved for the future use

### change_password

Change wallet password. Wallet must be already opened when this method is called.

```json
<--
{
    "jsonrpc": "2.0",
    "id": "123",
    "method": "change_password",
    "params":
    {
        "new_pass": "new password"
    }
}
````
   * new_pass - new wallet password


```json
-->
{
    "jsonrpc": "2.0",
    "id": "123",
    "result": "done"
}
```
   * result - "done" on success

### release

Close (release) the currently opened wallet. Usually it is not necessary to call this method. Wallet would be automatically closed as soon as the web socket connection is released.

```json
<--
{
    "jsonrpc": "2.0",
    "id": "123",
    "method": "release"
}

````
   This method does not have any parameters. 

```json
-->
{
    "jsonrpc": "2.0",
    "id": "123",
    "result": "done"
}
```
   * result - "done" on success

### calc_change

Service method used to calculate change for the given transaction amount

```json
<--
{
    "jsonrpc": "2.0",
    "id": "123",
    "method": "calc_change",
    "params":
    {
        "amount": 100
    }
}
```
   * amount - transaction amount in groth

```json
-->
{
    "jsonrpc": "2.0",
    "id": "123",
    "result": {
        "change": 499999900,
        "change_str": "499999900"
    }
}
```
   * change - transaction change in groth
   * change_str - string representation of the `change` parameter

### ping

Just a convenience ping (are you alive?) method. It is recommended not to use this method but to rely on the underlying websocket infrastructure which already implements ping-pong control frames.

```json
<--
{
    "jsonrpc": "2.0",
    "id": "123",
    "method": "ping"
}

````
   This method does not have any parameters. 

```json
-->
{
    "jsonrpc": "2.0",
    "id": "123",
    "result": "pong"
}
```
   * result - "pong" on success

### <a name="wallet-api-methods">wallet API methods</a>

Wallet service also implements all the BEAM Wallet Protocol API methods. Please consult the [Beam wallet protocol API](https://github.com/BeamMW/beam/wiki/Beam-wallet-protocol-API) section for details.

### <a name="wasm-key-keeper">WebAssembly Keykeeper</a>

[Get latest testnet version](https://builds.beam.mw/testnet/2020.06.16/MinSizeRel/wasm/wasm-key-keeper.tar.gz)

#### Keykeeper initialization example:

```html
<!DOCTYPE html>
<html>
<script src='wasm-key-keeper.js'></script>
<script type="text/javascript">
	Module().then((Module) => console.log(`Key Keeper module successfully loaded.`))
</script>
</html>
```

#### <a name="keykeeper-client-metods">Wallet Service client keykeeper methods</a>

- [get_kdf](#keykeeper-methods)
- [get_slots](#keykeeper-methods)
- [create_output](#keykeeper-methods)
- [sign_receiver](#keykeeper-methods)
- [sign_sender](#keykeeper-methods)
- [sign_split](#keykeeper-methods)

These methods are supported by the default WASM keykeeper. Wallet Service Client should just implement a simple proxy:

```html
<!DOCTYPE html>
<html>
<script src='wasm-key-keeper.js'></script>
<script type="text/javascript">
    Module().then((Module) => {
        var connection = null;
        var endpoint = 'ws://url-to-service';
        var seed = Module.KeyKeeper.GeneratePhrase();
	var keykeeper = new Module.KeyKeeper(seed);
        connection = new WebSocket(endpoint);
        connection.onmessage = e =>  {
	    var data = JSON.parse(e.data);
            if(data.method) {
	        var res = keykeeper.invokeServiceMethod(e.data);
		connection.send(res);
	    }
       }
    })
</script>
</html>
```

- [getOwnerKey](#keykeeper-methods) - get owner key from password
- [ConvertTokenToJson](#keykeeper-methods) - get token data
- [getSendToken](#keykeeper-methods) - generate token from sbbsAddressHex, identityStrHex, amountBase64
- [getWalletID](#keykeeper-methods) - get wallet id
- [GeneratePhrase](#keykeeper-methods) - generate seed phrase
- [IsValidPhrase](#keykeeper-methods) - seed phrase validation


#### Minimal Wallet implementation:

[Example](https://github.com/BeamMW/wallet-service/blob/b145fc67c61dae61706e91f35b89c2946fa89e0d/service/client/index.html)



## Reference Wallet Implementation

We provide the reference web wallet implementation that combines all the described APIs together and yields the working chrome extension. 

* Check out the [web-wallet repository](https://github.com/BeamMW/web-wallet) for the source code

* Install the testnet [chrome extension](https://chrome.google.com/webstore/detail/beam-web-wallet-testnet/ilhaljfiglknggcoegeknjghdgampffk?hl=en) 
# Install

``` bash
npm install pkijs
```

# Use

See the [library overview](TODO) for getting started with using PKI.js.

# Crypto
Using PKIjs on node.js requires the use of a [WebCrypto](TODO) polyfill for any cryptographic functions. If you are not using any of PKIjs's cryptographic functionality (such as validating certificate chains) you do not need to install a WebCrypto polyfill; however, you will see this error:

> TODO: error

In order to install and configure WebCrypto and node.js follow these steps:

## Install a WebCrypto Polyfill

``` bash
npm install node-webcrypto-ossl
```

Note: other polyfills may or may not work. PKI.js is tested with `node-webcrypto-ossl` and it is the only supported WebCrypto polyfill.

## Install a CryptoEngine in PKI.js

``` js
// include PKI.js
const pkijs = require("pkijs");
const CryptoEngine = pkijs.CryptoEngine;

// create CryptoEngine
const WebCrypto = require("node-webcrypto-ossl");
const webcrypto = new WebCrypto();

// Set CryptoEngine
pkijs.setEngine("newEngine", webcrypto, new CryptoEngine({
    name: "",
    crypto: webcrypto,
    subtle: webcrypto.subtle
}));
```

# Babel

Note that due to the use of `include` statements, all node.js code is compiled with Babel. Should you need to debug the PKIjs code, note that you will be viewing the output of the build files, and not the raw source itself.


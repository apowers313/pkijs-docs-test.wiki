This page describes the most basic usages of the `Certificate` class, which is the most commonly used class in PKIjs. For more advanced usages, see the [examples](TODO) or read the source code.

# Basic Use
The `Certificate` class is essentially an object that has been parsed by the ASN.1 parser. The constructor of a `Certificate` expects a parsed ASN.1 structure. Thus, the most common design pattern for creating a `Certificate` is:

``` js
const asn1js = require("asn1js");
const pkijs = require("pkijs");
const Certifciate = pkijs.Certificate;

const asn1 = asn1js.fromBER(attCert);
const certificate = new Certificate({ schema: asn1.result });
```

# Understanding ASN.1 Structures
The properties on the certificate represent the ASN.1 properties that were parsed. For example if the certificate contains an `issuer` or `subject`, they could be accessed by (TODO). In order to understand the ASN.1 structures in the certificate, see the [ASN.1 documentation](TODO).

# Helper Methods
There are also a small number of helper methods on the certificate:

* `verify` - Ensures that the certificate is correct. Requires that a root of trust has been installed that the certificate chain will validate to, otherwise an exception will be thrown. See the [documentation for verify](https://apowers313.github.io/pkijs-docs-test/class/src/Certificate.js~Certificate.html#instance-method-verify) for more details.
* `getPublicKey` - Returns a Promise that resolves to the public key of the certificate in an ArrayBuffer(?) format. See the [documentation for verify](https://apowers313.github.io/pkijs-docs-test/class/src/Certificate.js~Certificate.html#instance-method-getPublicKey) for more details.
* ... TODO ...

# Using Certificates
Once a certificate has been created, it can be used in combination with the following classes for various use cases:

* `CertificateChainValidationEngine` - Validates a certificate against a provided certificate chain. See [this example](TODO) or the [documentation for CertificateChainValidationEngine](https://apowers313.github.io/pkijs-docs-test/class/src/CertificateChainValidationEngine.js~CertificateChainValidationEngine.html)
* ... TODO: other fun things to do with certificates ...
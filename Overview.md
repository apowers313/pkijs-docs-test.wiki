Public Key Infrastructure (PKI) is the basis of how identity and key management is performed on the web today. PKIjs is a pure JavaScript library implementing the formats that are used in PKI applications. It is built on WebCrypto ([Web Cryptography API](https://www.w3.org/TR/WebCryptoAPI/)) which provides all the cryptographic functions and [ASN1js](https://github.com/PeculiarVentures/ASN1.js) which provides all the [ASN.1](https://en.wikipedia.org/wiki/Abstract_Syntax_Notation_One) (BER, DER, etc.) encoding, decoding and data structures.

# Getting Started
PKIjs runs in both the browser and on node.js. To get started with installing and configuring PKIjs see one of the following:

* Getting Started: browser (TODO)
* [Getting Started: node.js](https://github.com/apowers313/pkijs-docs-test/wiki/Getting-Started:-node.js)

# Library Overview
PKIjs is a collection of helper classes for interpreting, verifying, and otherwise using x.509 certificates. Obviously the most important class in this library is the `Certificate` class, which implements a specific certificate. To get started with Certificates, read the [introduction to the Certificate class](https://github.com/apowers313/pkijs-docs-test/wiki/Certificate-Class-Intro).

There is much more to PKI than just certificates, and so there are many, many more classes than just `Certificate`, such as [CertificateRevocationList](https://apowers313.github.io/pkijs-docs-test/class/src/CertificateRevocationList.js~CertificateRevocationList.html), [CertificateChainValidationEngine](https://apowers313.github.io/pkijs-docs-test/class/src/CertificateChainValidationEngine.js~CertificateChainValidationEngine.html), and (TODO: what are the most used classes?). Each class in the library is directly related to the RFC that describes it (a complete listing can be found [here](https://github.com/PeculiarVentures/PKI.js/blob/master/src/README.MD)). In the event that it's not immediately obvious what a class does, reading the RFC is a good place to start.

Due to the tight relationship between the classes and ASN.1, every class in the library has a common set of helper methods that enable moving back and forth between ANS.1. The methods that are common to every class are:

* `defaultValues` - Defines the defaultValues for the class and is used internally at construction time to set the default values. If you are wondering about the default values for a specific class, this is a good place to start.
* `schema` - Defines the ASN.1 schema that is used for the class. Not typically used outside the class.
* `fromSchema`
* `toSchema`
* `toJSON` - Converts the class to a JSON object (?)



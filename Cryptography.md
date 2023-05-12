

## crypto primitives

### 1 one way hash (i.e md5/sha1)

### 1 hmac, salt hash
```js
// client1
let pass = 'secret';
let data = { value: 100}
let hmac = calculateSha256(pass, data);
// client2
let pass = 'secret'; // both know the same secret
let data = { value: 100}; // received
let expectedHmac = 0xAA; // received
let isValidHMac = calculateSha256(pass, data) == expectedHmac;
```



### 2 symmetric encryption (i.e. AES) 

### 3 asymmetric encryption, PKI (i.e. RSA, ECC) 
usually applied only to symmetric secret key \

### 3.1 RSA private signatures
let {privKey, pubKey} = generateRSAKeyPair();
let sigData = rsaSign(privKey, data) 
let signatureValid = checkSigner(pubKey, sigData)

### 3.2 RSA public key encryption
let {privKey, pubKey} = generateRSAKeyPair();
let encryptedData = rsaEncrypt(publicKey, data);
let decryptedData = rsaDecrypt(privateKey, encryptedData);

### 3.3 ECC private signatures
same as RSA, you can use anything as a privateKey

### 4 shamir's key split (n of m);  
f(slitKey, 5, 2) -> [key1,key2,key3,key4,key5] ; -> only 2 keys are needed so that key2, key3 -> slitKey \

### 4.1 shamir's threshold key signatures 
f(slitKey, 5, 2) -> [key1,key2,key3,key4,key5] ; 2 keys are needed \
sign(key1, sign(key2, data)) == sign(originalKey, data) \
https://www.jcraige.com/threshold-bls-signatures \
https://academy.binance.com/en/articles/threshold-signatures-explained 

### 5 diffie-hellman ( tempKey generation based on 2 public keys ) \]
### 5.1 X3DH - Triple Diffie Hellman 

### 6 zero knowledge proofs (very limited) 

### 7 double-ratchet ( temp keychain with forward\backward security) 
https://www.youtube.com/watch?v=9sO2qdTci-s&t=1s \
https://nfil.dev/coding/encryption/python/double-ratchet-example/

### 8 BFT 
IBFT https://arxiv.org/pdf/2002.03613.pdf

## Other 

rsa sign and validate demo app
https://kjur.github.io/jsrsasign/sample/sample-rsasign.html

rsa signature vs encryption
https://www.cs.cornell.edu/courses/cs5430/2015sp/notes/rsa_sign_vs_dec.php


## Elliptic Curve Cryptography explanation (ECC)
https://blog.boot.dev/cryptography/elliptic-curve-cryptography \
https://arstechnica.com/information-technology/2013/10/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/2/ \
No way to encrypt with public key https://crypto.stackexchange.com/questions/45040/can-elliptic-curve-cryptography-encrypt-with-public-key-and-decrypt-with-private \
No way to encrypt with public key  https://crypto.stackexchange.com/questions/72318/is-there-any-asymmetric-encryption-algorithm-for-eliptic-curvesecp256k1-withou?noredirect=1&lq=1 \
ECIES way to encryp with public key (exotic?) https://en.wikipedia.org/wiki/Integrated_Encryption_Scheme
ECIES https://www.nominet.uk/how-elliptic-curve-cryptography-encryption-works/ \
ECDH encrypt/decrypt https://stackoverflow.com/questions/29721721/cms-encrypt-using-ecdh-key?noredirect=1&lq=1


## cryto tricks

Rotate key pairs via onchain rollups https://blog.ceramic.network/key-revocation-in-self-certifying-protocols/

Partially hashed passwords (one time passwords via hash chain) https://github.com/didkovsky/phpwd

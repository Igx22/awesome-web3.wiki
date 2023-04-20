# DeFi

Uniswap V3 concentrated liquidity
- [https://mirror.xyz/revertfinance.eth/pUufXuRkUHjrV_oq0bq2sunvQ0hz7u529jWDKlQnm-Q](https://mirror.xyz/revertfinance.eth/pUufXuRkUHjrV_oq0bq2sunvQ0hz7u529jWDKlQnm-Q)
- Paradigm’s article explaining uni-v3 -[https://www.paradigm.xyz/2021/05/liquidity-mining-on-uniswap-v3](https://www.paradigm.xyz/2021/05/liquidity-mining-on-uniswap-v3)
- Youtube discussion - [https://www.youtube.com/watch?v=52LeGSR2iNs](https://www.youtube.com/watch?v=52LeGSR2iNs)


# cryptography

## crypto primitives
### 1 one way hash (i.e md5/sha1), salt hash, hmac \

### 2 symmetric encryption (i.e. AES) \

### 3 asymmetric encryption, PKI (i.e. RSA, ECC) \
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

### 4 shamir's key split (n of m);  \
f(slitKey, 5, 2) -> [key1,key2,key3,key4,key5] ; -> only 2 keys are needed so that key2, key3 -> slitKey \
### 4.1 shamir's threshold key signatures \
f(slitKey, 5, 2) -> [key1,key2,key3,key4,key5] ; 2 keys are needed \
sign(key1, sign(key2, data)) == sign(originalKey, data)
https://www.jcraige.com/threshold-bls-signatures

### 5 diffie-hellman ( tempKey generation based on 2 public keys ) \
### 5.1 X3DH - Triple Diffie Hellman \

### 6 zero knowledge proofs (very limited) \

### 7 double-ratchet ( temp keychain with forward\backward security) \

### 8 BFT \
IBFT https://arxiv.org/pdf/2002.03613.pdf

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

# node.js & js

Tier1 Paid Course https://codewithmosh.com/p/the-complete-node-js-course

JS Language Docs https://javascript.info/

NPM Basics https://nodesource.com/blog/an-absolute-beginners-guide-to-using-npm/

ORMs https://blog.logrocket.com/node-js-orms-why-shouldnt-use/


node library stack for microservices
https://traveling-coderman.net/code/node-architecture/introduction/

typescript unit tests and assertions and mocks done right
https://www.testim.io/blog/mocha-for-typescript-testing/

assertions with chai
https://stackoverflow.com/questions/21396524/what-is-the-difference-between-assert-expect-and-should-in-chai

Js Map and Typescript Map https://timmousk.com/blog/typescript-map/

# typescript

Basics https://learnxinyminutes.com/docs/typescript/

Typescript Language Docs https://www.typescriptlang.org/docs/handbook/intro.html

TS best practices https://itnext.io/mastering-typescript-21-best-practices-for-improved-code-quality-2f7615e1fdc3#4740

NodeJS VM for Typescript https://github.com/TypeStrong/ts-node

default parameters and optional parameters https://www.typescripttutorial.net/typescript-tutorial/typescript-default-parameters/

re-throw an exception
https://stackoverflow.com/questions/42754270/re-throwing-exception-in-nodejs-and-not-losing-stack-trace

parseInt vs Number()\
1 https://thisthat.dev/number-constructor-vs-parse-int/ \
2 https://journal.artfuldev.com/what-you-risk-when-using-number-to-parse-an-integer-from-a-string-in-typescript-ee5c4d2f484d

Convert callback to a promise
https://zellwk.com/blog/converting-callbacks-to-promises/#:~:text=To%20convert%20a%20callback%20into,need%20to%20return%20a%20promise.&text=You%20run%20the%20code%20with,..%20%7D)%20%7D)%20%7D


a || b  VS a ?? b
https://indepth.dev/posts/1300/double-question-marks-typescript-3-7-nullish-coalescing

utils.promisify
1 https://www.freecodecamp.org/news/write-your-own-promisify-function-from-scratch/ \
2 https://stackoverflow.com/questions/44540022/is-there-any-way-to-inherit-method-signature-with-util-promisify-on-typescript \
3 https://dev.to/_gdelgado/implement-a-type-safe-version-of-node-s-promisify-in-7-lines-of-code-in-typescript-2j34 \


# solidity

## Solidity Tier1

Basics https://learnxinyminutes.com/docs/solidity/

Code Examples https://solidity-by-example.org/

Language Docs https://docs.soliditylang.org/en/v0.8.11/introduction-to-smart-contracts.html

Tier1 Lessons (Free) 

Solidity 0.5 https://www.youtube.com/playlist?list=PLO5VPQH6OWdULDcret0S0EYQ7YcKzrigz

Solidity 0.8 new features https://www.youtube.com/playlist?list=PLO5VPQH6OWdVQwpQfw9rZ67O6Pjfo6q-p

Tier1 Lessons (<100usd) https://www.udemy.com/course/blockchain-developer/


upgradable contracts https://docs.openzeppelin.com/upgrades-plugins/1.x/api-hardhat-upgrades

## Solidity Tier2

Tier1 Lessons  (<100usd) https://www.udemy.com/course/advanced-solidity-understanding-and-optimizing-gas-costs/?src=sac&kw=advanced+solidity

Tier1 Lessons  (<100usd)  https://www.udemy.com/course/advanced-solidity-yul-and-assembly/?src=sac&kw=advanced+solidity

Lessons (<8k usd) https://www.rareskills.io/

Solidity iterable mapping with efficient CRUD (add/update/remove/iterate)
1 https://medium.com/robhitchens/solidity-crud-part-1-824ffa69509a
2 https://medium.com/robhitchens/solidity-crud-part-2-ed8d8b4f74ec



# ethereum

Consensus Docs https://github.com/ethereum/consensus-specs

ercrecover, eth private key signing (EIP-712, personal_sign)
https://soliditydeveloper.com/ecrecover

public key recovery from a message signature, 
https://bitcoin.stackexchange.com/questions/38351/ecdsa-v-r-s-what-is-v


EIP-712 Typed structured data hashing and signing https://eips.ethereum.org/EIPS/eip-712#abstract \
EIP-712 example https://github.com/ethereum/EIPs/blob/master/assets/eip-712/Example.js \
json wallet https://docs.ethers.org/v6/api/wallet/#-json-wallets \
create a json wallet from seed https://gist.github.com/aggre/56c412a3292a55ef61bbe66d615c4735 \
keystore.json https://ethereum.stackexchange.com/questions/132817/hardhat-contract-deploy-fails-when-using-encrypted-json \
create an eth private key programmatically https://ethereum.stackexchange.com/questions/82926/how-to-generate-a-new-ethereum-address-and-private-key-from-a-command-line \

ethereum transaction https://ethereum.org/en/developers/docs/transactions/



# web3

Metamask API https://docs.metamask.io/guide/rpc-api.html

Metamask API Playground https://metamask.github.io/api-playground/api-documentation/


On why DeFi is not reliable
https://medium.com/@danielque/defi-dependency-hell-meets-finance-b9c3acd44d68

## web3 and decentralization


web3 and decentralization https://ethereum.org/en/developers/docs/web2-vs-web3/

### The system hierarchy of limitations

1. single server / monolith client-server application :  app server + db

2. distributed architecture \
    cassandra: CAP; fight network partitins; no single point of failure; \
    here we do loose: exactly once delivery, ordering \
    here we tend to build eventually consistent systems

3. decentralization = distributed + NO TRUST \
    building blocks: DHT (bittorent, ipfs), Blockchain (Consus), SmartContract, GameTheory + Quorum (PoS) + crypto primitives

# bizdev

Tier1 crypto startup school (Free) https://a16z.com/crypto-startup-school/

# blockchain

## blockchain Tier1

BlockChain Basics 1 https://medium.com/techskill-brew/what-is-blockchain-technology-part-1-blockchain-basics-e44847198c94

BlockChain Basics 2 https://medium.com/techskill-brew/what-is-a-block-in-the-blockchain-part-2-blockchain-basics-53ad20c766cc

BlockChain Basics 3 https://medium.com/techskill-brew/hash-functions-in-blockchain-part-3-blockchain-basics-c3a0286064b6

BlockChain Basics 4 https://medium.com/techskill-brew/types-of-blockchain-part-4-blockchain-basics-c0b2e40c1780

BlockChain Basics 5 https://medium.com/techskill-brew/merkle-tree-in-blockchain-part-5-blockchain-basics-4e25b61179a2

BlockChain Basics Cryptography https://medium.com/techskill-brew/cryptography-in-blockchain-part-6-blockchain-basics-129ec058c574

BlockChain Basics Proof Of Work https://medium.com/techskill-brew/proof-of-work-in-blockchain-part-7-blockchain-basics-d96e38cb85af

BlockChain Basics Proof Of Stake https://medium.com/techskill-brew/proof-of-stake-or-pos-in-blockchain-part-8-blockchain-basics-32d461232e1c

Tier1 How bitcoin works (Russian) https://vas3k.blog/blog/blockchain/

Tier1 How ethereum works (Russian) https://vas3k.ru/blog/ethereum/

Tier1 Lessons (with Heavy money focus) - Blockchain And money https://www.youtube.com/playlist?list=PLUl4u3cNGP63UUkfL0onkxF6MYgVa04Fn

## blockchain Tier2

Sharding Intro https://medium.com/nearprotocol/the-authoritative-guide-to-blockchain-sharding-part-1-1b53ed31e060

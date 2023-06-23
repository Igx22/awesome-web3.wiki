# Frontend

React Frameworks for ethers
https://wagmi.sh/


# Backend

## Evm


EIP-1271 Standard Signature Validation Method for Contracts
https://eips.ethereum.org/EIPS/eip-1271

ERC-191: Signed Data Standard
https://eips.ethereum.org/EIPS/eip-191

EIP-712: Typed structured data hashing and signing
https://eips.ethereum.org/EIPS/eip-712


Ethereum ECC signature is a determenistic thing
https://github.com/MetaMask/metamask-extension/issues/6180

## Ethers


ethers call smartcontract 
https://ethereum.stackexchange.com/questions/127254/how-to-interact-with-a-smart-contract-with-ethers-js \
https://ethereum.stackexchange.com/questions/99565/how-to-read-public-variable-from-contract-using-ethers-js

ethers provider docs
https://docs.ethers.org/v5/single-page/#/v5/api/providers/provider/-%23-Provider

ethers catch multiple events
https://ethereum.stackexchange.com/questions/132617/how-to-catch-multiple-events-from-a-single-function-in-the-hardhat-framework

ethers encode struct manually for abi encode
https://ethereum.stackexchange.com/questions/143741/encode-struct-in-ethers-to-pass-to-a-dynamic-bytes

ethers apis
https://docs.ethers.org/v4/api.html

ethers use local file for private key 
https://ethereum.stackexchange.com/questions/103502/how-to-set-private-key-for-ethers-signer

ethers filter events api
https://docs.ethers.org/v5/concepts/events/ \
https://moralis.io/how-to-listen-to-smart-contract-events-using-ethers-js/ 

## Code samples

Hardhat & Smart contracts samples
https://github.com/mstable/mStable-contracts/blob/master/tasks/deployFeeders.ts \
https://github.com/bloxapp/ssv-network/tree/main/contracts \


JS Code Samples
https://snyk.io/advisor/npm-package/hardhat/functions/hardhat.ethers.getSigners

diamond storage https://github.com/mudgen/awesome-diamonds

Block chain hello world on cosmos
https://tutorials.cosmos.network/hands-on-exercise/1-ignite-cli/3-stored-game.html


## Hardhat


Hardhat shorthand to hh
https://hardhat.org/hardhat-runner/docs/guides/command-line-completion

Hardhat a task vs a script
https://ethereum.stackexchange.com/questions/83656/where-does-the-line-blur-between-a-task-and-a-script-in-hardhat


hardhat project setup
https://hardhat.org/hardhat-runner/docs/guides/project-setup


hardhat run a single test
https://ethereum.stackexchange.com/questions/113296/run-a-single-hardhat-test

hardhat chai matchers
https://hardhat.org/hardhat-chai-matchers/docs/overview


hardhat test private functions
https://github.com/NomicFoundation/hardhat/issues/2645
https://www.npmjs.com/package/hardhat-exposed
https://medium.com/@danielque/solidity-unit-testing-internal-functions-4e9a728298a0


hardhat tutorial + boilerplate project
https://hardhat.org/tutorial
https://github.com/NomicFoundation/hardhat-boilerplate

hardhat sample project + deploy using ethers + read contract using ethers
https://www.youtube.com/watch?v=GPc0t0Swct0
https://github.com/robertipk/EthersJS


using metamask for hardhat node
https://support.chainstack.com/hc/en-us/articles/4408642503449-Using-MetaMask-with-a-Hardhat-node

hardhat test apis
https://hardhat.org/hardhat-chai-matchers/docs/reference

## Solidity

Why we need a solidity 
https://ethereum.stackexchange.com/questions/3112/what-is-the-merit-of-creating-new-smart-contract-languages-like-solidity-instead?rq=1 \
and an evm https://ethereum.stackexchange.com/questions/142/what-was-the-reason-to-invent-the-evm \

Spoiler, some EVM Requirements 
* Small code size (so that very many contracts from many users can be stored by one node)
* VM security designed around running untrusted code from arbitrary parties
* Multiple implementations (for cross-checking, and to mitigate developer centralization in the public chain)
* Perfect determinism (for consensus)
* Infinite loop resistance

Solidity contract size optimizations
https://ethereum.org/en/developers/tutorials/downsizing-contracts-to-fight-the-contract-size-limit/


Proxies - Open Zeppelin Upgradable Proxy \
https://blog.logrocket.com/using-uups-proxy-pattern-upgrade-smart-contracts/ \
https://forum.openzeppelin.com/t/uups-proxies-tutorial-solidity-javascript/7786 \
https://eips.ethereum.org/EIPS/eip-1967 \
https://forum.openzeppelin.com/t/when-is-initialize-called/29445


Proxies - Open Zeppelin Upgradable Proxy - Reserving space in a smart contract \
https://docs.openzeppelin.com/upgrades-plugins/1.x/writing-upgradeable#storage-gaps \
https://ethereum.stackexchange.com/questions/148544/how-many-storage-gaps-to-add-at-the-end-of-base-upgradeable-contracts \
https://ethereum.stackexchange.com/questions/138622/how-to-make-uups-upgradeable-contracts-modular \


Proxies - Transparent Proxy vs Diamond Proxy vs UUPS Proxy
https://blog.logrocket.com/using-uups-proxy-pattern-upgrade-smart-contracts/

Interfaces - why they are good
https://ethereum.stackexchange.com/questions/72744/smart-contract-interfacing-best-practices

Open Zeppelin 2 Step Owner
https://www.rareskills.io/post/openzeppelin-ownable2step


solidity uint256 vs uint ; uint256 is better
https://ethereum.stackexchange.com/questions/43241/why-write-uint256-instead-of-uint-if-theyre-the-same-thing \
https://medium.com/@mattaereal/jackpot-or-honeypot-a-quick-lesson-on-solcs-uint-and-function-selectors-cc1ea7f6afce

solidity basic library explanation
https://jeancvllr.medium.com/solidity-tutorial-all-about-libraries-762e5a3692f9

solidity library example
https://coinsbench.com/solidity-101-introduction-to-libraries-in-solidity-b4555f2e0066


solidity append to memory array
https://stackoverflow.com/questions/71360830/member-push-is-not-available-in-bool-memory-outside-of-storage

solidity add struct from memory to storage
https://stackoverflow.com/questions/71278876/how-to-pass-array-of-struct-of-type-voter-in-solidity

solidity mappings in depth
https://medium.com/coinmonks/solidity-tutorial-all-about-mappings-29a12269ee14

solidity EVM intro
1 https://www.zaryabs.com/the-abcs-of-ethereum-virtual-machine/?ref=decipher-with-zaryab-newsletter
2 https://www.zaryabs.com/journey-of-smart-contracts-from-solidity-code-to-bytecodes/?ref=decipher-with-zaryab-newsletter

solidity bytecode debugger
https://www.evm.codes/playground

solidity how to pass multiple parameters
https://ethereum.stackexchange.com/questions/114393/how-to-split-a-string-in-solidity
https://docs.ethers.org/v5/api/utils/abi/coder/#AbiCoder-encode
struct passing by https://github.com/ethers-io/ethers.js/discussions/1301

solidity check signature
https://github.com/t4sk/hello-erc20-permit/blob/main/test/verify-signature.js


IERC20 explained with code
https://ethereum.org/en/developers/tutorials/erc20-annotated-code/

## Test nets for EVMs

EVM Chain Browser
https://chainlist.org/

Ethereum Sepolia TestNet
https://sepoliafaucet.com/

Polygon - Mumbai Testnet
https://mumbai.polygonscan.com/

eth list of testnets
https://chainlist.org/?search=goerli&testnets=true

# Welcome to the BlockEHR wiki!

## Project Design
* Ethereum Blockchain - ^ community support, ^ resources 
* Decentralized Architecture - No centralized database used
* IPFS - Storing data directly on blockchain is expensive as well as insecure
* Encryption - IPFS data is publicly accessible through gateways
  * AES - For file encryption
  * RSA - For key encryption

## Tools and Technologies
Development | Client
------------ | -------------
Solidity (v0.5.16) + Remix | Metamask (v7.7.8)
Truffle Suite (v5.1.15) + Ganache (v2.1.2) |
NodeJS (v10.16.1) |
Infura API |
EJS (v3.0.1) + Bootstrap (v4.4.1) + Web3 (v1.2.6) |
Metamask (v7.7.8) |

## Future Work
1. Adding a text option if the user just wants to send a message instead of a file.
2. Notification system which will notify users when they receive new files.
3. Verification of the files as not spam which are being uploaded.
4. Removing the server code, re-building the app with front-end and deploying the app on IPFS to be fully decentralized.
5. Optimizing and fully testing the code so that the contract can be deployed on Ethereum mainnet.

## Installation on Localhost
1. Clone this repository
2. Install [NodeJS](https://nodejs.org/en/download/)
3. Open Command Prompt from same folder – `npm install`
4. Create a .env file in project root –
```
HTTP_PROVIDER=http://127.0.0.1:7545/
IPFS_CLIENT=http://127.0.0.1:5001/
```
5. Create a truffle-config.js file in project root –
```
module.exports = {
  networks: {
    development: {
      host: "127.0.0.1",
      port: 7545,
      network_id: "*"
    }
  }
};
```
6. Install [ipfs](https://dist.ipfs.io/#go-ipfs)
7. Install [Truffle](https://www.trufflesuite.com/truffle) with NPM - `npm install truffle -g`
8. Install [Ganache](https://www.trufflesuite.com/ganache)
9. Install [Metamask](https://metamask.io/download.html)
10. Launch Ganache - Quickstart
11. Setup Metamask - [Follow this tutorial](https://www.trufflesuite.com/docs/truffle/getting-started/truffle-with-metamask#setting-up-metamask)
12. Open Command Prompt – `ipfs daemon`
13. Open Command Prompt – `truffle migrate`
14. Open Command Prompt – `node app.js`
15. Open Browser – `localhost:8080`
16. You will see the HomePage of the web app.
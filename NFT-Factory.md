


# Decentralized journal - NFT Factory

- We'll use ERC721 to track our journal/ticket NFTs, which will divide into a few categories with each having it's own unique attributes. Whenever one NFT is to be awarded to a user, it will be minted and sent to them.
Users will have the option to keep these NFTs for themselves or use them for certain benefits inside of our ecosystem.
- We'll use Access Control so that only certain user roles can mint items using the awardItem function.
- **awardItem function**, it takes the user address and the tokenURI as the 2 arguments, where the tokenURI is a JSON object describing the NFTs properties/attributes.
- We also need to have a wallet interface implemented if we want to accept safe transfers.

## ERC721 Standard

- It allows for the implementation of a standard API for NFTs within smart contracts. It provides the basic functionality to track and transfer NFTs.
- NFTs can represent ownership over digital or physical assests such as:
* Houses, artworks, cars,...
* Collectible cards, images of apes, digital land,...

- This can work because all houses are distinct and no two apes are alike. The main property of NFTs are that they're distinguishable and you must track the ownership of each one separately.
- Every ERC-721 compliant contract must implement the ERC721 and ERC165 interfaces.

## Deplyoment of the local node

We provide a RSKJ.jar node file inside of the NFT folder. Verify the authenticity of RSKj with the comand:

 - Windows: certutil -hashfile rskj-core-3.3.0-IRIS-all.jar SHA256
 - Others: sha256sum rskj-core-3.3.0-IRIS-all.jar

To start the node, cd into the NFT folder and run:

- java -classpath rskj-core-3.3.0-IRIS-all.jar -Drpc.providers.web.cors=*-Drpc.providers.web.ws.enabled=true co.rsk.Start --regtest

For the node to be accessible leave the terminal running and open a new terminal window to connect to the node over HTTP with the following command:

- curl http://localhost:4444/ -s -X POST -H "Content-Type: application/json" --data "{\"jsonrpc\":\"2.0\",\"method\":\"eth_blockNumber\",\"params\":[],\"id\":1}"

A logs folder appears in your directory and you've started the node.

## Deployment of the NFT contract locally

- npm install truffle
- truffle compile
- truffle migrate

## Testing
We added a test folder to the project, to run the test you will first need to install chai with:
- npm install --save-dev @ethereum-waffle/chai

After that run the local node and then run:

- truffle test test/DecenterJournalToken.test.js



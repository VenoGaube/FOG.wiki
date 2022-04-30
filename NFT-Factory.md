


# Decentralized journal - NFT Factory

- We'll use ERC721 to track our journal NFTs, which we'll divide into a few categories with each having it's own unique attributes. Whenever one NFT is to be awarded to a user, it will be minted and sent to them.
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
- Every ERC-721 compliant contract must implement the ERC721 interfaces.

## Deployment of the NFT contract locally

- npm install truffle
- truffle compile
- truffle migrate

## Deployment of the NFT contract on Rinkeby:

- Run Ganache locally
- npx truffle console --network=rinkeby
- truffle migrate
- let test = await DecenterJournalToken.deployed()
- await test.claimItem('https://ipfs.io/ipfs/QmfQ2h8bRe4na4A1ZrC7o5jL894DqE9H71UNFrmgM4YQxQ')
- test.address

https://testnets.opensea.io/assets/0x714Ea56f8C2E06896c582335Fe7Da3A2561E7590/1


## Testing
We added a test folder to the project, to run the test you will first need to install chai with:
- npm install --save-dev @ethereum-waffle/chai

After that run the local node and then run:

- truffle test test/DecenterJournalToken.test.js



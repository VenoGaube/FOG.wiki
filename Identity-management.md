# Objectives
Create a component that will create the user identity and enable all appropriate operations (CRUD) using blockchain technologies.

# Product
User identity is implemented through a smart contract, that also holds appropriate information about the user. The contract is stored on the blockchain so it can serve as a data storage. The contract is implemented in the file Journal_did.sol.

### Create
For use with the application, user gets a wallet address and a private key. There is also the possibility of using MetaMask address. User contract has the following parameters
- user address
- authority address
- user type from one of four values in user type enum
- private key hash

User address is used as a modifier, so only user can change user parameters.
Authority address is used as a modifier, so only authorized components of the application can change user type and authority address.
User type is in a form of an enum, so it can be standardized.
Hash is in the form of a long number, it is saved as a hex number and that should be taken into account on the receiving end.

### Read
The function takes the contract address, and if it exists, returns an object with the values of all data fields. 

### Update
Update functionalities are separated into authority and user modified functionalities. Authority as a sender can update the contract authority address and the user type. User as a sender can change user address and private key hash - so equivalent to transfer of an account to some other wallet.

### Delete
As nothing on the blockchain cannot be truly deleted, the user account is deactivated by changing user address to 0x0 and the hash value to 0. In this way, there will never be a sender with such address and will never be able to take this account to their own wallet.

### Verify
Verification is implemented through hashing of private key. The private key serves as a password, and the contract address as a key. The key is hashed and the value is compared to that in the contract. If there is a match, user is verified. User role can be verified through presence of a specific NFT in the wallet as well, by having the NFT contract address and user wallet address.


In this section we will show how to create a very simple smart contract and run it localy on your device. 

## Prerequisites

1. **Ubuntu System:** Ensure you have an updated Ubuntu system.

2. **Node.js and npm:** Install Node.js and npm (Node Package Manager).

```console
sudo apt update
sudo apt install nodejs npm
```

3. **Truffle Suite:** Install Truffle, a popular development framework for Ethereum.

```console
sudo npm install -g truffle
```


4. **Ganache:** Install Ganache, a personal blockchain for Ethereum development you can use to deploy contracts, develop applications, and run tests.

```console
sudo npm install -g ganache-cli
```



## Step 1: Set Up a New Truffle Project
1. Create a directory for your project and navigate into it:

```console
mkdir SimpleStorage
cd SimpleStorage
```

2. Initialize a new Truffle project:

```console
truffle init
```

This will create the basic directory structure for a Truffle project.


## Step 2: Write the Smart Contract
1. Navigate to the contracts directory and create a new file (using vi or nano) named SimpleStorage.sol:

```console
cd contracts
nano SimpleStorage.sol
```

2. Add the following code to SimpleStorage.sol:
In this case we use Solidity 0.8.13. Make sure that you use the same one on the compiler. 

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.13;

contract SimpleStorage {
    uint256 storedData;

    // Define an event
    event DataStored(uint256 data);

    function set(uint256 x) public {
        storedData = x;

        // Emit the event if storedData is greater than 50
        if (storedData > 50) {
            emit DataStored(storedData);
        }
    }

    function get() public view returns (uint256) {
        return storedData;
    }
}
```
This contract allows you to store a single integer and read it later.





## Step 3: Compile the Smart Contract
Navigate back to the root directory of the project and run the following command to compile the contract:

```console
truffle compile
```
This will generate JSON files in the build/contracts directory, which are necessary for deployment.

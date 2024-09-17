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



## Step 4: Set Up Ganache and Deploy the Contract

1. Start Ganache on a separate terminal window to simulate an Ethereum blockchain locally:
```console
ganache-cli
```
Ganache will start a local blockchain, and you’ll see a list of generated addresses.


2. In the Truffle project directory, create a migration file to deploy the contract:
```console
cd migrations
nano 2_deploy_contracts.js
```

3. Add the following code to deploy the SimpleStorage contract:

```js
const SimpleStorage = artifacts.require("SimpleStorage");

module.exports = function (deployer) {
    deployer.deploy(SimpleStorage);
};
```

4. Deploy the contract:
```console
truffle migrate --reset --network development
```

## Step 5: Interact with the Smart Contract

1. Open the Truffle console to interact with the contract:
```console
truffle console --network development
```

2. Interact with the contract using the following commands:
```console
// Get the deployed contract instance
let instance = await SimpleStorage.deployed();

// Set a value in the contract
await instance.set(42);

// Get the value stored in the contract
let value = await instance.get();
value.toString();  // Should return "42"
```

## Step 6: Write a Node.js Script to Listen for the Event

1. In the root of your project, create a new file called listen.js:

```console
vi listen.js
```
2. Add the following code to listen for the DataStored event:

```js

const Web3  = require('web3');
const SimpleStorage = require('./build/contracts/SimpleStorage.json');
	
	
async function listenForEvents() {
    try {
        // Connect to the local Ganache instance
        const web3 = new Web3('ws://127.0.0.1:8545');

        // Get the network ID
        const networkId = await web3.eth.net.getId();
        console.log(`Network ID: ${networkId}`);

        // Get the deployed contract address
        const deployedNetwork = SimpleStorage.networks[networkId];
        if (!deployedNetwork) {
            throw new Error("Contract not deployed on this network. Check the network ID.");
        }
        console.log(`Contract Address: ${deployedNetwork.address}`);

        // Create a new contract instance with the ABI and address
        const contract = new web3.eth.Contract(SimpleStorage.abi, deployedNetwork.address);
        console.log("Contract instance created.");

        // Listen for the DataStored event
        console.log("Listening for events...");

        contract.events.DataStored()
            .on('connected', (subscriptionId) => {
                console.log(`Event subscription connected: ${subscriptionId}`);
            })
            .on('data', event => {
                console.log(`Stored data is above 50: ${event.returnValues.data}`);
            })
            .on('changed', changed => {
                console.log('Event removed:', changed);
            })
            .on('error', error => {
               console.error('Error:', error);
            });
    } catch (error) {
        console.error("An error occurred:", error.message);
    }
}

listenForEvents();
```
Save the file and exit

If you face any issues like :"An error occured: Web3 is not a constructor then use the following:
```js
const { Web3 } = require('web3');
```

## Step 7: Run the node.js script
1. Install the required dependencies (this example works with web3 1.5.0. You may expereince errors if you use other version):

```console
npm install web3
```

To install a specific version you can use
```console
npm install web3@1.5.0
```

2. Run the script in another terminal to start listening for the event:
```console
node listen.js &
```



## Resolving issues

> [!WARNING]
> Resolving issues

1. When you run truffle migrate make sure that you have set up correctly the truffle-config.js file. 
Find the networks section in the truffle-config.js file. If it doesn’t exist, you’ll need to create it. Add the following configuration:
```console
module.exports = {
  networks: {
    development: {
      host: "127.0.0.1",     // Localhost (default: none)
      port: 8545,            // Standard Ethereum port (default: none)
      network_id: "*",       // Any network (default: none)
    },
  },

  // Other configurations can remain unchanged
  compilers: {
    solc: {
      version: "0.8.0",      // Fetch exact version from solc-bin (default: truffle's version)
    }
  }
};
```


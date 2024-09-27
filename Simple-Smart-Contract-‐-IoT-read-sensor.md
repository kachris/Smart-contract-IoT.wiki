The first part of the IoT reference design shows how to control an output of the GPIO based on the smart contract. 

In this reference design we show how to read the value of a sensor and send it to a smart contract. 

# 1. Install the required libraries

```console
npm install onoff
npm install web3
```

# 2. Create a Javascript file as it is shown below

The following code is used to read every 1 second the value of the GPIO 17 and then if it is 1 to send a value to the smart contract. 

```js
const Gpio = require('onoff').Gpio;
const Web3 = require('web3');

// GPIO setup (Pin 17 as input)
const sensorPin = new Gpio(17, 'in');

// To test it on the local Ganache network use the following:
const SimpleStorage = require('./build/contracts/SimpleStorage.json');
// Connect to the local Ganache instance
const web3 = new Web3('ws://127.0.0.1:8545');
// Get the network ID
const networkId = await web3.eth.net.getId();
console.log(`Network ID: ${networkId}`);
const deployedNetwork = SimpleStorage.networks[networkId];
const contract = new web3.eth.Contract(SimpleStorage.abi, deployedNetwork.address);
// Get the first account from Ganache
let account;
web3.eth.getAccounts()
  .then((accounts) => {
    account = accounts[0];
    console.log('Using account:', account);
  })
  .catch((err) => {
    console.error('Error getting accounts:', err);
  });


// To test it on the testent use the following:
const HDWalletProvider = require('@truffle/hdwallet-provider');
// Infura Project ID and MetaMask private key
// const infuraKey = 'YOUR_INFURA_PROJECT_ID'; // Replace with your Infura Project ID
// const privateKey = 'YOUR_METAMASK_PRIVATE_KEY'; // Replace with your private key
// Replace with your contract's ABI and address
// const contractABI = [
    // Your contract ABI here
//];
//const contractAddress = 'YOUR_CONTRACT_ADDRESS'; // Replace with your deployed contract address
//const contract = new web3.eth.Contract(contractABI, contractAddress);
// Your MetaMask account address
//const account = provider.getAddress(0);
// Get the first account from Ganache


// Check if web3 is connected
if (!web3.isConnected) {
    console.error("Failed to connect to Ethereum network");
    process.exit();
} else {
    console.log("Connected to Ethereum network");
}




// Smart contract details
//const contractAddress = '0xYourSmartContractAddress';  // Replace with your deployed smart contract address
//const contractABI = [ /* ABI of your contract goes here */ ];  // Replace with your contract ABI

//const contract = new web3.eth.Contract(contractABI, contractAddress);

// If you are testing it in Ganache use the following that is easier:
// Create a new contract instance with the ABI and address
const contract = new web3.eth.Contract(SimpleStorage.abi, deployedNetwork.address);
const contractAddress = '0xYourSmartContractAddress';  // Replace with your deployed smart contract address
console.log("Contract instance created.");

// Account details
const senderAddress = '0xYourAddress';  // Replace with your Ethereum address
const privateKey = 'YOUR_PRIVATE_KEY';  // Replace with your private key

// Function to send a signal to the smart contract
async function sendSignal() {
    try {
        const tx = {
            from: senderAddress,
            to: contractAddress,
            gas: 200000,
            gasPrice: web3.utils.toWei('10', 'gwei'),
            data: contract.methods.accumulateSignal(1).encodeABI()  // Calling the accumulateSignal function
        };

        // Sign the transaction
        const signedTx = await web3.eth.accounts.signTransaction(tx, privateKey);

        // Send the transaction
        const receipt = await web3.eth.sendSignedTransaction(signedTx.rawTransaction);
        console.log(`Transaction hash: ${receipt.transactionHash}`);
    } catch (error) {
        console.error("Error sending signal:", error);
    }
}

// Function to read from the GPIO pin every second
function monitorSensor() {
    setInterval(() => {
        const sensorValue = sensorPin.readSync();
        if (sensorValue === 1) {
            console.log("Sensor triggered. Sending signal to smart contract...");
            sendSignal();  // If the sensor value is 1, send the signal to the contract
        }
    }, 1000);  // Check every second
}

// Start monitoring the GPIO pin
monitorSensor();

// Cleanup on exit
process.on('SIGINT', () => {
    sensorPin.unexport();
    process.exit();
});
```

# 3. Test it on the IoT board

Deploy the javascript application using node. 

```console
node sensor_app.js
```


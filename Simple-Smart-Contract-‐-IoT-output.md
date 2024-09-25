Now that you have managed to run a simple Smart Contract you can try to control a GPIO on an embedded board. 

For example if you want to turn on a LED on a Raspberry pi when the amount of the value is above a specific threshold then you need to modify the smart contract in the following way:

### 1. Instal onoff module

```console
sudo npm install onoff
```

### 2. Edit the listen.js code as below

Use the following code to turn on the LED when the value inside the smart contract is above the specific threshold.
This refers to the simulated truffle network. If you want to use a testnet or real Ethereum network use the guidelines in the relevant sections.

```js

const Web3  = require('web3');
const SimpleStorage = require('./build/contracts/SimpleStorage.json');

var Gpio = require('onoff').Gpio;
var LED = new Gpio(516, 'out');  // This one refers to GPIO pin 4. Use cat /sys/kernel/debug/gpio to find the number for the GPIO you want to use	
	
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
                LED.writeSync(0);
            })
            .on('data', event => {
                console.log(`Stored data is above 50: ${event.returnValues.data}`);
                LED.writeSync(1);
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
### 3. Test on the IoT board

Connect a LED and a resistor on the GPIO 4 pin and the GND pins and test the execution using the truffle console as in Section 1. 


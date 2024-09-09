In this section we show how to deploy your smart contract on a testnet. 
A testnet can be used to evaluate your smart contract without using the rean Ethereum network. 

## 1. Setup Ethereum wallet

1. Create a Wallet:

If you don’t have a wallet you can use a wallet like MetaMask. Install it as a browser extension and create a new wallet.

## 2. Get Testnet ETH:

2. Choose a testnet (e.g., Sepolia, Ropsten, Rinkeby, or Goerli) and switch your MetaMask network to the desired testnet.
Visit a faucet to get free testnet ETH. 
For example you can use [Alchemy](https://www.alchemy.com/) to receive free testnet ETH. 
Note: In order to get some free testnet ETH, you need to have into your wallet at least 0.001 ETH. 


## 3. Configure Truffle for Deployment

1. Install HDWalletProvider:

This package helps Truffle use your MetaMask wallet to sign transactions.
```console
npm install @truffle/hdwallet-provider
```

2. Update truffle-config.js:

Add configuration for the testnet you want to deploy to. 
Replace YOUR_INFURA_API with your Infura project API (you can get it by signing up at [Infura](https://infura.io/)) and YOUR_MNEMONIC with your MetaMask seed phrase (ensure it’s kept secret).
Alternatively you can use Alchemy API instead of the INFURA API. 
In my case, it was easier using the Alchemy API. 

```js
const HDWalletProvider = require('@truffle/hdwallet-provider');

module.exports = {
  networks: {
    sepolia: {
      provider: () => new HDWalletProvider(
        'YOUR_MNEMONIC', 
        `https://sepolia.infura.io/v3/YOUR_INFURA_PROJECT_ID`,            // use this one for Infura API
//	'https://eth-sepolia.g.alchemy.com/v2/YOUR_INFURA_PROJECT_API'    // use this one for Alchemy API
      ),
      network_id: 11155111, // Sepolia network ID
      gas: 7000000,
      confirmations: 2,
      timeoutBlocks: 200,
      skipDryRun: true
    }
  },
  // Other configurations remain unchanged
  compilers: {
    solc: {
      version: "0.8.13",  // Ensure this matches your contract's pragma version
    }
  }
};
```
Alternatively you can use other testnet as well. 
For example: 
```js
  networks: {
    ropsten: {
      provider: () => new HDWalletProvider(
        'YOUR_MNEMONIC', 
        `https://ropsten.infura.io/v3/YOUR_INFURA_PROJECT_ID`
      ),
      network_id: 3,
      gas: 5500000,
      confirmations: 2,
      timeoutBlocks: 200,
      skipDryRun: true
    },
    rinkeby: {
      provider: () => new HDWalletProvider(
        'YOUR_MNEMONIC', 
        `https://rinkeby.infura.io/v3/YOUR_INFURA_PROJECT_ID`
      ),
      network_id: 4,
      gas: 5500000,
      confirmations: 2,
      timeoutBlocks: 200,
      skipDryRun: true
    },
    goerli: {
      provider: () => new HDWalletProvider(
        'YOUR_MNEMONIC', 
        `https://goerli.infura.io/v3/YOUR_INFURA_PROJECT_ID`
      ),
      network_id: 5,
      gas: 5500000,
      confirmations: 2,
      timeoutBlocks: 200,
      skipDryRun: true
    }
  },
```

3. Deploy to the Testnet of Your Choice

If you’ve configured multiple networks, you can specify which testnet to deploy to when running the truffle migrate command:

```console
# For Sepolia
truffle migrate --reset --network sepolia

# For Ropsten
truffle migrate --reset --network ropsten

# For Rinkeby
truffle migrate --reset --network rinkeby

# For Goerli
truffle migrate --reset --network goerli
```

**Key Differences Between Testnets:**

* Ropsten: Proof-of-Work testnet, similar to Ethereum mainnet in terms of mining. It can be slow due to PoW and may face issues like spam attacks.
* Rinkeby: Proof-of-Authority testnet. Transactions are generally faster and more stable but rely on a trusted set of validators.
* Goerli: Proof-of-Authority testnet as well, widely adopted for testing. It’s known for its stability and ease of use.

To get started quickly, you can just set up one network (e.g., Sepolia) and deploy there. However, it’s a good idea to configure all three testnets in truffle-config.js for flexibility if you plan to test across different networks.
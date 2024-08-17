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


# Prerequirement

```
git clone https://github.com/alchemyplatform/rundler --recurse-submodules
```

# Setup local Geth

Run a local geth instance with this `docker-compose.yml`

https://github.com/alchemyplatform/rundler/blob/main/test/docker-compose.yml

> OrbStack is a very good replacement for Docker Desktop, I recommend using it, https://orbstack.dev/
> 

```bash

# in rundler root folder
cd test

docker-compose up -d
```

# Deploy account-abstraction contracts

Inside rundler repo, deploy the AA contracts with the following script

```
cd test/spec-tests/bundler-spec-tests/@account-abstraction
yarn
yarn deploy --network localhost
```

this command will produce some logs like this, don’t need to worry about the address, it’s fixed and don’t need to change them elsewhere

```
yarn run v1.22.19
$ ./scripts/hh-wrapper deploy --network localhost
Downloading compiler 0.8.15
Downloading compiler 0.8.17
Downloading compiler 0.8.17
Generating typings for: 103 artifacts in dir: typechain for target: ethers-v5
Successfully generated 246 typings!
Compiled 99 Solidity files successfully
==entrypoint addr= 0x5FF137D4b0FDCD49DcA30c7CF57E578a026d2789
deploying "SimpleAccountFactory" (tx: 0xb30fefd648b4242ee23b7646cbfd4b9894f499ea9e1474a4f9c4d2d3f4bf0ea5)...: deployed at 0x9406Cc6185a346906296840746125a0E44976454 with 2799271 gas
==SimpleAccountFactory addr= 0x9406Cc6185a346906296840746125a0E44976454
✨  Done in 86.87s.
```

fund the bundler account with 1 ETH

> `cast` is a command in foundry, install foundry here: https://getfoundry.sh/
> 

```bash
# bunlder signer

cast send --unlocked --from $(cast rpc eth_accounts | tail -n 1 | tr -d '[]"') --value 1ether 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266

# fund the Smart Contract wallet address for later usage

cast send --unlocked --from $(cast rpc eth_accounts | tail -n 1 | tr -d '[]"') --value 1ether 0x8e5385cE8e9c30843Ac00e30E934e3Ef335e0402
```

# Setup Rundler

Build the node binary

> This command will fail if you don’t have `protobuf` installed, install it using `brew install protobuf`
> 

```bash
# in rundler root folder
cargo build
```

Run the node

> The reason we run it here is that we need to use the `.env` from this folder
> 

```bash
cd rundler/test/spec-tests/local

cargo run node
```

the rundler should up and running with the required geth + AA contracts

# Send UserOperation using userop.js

Here we are using [[userop.js](https://github.com/stackup-wallet/userop.js)](https://github.com/stackup-wallet/userop.js) to send UserOperation but you can use any library you like, even using `curl` 

We will create a new project for sending,

```bash
# create a new folder
mkdir userop-test
cd userop-test
yarn init -y
yarn add userop
yarn add dotenv
```

Create a new file `.env` 

```bash
ENTRY_POINTS=0x5FF137D4b0FDCD49DcA30c7CF57E578a026d2789
ACCOUNT_FACTORY=0x9406Cc6185a346906296840746125a0E44976454
NODE_RPC_URL=http://localhost:8545
BUNDLER_RPC_URL=http://localhost:3000
SIGNER_PKEY=0x0000000000000000000000000000000000000000000000000000000000000003
```

Create a new file `index.mjs` 

```jsx
import { ethers,Wallet,Contract } from "ethers";
import { Presets,Client } from "userop";

import { config } from "dotenv";
config();

const NODE_RPC_URL = process.env.NODE_RPC_URL;
const BUNDLER_RPC_URL = process.env.BUNDLER_RPC_URL;
const SIGNER_PKEY = process.env.SIGNER_PKEY;
const ENTRY_POINTS = process.env.ENTRY_POINTS;
const ACCOUNT_FACTORY = process.env.ACCOUNT_FACTORY;

async function main() {

  // signer is the owner of the smart account
  const signer = new ethers.Wallet(SIGNER_PKEY)

  // Initialize userop builder
  var builder = await Presets.Builder.SimpleAccount.init(
    signer,
    NODE_RPC_URL,
    {
      overrideBundlerRpc: BUNDLER_RPC_URL,
      entryPoint: ENTRY_POINTS,
      factory: ACCOUNT_FACTORY,
    }
  );
  
  // these two addresses are different
  // need to fund the smart account before running this script
  console.log(`Signer  address: ${signer.address}`);
  console.log(`Account address: ${builder.getSender()}`);

  // build a tranfer transaction
  builder = builder
    .execute(
      "0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266",
      "100",
      ethers.utils.hexlify("0x")
    )

  // create the client
  const client = await Client.init(
    NODE_RPC_URL,
    {
      overrideBundlerRpc: BUNDLER_RPC_URL,
      entryPoint: ENTRY_POINTS,
      factory: ACCOUNT_FACTORY,
    }
  );

  // send the useroperation to the bundler node
  const res = await client.sendUserOperation(builder, {
    onBuild: (op) => {
      console.log("Signed UserOperation:",op);
    },
  });

  console.log(`UserOpHash: ${res.userOpHash}`);

  // !!! this step with stuck in the local geth dev setup
  // because the bundler node is waiting for new block event to bundle the userops
  // try to send a new tx in the local geth dev setup to trigger bundle
  console.log("Waiting for transaction...");
  const ev = await res.wait();

  console.log(`Transaction hash: ${ev?.transactionHash ?? null}`);
}

main().then();
```

with the bundler and geth running, you can send userop with this script:

```bash
node index.mjs
```

It will be stuck with log: `Waiting for transaction...` 

That’s because the bundler node is waiting for new block event to bundle the userops
Try to send a new tx in the local Geth dev setup to trigger the bundle 

```bash
cast send --unlocked --from $(cast rpc eth_accounts | tail -n 1 | tr -d '[]"') --value 1ether 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
```

Now the UserOperation will be sent to the local Geth ✨
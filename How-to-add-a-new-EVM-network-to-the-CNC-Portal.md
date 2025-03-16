# How to add a new EVM network to the CNC Portal

## 📌 Overview
This guide will walk you through the steps required to add a new EVM-compatible network to the CNC Portal. You will learn how to configure the network settings, update relevant files, and deploy the contracts to our chosen network.

## 🔧 Step 1: Gather Network Details.

Collect the required network information:

| Parameter         | Description |
|------------------|-------------|
| **Network Name** | Amoy Testnet (Polygon) |
| **Chain ID** | `80002` |
| **Native Token** | POL |
| **RPC URL** | `https://rpc-amoy.polygon.technology/` |
| **Explorer URL** | `https://www.oklink.com/amoy` (optional) |

## 🛠️ Step 2: Update the Configuration File
1. Navigate to the **network types file**:
   ```sh
   app/src/types/network.ts 
   ```
2. Add a new entry with the collected details:
   ```ts
     export type Networks =
       | 'polygon'
       | 'hardhat'
       | 'sepolia'
       | 'ethereum'
       | 'amoy' // add this!
       | 'holesky'
       | undefined
    ```
3. Navigate to **network configuration file**:
    ```sh
    app/src/networks/networks.json
    ```
4. Add a new entry for the network we want to add
    ```json
    "amoy": {
      "chainId": "0x13882",
      "networkName": "Polygon Amoy Testnet",
      "rpcUrl": "https://rpc-amoy.polygon.technology",
      "blockExplorerUrl": "https://amoy.polygonscan.com",
      "currencySymbol": "AMOYPOL"
    },
    ```
5. Add network to wagmi config in `app/src/wagmi.config.ts`
    ```ts
    import { http, createConfig } from '@wagmi/vue'
    import { mainnet, sepolia, polygon, hardhat, polygonAmoy } from '@wagmi/vue/chains'

    export const config = createConfig({
      chains: [mainnet, sepolia, polygon, hardhat, polygonAmoy],
      transports: {
        [mainnet.id]: HTTP(),
        [sepolia.id]: http('https://sepolia.drpc.org'),
        [polygon.id]: HTTP(),
        [polygonAmoy.id]: HTTP(), // add this!
        [hardhat.id]: HTTP()
      }
    })

    ```
6. Add USDT, USDC address and new chain to `app/src/constant/index.ts`
    ```ts
    type ChainTokenAddresses = {
      [key in 137 | 11155111 | 31337 | 80002 /* add this! */]: TokenAddresses
    }

    // other codes

    const addressesMap: Record<number, AddressMapping> = {
      11155111: sepolia as AddressMapping,
      31337: hardhat as AddressMapping,
      80002: amoy as AddressMapping,
      137: polygon as AddressMapping
    }
    
     // other codes

     80002: {
       USDC: '0x41e94eb019c0762f9bfcf9fb1e58725bfb0e7582', // Amoy USDC
       USDT: '0x83Ef79413e0DC985035bA0C49B0abD0dA62987eD' // Amoy USDT
     },
    ```
## 🚀 Step 3: Deploy the contracts
1. Go to `/contracts` and add network to `hardhat.config.ts` 
```ts
amoy: {
  url: process.env.AMOY_URL,
  accounts: [process.env.PRIVATE_KEY!],
  chainId: 80002
}
```
2. Add `AMOY_URL` and `PRIVATE_KEY` to your `.env` in `/contracts`
3. Deploy the contracts by running `./deploy.sh amoy`
4. Run `npm run moveConstants` to sync the deployed contract to our `/app`
![image](https://user-images.githubusercontent.com/12708910/164359880-2a496da4-8c96-42e2-99d1-6dbcd1b8a42f.png)
There are two tabs in the admin panel: `Smart Contract` and `UDT`, they are both required to add info of a bridge token

### Steps:
1. Deposit an UDT from layer1 to layer2.
2. After sync, UDT tab will have an UDT that deposit from layer1.You need to pay attention to script_hash or script args that is same as your deposit.
3. Deploy a proxy contract for this UDT and get a contract address.
3. bridge_account_eth_address is contract addresss above.
4. Create a smart contract info in the `Contract` tab, eth_address is contract address above. Then fill others contract info if have.
    - eth address(required): the eth address of the deployed contract
    - name(required): contract name
    - contract source code(required)
    - abi(required): compiled from contract source code, you can compile the contract online(https://remix.ethereum.org/#optimize=false&runs=200&evmVersion=null&version=soljson-v0.6.12+commit.27d51765.js)
    - constructor arguments(required)
    - compiler version(required): solidity compiler version used when you deploy the contract
    - compiler file format(required): file format when you compile the contract, `solidity single file (Default)` | `solidity multiple files` | `solidity standard json input` | `vyper`
    - other info(optional): any info to appended

After all these steps the bridge token is ready in GwScan.

Ref: ERC 20 Token Info https://github.com/nervosnetwork/godwoken-info/blob/master/mainnet/ERC20TokenList.json#L76-L94

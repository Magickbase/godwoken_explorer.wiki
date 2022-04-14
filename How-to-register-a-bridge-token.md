![Pasted Graphic 4](https://user-images.githubusercontent.com/7271329/163421924-b2586b24-4c4d-406f-8e2f-569b8f13f9ee.png)
There are two tabs in the admin panel: `Smart Contract` and `UDT`, they are both required to add info of a bridge token

### Steps:
1. Deploy a UDT contract in layer2 and get its `eth address`
2. Create an UDT contract info in the `Contract` tab

   `bridge account id` is kind of tricky

    use the `eth address` of the contract to fetch `script hash` with RPC `gw_get_script_hash_by_short_address`
    ```sh
    $ curl http://127.0.0.1:8119 -X POST -d '{"id": 1, "jsonrpc": "2.0", "method": "gw_get_script_hash_by_short_address", "params": 
    ["0x0bd2Ae370ED96d0Da4d96b648C8A64ffac038264"]}' -H "Content-Type: application/json"

    {"jsonrpc":"2.0","result":"0x0bd2ae370ed96d0da4d96b648c8a64ffac038264ebb67b64143b2657f0ca07ec","id":1}
    ```

    use `script hash` to fetch `account id` with RPC `gw_get_account_id_by_script_hash`
    ```
    $ curl http://127.0.0.1:8119 -X POST -d '{"id": 1, "jsonrpc": "2.0", "method":"gw_get_account_id_by_script_hash", "params": 
    ["0x0bd2ae370ed96d0da4d96b648c8a64ffac038264ebb67b64143b2657f0ca07ec"]}' -H "Content-Type: application/json"
    
    {"jsonrpc":"2.0","result":"0xd3","id":1}
    ```

    Fill the returned account id in the `bridge_account_id` field

3. Deposit token from layer1 to layer2 and an unknown udt token will appear in the `UDT` tab, fill udt info with necessary data, and keep its account consistent with that of contract created above.

After all these steps the bridge token is ready in GwScan.

Ref: ERC 20 Token Info https://github.com/nervosnetwork/godwoken-info/blob/master/mainnet/ERC20TokenList.json#L76-L94

This page will be updated soon.

There are currently 2 libraries that can be used to build applications for stormchain.

storm3 (javascript)

storm3j (java)

Using these libraries requires the rpc port opened on the server, so we need to start the node with follow flags.
```````````````````
--rpc --rpcaddr "localhost" --rpcport "8545" --rpcapi 'personal,db,fst,net,web3,txpool,miner'
```````````````````


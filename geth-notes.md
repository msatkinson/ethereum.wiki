###Getting Started with geth
geth can be used to start a node:

    $ ./geth --testnet
The Ethereum Wallet and the geth [JavaScript REPL console](https://github.com/ethereum/go-ethereum/wiki/JavaScript-Console#javascript-console-api) can be run side by side, attached to the node. go-ethereum uses the [Otto JS VM](https://github.com/robertkrimen/otto).

    $ ./Ethereum-Wallet
    $ ./geth --testnet attach

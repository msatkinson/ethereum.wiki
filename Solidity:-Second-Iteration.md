###Quick Start
####Start geth with Support for Remote Procedure Calls
```bash
#get --testnet --rpc
geth  --rpc
```
####Install Nodejs Dependencies
```bash
npm install web3
npm install solc
node
```
####Working from Nodejs
```javascript
var web3 = require('web3')
web3 = new web3(new web3.providers.HttpProvider("http://localhost:8545"))
var solc = require('solc')

```

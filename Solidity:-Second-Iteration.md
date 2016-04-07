###WIP
```
npm insatll web3
var web3 = require('web3')
web3 = new web3(new web3.providers.HttpProvider("http://localhost:8545"))
```

![Alt text](http://g.gravizo.com/g?class geth {}

/**
 * assoc geth
 */
class node {}
'>)

![Alt text](http://g.gravizo.com/g?
@startuml;
actor User;
participant "First Class" as A;
participant "Second Class" as B;
participant "Last Class" as C;
User -> A: DoWork;
activate A;
A -> B: Create Request;
activate B;
B -> C: DoWork;
activate C;
C --> B: WorkDone;
destroy C;
B --> A: Request Created;
deactivate B;
A --> User: Done;
deactivate A;
@enduml
'>)
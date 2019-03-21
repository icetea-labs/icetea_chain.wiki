# Javascript Smart Contract - How to
## Introduction

**icetea** supports smart contract written in Javascript. Each contract is executed in a NodeJS restricted environment, where it has access to limited blockchain data and a subset of Javascript & NodeJS features.

## Create the first smart contract

A smart contract is just a regular Javascript. Consider the following one:

```js
return `hello world ${this.getEnv().msg.name}`;
```

Go ahead, deploy the above "contract" to icetea then try calling it.

> You have to specify _contract source mode_ to `Raw JS` when deploying the contract.

## Access blockchain from your smart contract

The contract is provided with a context (i.e. `this`) with the following properties:
1. `address`: address of the contract
2. `balance`: balance of the contract
3. `transfer(destAddress, value)`: transfer token from contract to other account
4. `getEnv()`: return an object which could be used to access blockchain and transaction data. More on this later.
5. `hasState(key)`: check if contract storage has a state
6. `getState(key)`: get a state from contract storage
7. `setState(key, value`): set a state to contract storage.
> State persists between contract invocations. Variables do not.

`getEnv()` return an object with following properties:
1. `msg`: info about current transaction
 - `name`: the message name. Should be mapped to a function of your contract. `msg.name` is `__on_deployed` when contract is deployed, and `__on_received` when someone sends some coin to the contract.
 - `params`: Array of message params. Should be passed to the function to be invoked
 - `sender`
 - `value`
 - `fee`: the amount of coin you want to tip the block producer with the expectation that your transaction might be included into the chain earlier. Default `0`.
2. `block`: info about current block
 - `number`
 - `hash`
 - `timestamp`
3. `loadContract(address)`: a function used to load and execute other contracts.

Bellow is an example:
```js
const msg = this.getEnv().msg;
switch (msg.name) {
  case '__on_deployed':
    this.setState('owner', msg.sender);
    break;
  case 'getValue':
    return this.getState('value');
  case 'setValue':
    if (this.getState('owner') !== msg.sender) {
      throw new Error('Only contract owner can set value');
    }
    if (!msg.params || !msg.params.length) {
      throw new Error('Invalid value');
    }
    this.setState('value', msg.params[0]);
    break;
  default:
    // call unsupported function -> inform caller our function list
    return {
      'getValue': { decorators: ['view'] },
      'setValue': { decorators: ['transaction'] }
    }
}
```

Or use object:
```js
const msg = this.getEnv().msg;
const contract = {
    '__on_deployed': function () {
        this.setState('owner', msg.sender);
    },
    'getValue': function () {
        return this.getState('value');
    },
    'setValue': function (value) {
        if (this.getState('owner') !== msg.sender) {
            throw new Error('Only contract owner can set value');
        }
        if (!msg.params || !msg.params.length) {
            throw new Error('Invalid value');
        }
        this.setState('value', value);
    }
}

// call requested function
if (contract[msg.name]) {
    return contract[msg.name].apply(this, msg.params);
} else {
    // call unsupported function -> inform caller our function list
    return {
        'getValue': { decorators: ['view'] },
        'setValue': { decorators: ['transaction'] }
    }
}
```

> Don't forget to specify _contract source mode_ to `Raw JS` when deploying.

## Auto-binding mode (i.e. decorated class)

To make it easy for people coming from Ethereum Solidity world, _icetea_ ships with "auto-binding" mode, with a built-in wrapper to bind transactions to contract methods, using ES.next's Javascript **decorators**.

> You have to specify _contract source mode_ to `Decorated JS` when deploying the contract.

The above contract could be rewritten with decorator auto-binding as following:

```js
@contract class SimpleStore {
 @state owner = msg.sender;
 @state #value; // private field
 getValue() {
   return this.#value;
 }
 @transaction setValue(value) {
   expect(this.owner === msg.sender, 'Only contract owner can set value');
   expect(value, 'Invalid value');
   this.#value = value;
 }
}
```

> **Note 1** auto-binding mode does not automatically save instance variables to contract storage. You have to either mark the variables with `@state` decorator, or calling `setState` explicitly.

> **Note 2** "fallback" function is not supported. Use `@onReceived` decorator instead.

> **Note 3** Use `expect` instead of `require` for assertion, because in NodeJS `require` is used for other purpose.

## Writing smart contract in other languages

**icetea** also support contracts written with **WebAssembly**. That means you could write smart contracts in C, C++, Golang, Rust and any languages supported by _LLVM_ toolchain. Documentation on how to do this will be provided later.
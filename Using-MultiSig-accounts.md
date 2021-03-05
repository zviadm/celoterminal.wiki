# Multi-signature accounts

MultiSig accounts refer to special type of accounts that require multiple separate 
entities or keys to confirm transactions before they are executed. 

MultiSig accounts are commonly used to secure very sensitive accounts that either hold large
amount of funds directly, or that might have indirect access to large amount of funds through privileged access. 

## MultiSig accounts in Celo Terminal

Celo Terminal comes with the native support for [Celo MultiSig contract](https://github.com/celo-org/celo-monorepo/blob/master/packages/protocol/contracts/common/MultiSig.sol). 

You can either create new MultiSig account or import an existing one using the Accounts app. MultiSig account
has an associated local owner account that proxies the transactions. 

## Using MultiSig account

MultiSig accounts for the most part can be used seamlessly through out Celo Terminal as if they were just another
regular account. Caveat is of course that if a MultiSig account requires multiple signatures to execute a transaction, 
it won't actually execute until other owners confirm it.

NOTE: There is currently a restriction in the implementation such that MultiSig accounts can not deploy new contracts. Thus,
if an app is attempting to deploy a new contract, it will fail for MultiSig accounts.

## MultiSig app in Celo Terminal

To confirm transactions that other owners send, you can install the MultiSig app from the app store. MultiSig app also
provides other functionality to change owners, signature requirements and other properties of the account.


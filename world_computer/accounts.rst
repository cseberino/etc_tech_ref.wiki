Accounts
================================================================================

Accounts are data structures used to manage users and smart contracts.  All
accounts are identified by strings referred to as *addresses*.  Balances of the
native token of ETC, classic ether (or just ether), are also associated with
accounts.  Sending the funds in an account will require access to the associated
wallet containing the private key of the account.  This is to create the
requisite digital signature.  If an account contains a smart contract, then it
will also contain storage associated with that smart contract.  Lastly,
addresses contain nonces will be explained later.

(ADD TABLE WITH THE FOUR FIELDS)

--------------------------------------------------------------------------------
Wallets, Digital Signatures, Public Keys & Private Keys
--------------------------------------------------------------------------------

Every account is associated with a secret random number referred to as the
*private key*.  The private key enables someone to spend the classic ether of
the account.  A second key a derived from private keys and referred to as
*public keys*.  The public keys can be shared.  In order to send funds, users
create transactions and add a string the authenicate the creator as someone with
access to the private key.  The string that accomplishes this is referred to as
a *digital signature*.  See XXXXX for more information on digital signatures.
Because pairs of public and private keys are used to send and receive funds,
they are referred to as *wallets*.

--------------------------------------------------------------------------------
Addresses
--------------------------------------------------------------------------------

Addresses are hashes of the public keys associated with the account.  The public
keys are derived from the private keys.

--------------------------------------------------------------------------------
States
--------------------------------------------------------------------------------

All the values in all accounts at any point in time define the *state* of the
world computer.

--------------------------------------------------------------------------------
Nonces
--------------------------------------------------------------------------------

Nonces are counts of the number of transactions accepted into the blockchain if
the accounts are user accounts.  The nonces of smart contract accounts contain a
count of the number of *new* smart contract accounts created by that smart
contract.

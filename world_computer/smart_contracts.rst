Smart Contracts
================================================================================

They notion of smart contracts was conceived by Nick Szabo in 1994.  They are
software agents that manage agreements.  Software agents refers to software that
is in some sense autonomous.  Smart contract can *specify* contracts like
traditional legal contracts.  However, smart contracts can also *execute*
agreements.  As an example, consider a vending machine.  The vending machine
specifies the conditions, namely the prices, of various items.  The software in
the embedded computer of a vending machine enforces the conditions by only
releasing items when the conditions of the contract have been met.
Automated teller machines (ATMs) are another example. Here is a quote from Szabo
in 1994 showing the promise of smart contracts:

   "A smart contract is a computerized transaction protocol that executes the
    terms of a contract. The general objectives of smart contract design are to
    satisfy common contractual conditions (such as payment terms, liens,
    confidentiality, and even enforcement), minimize exceptions both malicious
    and accidental, and minimize the need for trusted intermediaries. Related
    economic goals include lowering fraud loss, arbitration and enforcement
    costs, and other transaction costs."

Smart contracts can eliminate the ambiguity of legal paper contracts.  This is
because software virtually eliminates uncertainty in its source code.

Some believe that smart contracts will grow in usage and importance eventually
even replacing entire corporations.  Such collections of smart contracts are
referred to as "distributed autonomous enterprises (DAEs)".

The reason smart contracts pertain to the ETC world computer is that it is an
excellent platform to implement smart contracts in.  Clearly critical smart
contracts should be always available in a preferrably transparent trustless
manner.  Those are exactly the properties of the ETC blockchain!
For this reason, programs installed on the ETC world computer are referred to as
smart contracts.

--------------------------------------------------------------------------------
Installation
--------------------------------------------------------------------------------

Installation of smart contracts involves creating a request for the ETC
blockchain referred to as a transaction.  This is done from a user account and
results in the creation of a smart contract account containing the code.

--------------------------------------------------------------------------------
Dapps
--------------------------------------------------------------------------------

Because the ETC world computer is implemented with a network of computers,
applications on the platform are distributed across the world.  Hence, ETC smart
contracts are referred to as distributed applications or "dapps" for short.

--------------------------------------------------------------------------------
Gas
--------------------------------------------------------------------------------

Nearly everything done with the ETC world computer requires computing or storage
resources.  Resource utilization is measured in made up units referred to as
*gas*.  Therefore, installing or executing smart contracts typically requires
gas payments.

--------------------------------------------------------------------------------
Smart Contract Languages
--------------------------------------------------------------------------------

Although it is possible to write the instructions that are directly understood
by the ETC virtual machine, typically programs are written in higher level
source code and compiled to the virtual machine code.  The most popular language
for this is Solidity.  Here is a simple Solidity smart contract that maintains a
counter variable:

.. sourcecode:: javascript

   pragma solidity ^0.4.18;

   /*
   This smart contract maintains a counter which anyone can increment but only
   the author can set to an arbitrary value.
   */

   contract Counter {
           uint    counter;
           address author;

           function Counter() public {
                   counter = 0;
                   author  = msg.sender;
           }

           function increment() public {
                   counter += 1;
           }

           function set(uint new_value) public {
                   if (msg.sender == author) {
                           counter = new_value;
                   }
           }

           function get_counter() public constant returns (uint) {
                   return counter;
           }
   }

Another available smart contract language is Vyper.
Finally, there are various excellent developer tools to assist in writing smart
contracts in any smart contract language.

--------------------------------------------------------------------------------
Multisig
--------------------------------------------------------------------------------

It is possible to write smart contracts that require digital signatures
from multiple accounts.  Such smart contracts are referred to as multisig smart
contracts and they have many uses.

--------------------------------------------------------------------------------
Code Is Law
--------------------------------------------------------------------------------

Smart contract code on the blockchain is immutable.  Also, smart contracts
always execute as programmed.  For these reasons, the philosophy has arisen that
the specification of smart contracts should take precedence over other sources
of interpretation.  This is often referred to as "code is law" principle.

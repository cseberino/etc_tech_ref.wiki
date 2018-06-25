Blocks
================================================================================

Blocks firstly contain transactions and their logs.  They also contain other
information important for mining and security.  These additional fields form
the block *headers*.

(HAVE FIG SHOWING 3 MAIN SECS...HEADER, TXS, LOGS, UNCLES)

--------------------------------------------------------------------------------
Transactions
--------------------------------------------------------------------------------

Transactions are user requests that can send funds, install new smart contracts
or execute existing smart contracts.

--------------------------------------------------------------------------------
Headers
--------------------------------------------------------------------------------

Block headers contain several fields useful in ordering and securing the
blockchain.  They contain several *root hashes*.  These will be explained later.
The header fields are as follows:

(INSERT TABLE OF HEADER FIELDS HERE.)

--------------------------------------------------------------------------------
Root Hashes
--------------------------------------------------------------------------------

Instead of storing large sets of various types of data on the blockchain, they
are encoded into data structures referred to as Merkle Patricia tries and the
hashes of those objects are stored instead.  These hashes are referred to as
*root hashes*.  See the appendix for more
information on Merkle Patricia tries.

--------------------------------------------------------------------------------
Implicit Information
--------------------------------------------------------------------------------

Some may notice that there is no explicit account information in the
blockchain.  The only account information is the state root hash.  To obtain
account information, all the transactions in all the blocks of the blockchain
must be implemented on the ETC virtual machine.  All the while the account
values for all points in time must agree with the state root hash values.

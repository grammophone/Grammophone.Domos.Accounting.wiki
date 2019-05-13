## Overview
Domos supports funds transfers through financial institutions directly. A request for a funds transfer is
captured in `FundsTransferRequest` entities. A request references two accounts; one in property `MainAccount`
which is the target of the amount transferred, ingoing or outgoing, and if the operation is outgoing,
it also references in property `TransferAccount` the account which holds the amount under transfer.
The history of each request is captured the `Events` its property,
containing elements of type `FundsTransferEvent`. Before submitting a transfer to financial institution,
a set of requests are packed into a `FundsTransferBatch` entity whose `Messages` property, containing elements
of type `FundsTransferBatchMessage`, which reflect the history of communication of the Domos platform
with the financial institution about the batch.
![Accounting subdomain of Domos](https://raw.githubusercontent.com/grammophone/Grammophone.Domos.Accounting/master/Images/AccountingDomain.png)

## Creating a `FundsTransferRequest`
Use any of the `CreateFundsTransferRequestAsync` overloads of `AccountSession` to create a `FundsTransferRequest`.
High-level overloads take as input implementations of `ITransferableFundsHolder`
or `ITransferableFundsHolderWithBankAccount`, which specify the `MainAccount` and `TransferAccount` to
use, and optionally an `IBankingDetail` implementation which holds encrypted banking info to which
the transfer refers to. There are also low-level overloads where `MainAccount`, `TransferAccount` and
`EncryptedBankAccountInfo` are specified arbitrarily.
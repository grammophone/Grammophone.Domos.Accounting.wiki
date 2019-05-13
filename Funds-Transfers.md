## Overview
Domos supports funds transfers through financial institution gateways directly. A request for a funds transfer is
captured in `FundsTransferRequest` entities. A request captures the `Amount` transferred,
the encrypted banking information submitted to the gateway and references two accounts; one in property `MainAccount`
which is the target of the amount transferred, ingoing or outgoing, and if the operation is outgoing,
it also references in property `TransferAccount` the account which holds the amount under transfer.
The history of each request is captured the `Events` its property,
containing elements of type `FundsTransferEvent`. Before submitting a transfer to financial institution,
a set of requests are packed into a `FundsTransferBatch` entity whose `Messages` property, containing elements
of type `FundsTransferBatchMessage`, which reflect the history of communication of the Domos platform
with the financial institution about the batch.
![Accounting subdomain of Domos](https://raw.githubusercontent.com/grammophone/Grammophone.Domos.Accounting/master/Images/AccountingDomain.png)

## Creating a funds transfer request
Use any of the `CreateFundsTransferRequestAsync` overloads of `AccountSession` to create a `FundsTransferRequest`.
High-level overloads take as input implementations of `ITransferableFundsHolder`
or `ITransferableFundsHolderWithBankAccount`, which specify the `MainAccount` and `TransferAccount` to
use, and optionally an `IBankingDetail` implementation which holds encrypted banking info to which
the transfer refers to. There are also low-level overloads where `MainAccount`, `TransferAccount` and
`EncryptedBankAccountInfo` are specified arbitrarily. All overloads return `AccountingSession.ActionResult`
for easy interface with the Workflow of Domos Logic.
See [Interface to Logic's Workflow](https://github.com/grammophone/Grammophone.Domos.Accounting/wiki/Interface-to-Logic's-Workflow)
if a workflow state transition is bound to a funds transfer operation.

## Batching funds transfer requests
Enroll a collection of funds transfer requests under a `FundsTransferBatch` using `EnrollRequestsIntoBatchAsync` by
specifying a `CreditSystem` representing the financial operations gateway
and the set of requests given as `IQueryable<FundsTransferRequest>`.

## Adding messages to a batch
Use method `AddFundsTransferBatchMessageAsync` of `AccountingSession` in order to record communication
with the financial institution gateway about a batch.

## Add an event to a funds transfer request.
Use one of the `AddFundsTransferEventAsync` overloads to record an event for a request in a batch.
Depending on the event's `Type`, default accounting is executed moving funds between the request's
`MainAccount`, `TransferAccount` and the batch's `CreditSystem`. If you want to append more `Posting`s
or `Remittances` to the `Journal` being produced, specify a function to do so in the `asyncJournalAppendAction`
argument. All method overloads return the standard `AccountingSession.ActionResult` which facilitates
connection with the Workflow of Domos Logic.
See [Interface to Logic's Workflow](https://github.com/grammophone/Grammophone.Domos.Accounting/wiki/Interface-to-Logic's-Workflow)
if a workflow state transition is bound to a funds transfer operation.

The above standard or additional accounting only runs if the event is successfully digested.
Successful digestion is marked when the `exception` argument in the method overloads is null,
otherwise no accounting is run and the exception is serialized in binary form into the `ExceptionData`
property of `FundsTransferEvent`. If this property is null, it signifies that the event is properly digested,
otherwise the consuming of the event must be either retried or a different event could be received thereon.
Use method `GetFundsTransferEventException` of `AccountingSession` to
obtain the exception recorded in the event, if any. Events with digestion failures are automatically recorded
by Domos Logic components which understand funds transfer communication, like `FundsTransferManager`
and `WorkflowFundsTransferManager`. Form more information, see
Domos [Logic](https://github.com/grammophone/Grammophone.Domos.Logic).
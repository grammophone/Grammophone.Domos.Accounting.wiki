## Overview

One of the design requirements of Domos is the ability to integrate accounting as workflow state transitions pre-actions of the Domos [Logic](https://github.com/grammophone/Grammophone.Domos.Logic) layer. The goal is to make a workflow state transition execution include all accounting required as an atomic operation.

## Interfacing to Domos Logic
For easy interface with Domos Logic workflow actions, make your `AccountingSession` methods return
an instance of the nested type `AccountingSession.ActionResult`. This type has two optional properties to set,
`Journal` and `FundsTransferEvent`. In your implementation of `AccountingAction.ExecuteAccountingAsync` method,
call the `AccountingSession` method which sets any of these your accounting operation has produced.
The `ExecuteAccountingAsync` method is automatically invoked with elevated entity access rights.
The `AccountingSession.ActionResult` type enables use of the Logic's `AccountingAction` abstract class which,
when derived from, takes care of connecting the accounting results to the `StateTransition` being produced.
Of course, you are not limited to this helper action class and you can always
create an action class directly derived from Logic's base `WorkflowAction` abstract class or even
implement `IWorkflowAction` interface yourself from scratch. In this case,
manual linking of the produced `StateTransition` to the accounting `Journal` or `FundsTransferEvent` is
left to the implementer, if so needed. The implementer also has to elevate entity access rights
manually using either `GetElevatedAccessScope` or `ElevateTransactionAccessRights` method of
`WorkflowAction` class.

For more information, see Workflow of Domos [Logic](https://github.com/grammophone/Grammophone.Domos.Logic).
## Create and persist a `Journal`
In your `AccountingSession` derivatives, you define the methods for creating and inspecting
accounting operations. In a method for creating a journal, use `CreateJournalForEntity` method to create
any empty `Journal`, or create it via any manual way. Then add postings and remittances to it
provided by `CreatePostingForJournal` and `CreateRemittanceForJournal` or by any manual method.
A `Posting` is an amount move between internal accounts of a Domos domain, and all postings
in a journal must have zero sum in a usual double-entry fashion.
`Remittance` is an optional component of a `Journal` and reflects transfer of an amount
outside the boundary of accounts specified in a Domos domain, flowing through a financial gateway
specified by a `CreditSystem` entity. The sum of amounts of remittances in a journal need not be zero.

![Accounting subdomain of Domos](https://raw.githubusercontent.com/grammophone/Grammophone.Domos.Accounting/master/Images/AccountingDomain.png)

Set the accounts and the amounts referenced by postings and remittances by obtaining the required entities using
the `DomainContainer` property. When the `Journal` is fully defined,
check whether the accounts involved have sufficient balance via one of the
`EnsureSufficientBalances` method overloads. These methods throw `NegativeBalanceException` when
at least one of the designated accounts have insufficient balance. The full result of this check
is reported in property `FutureBalancesByAccount` of `NegativeBalanceException`.
You can also obtain this result without causing an exception by invoking `PredictAccountBalances`.
Then, when the journal ready for execution and persistence,
invoke the `ExecuteJournalAsync` method. This method will throw `BalanceException` if the algebraic sum
of `Posting`s amounts in the journal doesn't sum to zero, or `JournalAlreadyExecutedException` if by
mistake you try multiple executions of the same `Journal`.

![AccountingSession diagram](https://raw.githubusercontent.com/grammophone/Grammophone.Domos.Accounting/master/Images/AccountingSession.png)
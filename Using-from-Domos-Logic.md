## Invoking methods in an `AccountingSession` from a Domos Logic `Manager`
In typical Domos Logic architectures, for an additional line of defense,
most of the accounting entities are setup to be protected by Domos entity access security
so there are no read or write rights on them in general, and only limited read access is given to
system administrators. Thus the best practice for a Logic `Manager` method invoking accounting
is to let Domos transparent entity access checking to validate entity arguments, to perform any manual validation as
required and then, after full sanity check, elevate the entity security access by using the Logic `Manager`'s `GetElevatedAccessScope` or `ElevateTransactionAccessRights` methods
in order for the `AccountingSession` to be able to produce accounting journals as needed.

## Invoking methods in an `AccountingSession` from a Domos Logic `WorkflowAction`
The same transaction and security principles hold for implementations derived from `WorkflowAction` directly,
where methods `GetElevatedAccessScope` and `ElevateTransactionAccessRights` are available here as well.
If though you derive from the specialized `AccountingAction` subclass of `WorkflowAction`, the
entity access rights are elevated automatically.

See Domos [Logic](https://github.com/grammophone/Grammophone.Domos.Logic) for more details.
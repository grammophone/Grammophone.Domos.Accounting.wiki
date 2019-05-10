## How to use the constructors of `AccountingSession`
In order to construct an `AccountingSession` derivative, a configuration section name must be provided
where dependencies are defined in Unity syntax, 
an acting user must be specified and optionally a domain container must be supplied,
otherwise the domain container will be resolved from the configuration section.
The acting user can be either passed directly or a lambda expression defining her can be given.

The dependencies defined in the configuration section are available through the `Settings` property.

When used by a [Grammophone.Domos.Logic](https://github.com/grammophone/Grammophone.Domos.Logic) `Manager`,
an `AccountingSession` can share the same configuration section with the logic layer, so things like
domain container resolution and others don't need to be specified twice. In addition, when used by
a `Manager`, use the constructor which requires an existing domain container and pass the `Manager`'s
`DomainContainer` property. This ensures that:

* Any operations in the accounting session roll under any existing transaction scope.
* As a consequence of the first point, database deadlocks are avoided.
* Domos entity access security is observed, which is defined at the logic layer, unless specifically overriden.

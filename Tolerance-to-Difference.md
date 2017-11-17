# What is it?

The degree to which an actual result can differ from the expected result before a state-based test will fail.

# Examples

* A record contains a timestamp for when it was updated
* An invoice uses live exchange rates
* A calculation uses floating-point arithmetic

# When is it used?

When the exact result of an operation is unknown, incorporating some tolerance can be a pragmatic move.

Bear in mind that too little tolerance can lead to false negatives, and too much tolerance can lead to false positives.

Consider [[Controlling the Variability]] in the system.

Consider generalising the rules into a [[Property|Property-Based Testing]] of the system, rather than relying on specific cases.

Beware of situations where the tolerance shifts significantly. 
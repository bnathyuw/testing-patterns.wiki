# What is it?

Outside-In [[Test-Driven Development]] makes use of [[Acceptance Test-Driven Development]] to provide a double loop of testing feedback.

In the outer loop, [[Acceptance Test]]s test the system as a [[Black Box]], often supplying fairly comprehensive [[Examples|Specification By Example]] of behaviour.

In the inner loop, the implementation of the behaviour is driven class-by-class, focusing on their [[Interactions|Interaction Testing]].

Unlike [[Classic Test-Driven Development]], in which the design evolves through [[Refactoring]], in Outside-In Test-Driven Development a certain amount of design is required before much implementation can be written.
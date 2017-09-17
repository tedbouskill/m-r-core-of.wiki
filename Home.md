# History

Often there are well known existing solutions that are not given a trendy name without any fanfare that is successfully used for years without any fanfare. Event sourcing and CQS (Command Query Separation) or CQRS (Command Query Responsibility Separation) are two examples.  They are often described as being complex solutions with specific technology, however, that complexity can be introduced by the implementation details of the technology used, not necessarily the concept.

## Event Sourcing
The core concept with this pattern is storing the events that create the current state of an object.  A sample I've seen uses inventory tracking as the problem to be solved.  In an inventory system, a product will have a running total at a given location like a warehouse or a shop.  As products are sold or are stocked, tracking the events that add or remove from the total has value, however, there are types of event sourcing that have been in use for decades and are rarely mentioned.

* Banking Transactions
* Undo/Redo in Editing Applications
* Version Control Systems

## CQS/CQRS
In this pattern, the goal is to differentiate the commands that change state from requests to view current state. Once again an easy to understand example is inventory tracking.  While there may be events that reduce or add to the inventory via a sale at a register or restocking a warehouse, viewing the inventory is a separate concern, however, there are existing solutions that have been in use for decades in existing systems.

* Banking
* Version Control
* POS Systems
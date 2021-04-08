NRules is a production rules engine for .NET, based on the [Rete](http://en.wikipedia.org/wiki/Rete_algorithm) matching algorithm. Rules are authored in C# using internal DSL.

NRules is also an inference engine, where, unlike with scripting engines, there is no predefined order in which rules are executed.
Instead, inference engine figures out which rules should be activated based on the facts given to it, and then executes them according to a conflict resolution algorithm.

To learn more, go to the corresponding sections of the NRules wiki.

## Getting Started
Get up to speed quickly with this walkthrough guide of how to install and use NRules.
- [[Getting Started]]

## Contents
- [[Architecture]]
- [[Fluent Rules DSL]]
- [[Fluent Rules Loading]]
- [[Reactive LINQ Queries]]
- [[DSL Extensions]]
- [[Rule Dependencies]]
- [[Forward Chaining]]
- [[Agenda Filters]]
- [[Unit Testing Rules]]
- [[Diagnostics]]

### Advanced Topics
- [[Creating Rules at Runtime|Rule Builder]]
- [[AOP with Action Interceptor|Action Interceptor]]
- [[Custom Expression Compiler|Expression Compiler]]

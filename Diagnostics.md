NRules has several facilities to monitor execution and troubleshoot issues with the rules.

There is an event model where one can hook into the engine at various points of the execution cycle. 
NRules does not directly integrate with any of the .NET logging frameworks, so use these events to hook up the logging framework that your application is using.

There is also Visual Studio debugger visualizer that can render a working session with the rules engine as a graph representation of the Rete network, which can greatly assist in understanding of what goes on in the rules engine behind the scenes in a concrete scenario.

## Execution Event Model
Rules engine lifecycle events for a given rules session are exposed via an event provider accessible via the `ISession` interface. Also, events for all sessions are exposed via the event provider accessible via the 'ISessionFactory' interface (sender object for each event references the actual session object that raised the event).

Event provider exposes the following execution events, grouped by the category:
- Working Memory Events
  - FactInsertingEvent
  - FactInsertedEvent
  - FactUpdatingEvent
  - FactUpdatedEvent
  - FactRetractingEvent
  - FactRetractedEvent
- Agenda Events
  - ActivationCreatedEvent
  - ActivationUpdatedEvent
  - ActivationDeletedEvent
  - RuleFiringEvent
  - RuleFiredEvent
- Error Handling Events
  - LhsExpressionFailedEvent
  - AgendaExpressionFailedEvent
  - RhsExpressionFailedEvent
- Expression Trace Events
  - LhsExpressionEvaluatedEvent
  - AgendaExpressionEvaluatedEvent
  - RhsExpressionEvaluatedEvent

```c#
ISession session = factory.CreateSession();
session.Events.FactInsertedEvent += OnFactInsertedEvent;
session.Events.FactUpdatedEvent += OnFactUpdatedEvent;
session.Events.FactRetractedEvent += OnFactRetractedEvent;
session.Events.ActivationCreatedEvent += OnActivationCreatedEvent;
session.Events.ActivationUpdatedEvent += OnActivationUpdatedEvent;
session.Events.ActivationDeletedEvent += OnActivationDeletedEvent;
session.Events.RuleFiringEvent += OnRuleFiringEvent;

//...

private static void OnRuleFiringEvent(object sender, AgendaEventArgs e)
{
    Console.WriteLine("Rule about to fire {0}", e.Rule.Name);
}
```
  
## Debugger Visualizer
Debugger visualiser is an add-on component for Visual Studio that adds visualization capabilities for certain .NET types.
Debugger visualizer that comes with NRules adds such visualization capability for `NRules.Session` type. It also requires a [DGML](http://en.wikipedia.org/wiki/DGML) visualization feature, which must be enabled when installing Visual Studio.

NRules debugger visualizer is not packaged, so you need to clone NRules git repository from github and build it yourself. Make sure to clone exactly the same version of the repo as the version of NRules library you are using in your project.
After building, get the contents of `<Repo Root>\binaries\NRules.Debugger.Visualizer\net45` folder and copy to `<Documents>\Visual Studio <Version>\Visualizers`. See #162 if you are having issues with the visualizer under Visual Studio 2017.

If installed correctly, any time you debug a program that uses NRules, a magnifying glass icon will appear next to the instances of ```ISession``` in the watch window.
Click on the magnifying glass to open a graphical view of that instance of the rules engine working session.

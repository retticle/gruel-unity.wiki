# FlowMachine
**Description:** A FlowMachine is kind of like a state machine, except it "flows" through each state in a linear order. Each FlowMachine will have a series of Flows (kind of like a state), after a flow is finished the FlowMachine will move on to the next, checking if it should run, or skip to the next one.

## **Creating a FlowMachine**
To create a new instance of FlowMachine use the standard construction syntax, passing in a name for it. This name is used for debugging/logging purposes only.
``` C#
_flowMachine = new FlowMachine("Game");
```

## **Adding flows**
Since `FlowMachine` isn't a component unfortunately we don't have the option of being able to drag references to our flows into it. So we'll have to add them using the `AddFlow` method.
``` C#
_flowMachine.AddFlow(_myFlow);
```

However, if the class creating the FlowMachine is a component, and our flows are components we can store references to our flows in a serialized field, and then add them when our component is initialized.
``` C#
[SerializedField] private Object[] _flows;
private FlowMachine _flowMachine;

private void Awake() {
	_flowMachine = new FlowMachine("MyFlowMachine");

	for(int i = 0, n = _flows.Length; i < n; i++) {
		_flowMachine.AddFlow((IFlow)_flows[i]);
	}

	_flowMachine.StartFlow();
}
```

![Serialized array of flows inspector screenshot](0.1/images/flowmachine/flowmachine_serializedflows_inspector.png)

## **Starting the FlowMachine**
When ready, the flow can be started using the `StartFlow` method.
``` C#
_flowMachine.StartFlow();
```

## **Stopping the FlowMachine**
``` C#
_flowMachine.StopFlow();
```

## **API**
* **Constructors:**
  * FlowMachine(`string` flowMachineName)
  
* **Methods:**
  * AddFlow(`IFlow` flow)
  * StartFlow(`Action` onFlowComplete = null)
  * StopFlow()

# IFlow
**Description:** `IFlow` is the interface that flows need to implement. This means that any class can be a flow.

## **Creating a new flow**
To create a new flow make a class that implements the `IFlow` interface.
``` C#
public class MyFlow : IFlow {
	public string FlowName => ToString();
	public bool ShouldRun => true;

	public Coroutine RunFlow() {
		return CoroutineRunner.StartCoroutine(FlowCor());
	}

	private IEnumerator FlowCor() {
		...
	}
}
```

## **API**
* **Properties:**
	* `string` FlowName
	* `bool` ShouldRun

* **Methods:**
	* `Coroutine` RunFlow()
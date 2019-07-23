# StateMachine
## **Create a new StateMachine**
To create a new instance of StateMachine use the standard construction syntax, passing in a name for it. This name is used for debugging/logging purposes only.

``` C#
_stateMachine = new StateMachine("MyStateMachine");
```

New StateMachines start off in an uninitialized state. Checking the `State` property will return -1.

## **Adding states**
States can be added to the StateMachine using it's `AddState` method. They can be any class that implements the `IState` interface. They can be new classes that don't inherit from anything, or even components.

The `AddState` method has 2 parameters. An integer the StateMachine will use as its key, and a reference to the state class. In the example below an enumeration casted to an integer is used.

``` C#
_stateMachine.AddState((int)EState.MyState, new MyState());
_stateMachine.AddState((int)EState.MySecondState, _mySecondState);
```

## **Changing states**
The current state can by changed by using StateMachine's `State` property. Simply assign it a new integer.

``` C#
_stateMachine.State = (int)EState.MyState;
```

## **API**
* **Constructors:**
	* StateMachine(`string` stateMachineName)

* **Properties:**
	* `int` State
	* `int` PreviousState

* **Methods**
  * AddState(`int` stateId, `IState` state)

# IState
## **Create a new state**
Any class can be a state, it just needs to implement the IState interface.

Here is a simple example.
``` C#
public class MyState : IState {
#region Properties
	public string StateName => EState.MyState.ToString();
#endregion Properties

#region Public Methods
	public void StateEnter() {
		Debug.Log("MyState.StateEnter");
	}

	public void StateExit() {
		Debug.Log("MyState.StateExit");
	}

	public void StateTick() {
		Debug.Log("MyState.StateTick");
	}
#endregion Public Methods
}
```

## **IState API**
* **Properties:**
  * `string` StateName

* **Methods**
  * StateEnter()
  * StateExit()
  * StateTick()
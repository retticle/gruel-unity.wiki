# CoroutineRunner
**Type:** `Component`  
**Description:** CoroutineRunner is a singleton component that manages running coroutines.

CoroutineRunner can be used in situations where coroutines can't normally be started, like from classes that do not inherit from `MonoBehaviour`.

Coroutines can be started two different ways.
## 1. The traditional way
This works pretty much as you would expect, the coroutine is started on the `GameObject` the `CoroutineRunner` component was attached to.

This has 2 consequences:
1. Even if the calling Class or GameObject is destroyed, the coroutine will continue.
2. The calling class doesn't need to be a component.

``` C#
CoroutineRunner.StartCoroutine(MyCoroutine());
```

## 2. Using ManagedCoroutines
``` C#
CoroutineRunner.StartManagedCoroutine(MyCoroutine());
```

From this perspective both of these solutions look the same, but the difference is we get a `ManagedCoroutine` back instead. The advantages of using a `ManagedCoroutine` is we can easily check if it's still running using it's `IsRunning` property.

## **API**
* **Methods:**
  * Init()
  * `Coroutine` StartCoroutine(`IEnumerator` coroutine)
  * `ManagedCoroutine` StartManagedCoroutine(`IEnumerator` coroutine)
  * StopCoroutine(`Coroutine` coroutine)

# ManagedCoroutine
**Description:** ManagedCoroutine is a small coroutine wrapper that offers some convenience properties and methods.

## **API**
* **Constructors:**
  * ManagedCoroutine(`IEnumerator` routine)

* **Properties:**
  * `bool` IsRunning
  * `Coroutine` RootRoutine
  * `Coroutine` ChildRoutine

* **Methods:**
  * Stop()
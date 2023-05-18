# Singleton<T>

## Definition

Namespace : Nazio_LT.Tools.Core

Assembly : com.nazio_lt.ncore.dll

The singleton is a design pattern, whose objective is to restrict the instantiation of a class to a single object. The global access to it will be provided.

**In this page :**

```csharp
public abstract class Singleton<T> : MonoBehaviour where T : Singleton<T>
```

### ****Type Parameters****

**T**

Type of the object inheriting the singleton

**Inheritance :** UnityEngine.MonoBehaviour

## Public Properties

| Name | Type | Description |
| --- | --- | --- |
| instance | T | The only one instance of the object. |

## Protected Properties

| Name | Type | Description |
| --- | --- | --- |
| dontDestroyOnLoad | bool | Will the object be destroyed when new scene is loaded ? |

## Protected Methods

| Name | Type | Description |
| --- | --- | --- |
| TryMakeThisTheInstance | void | Will try to make the target object the new instance. Else it destroy it. |

## Public Static Methods

| Name | Type | Description |
| --- | --- | --- |
| Destroy instance | void | Destroy the current instance if it exist. |

## Protected Static Methods

| Name | Type | Description |
| --- | --- | --- |
| ExecuteIfInstance | void | Execute a callback if an instance exist. |
# FoldableOutSerializedObject<T>

## Definition

Namespace : Nazio_LT.Tools.Core

Assembly : com.nazio_lt.ncore.dll

A class wich serialize a scriptableObject in the gameObject inspector.

**In this page :**

```csharp
[System.Serializable]
public struct FoldableOutSerializedObject<T>(System.Action updateCallback)
```

### ****Type Parameters****

**T where T : UnityEngine.ScriptableObject**

Type of the scriptable object.

## Public Properties

| Name | Type | Description |
| --- | --- | --- |
| ScriptableObject | T | Return the ScriptableObject |
| foldout | bool | If the editor panel is open. |

## Private Serialized Properties

| Name | Type | Description |
| --- | --- | --- |
| scriptableObject | T | Serialized scriptable object |
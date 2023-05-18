# MinMax

## Definition

Namespace : Nazio_LT.Tools.Core

Assembly : com.nazio_lt.ncore.dll

The MinMax is a class wich contains a minimum and a maximum values. These values can be modified by adding other values if they are not included in the MinMax range.

**In this page :**

```csharp
public struct MinMax(float min, float max)
```

## Public Properties

| Name | Type | Description |
| --- | --- | --- |
| Min | float | Minimum value. |
| Max | float | Maximum value. |

## Public Methods

| Name | Type | Description |
| --- | --- | --- |
| AddValue | void | Change the max or min if value isn’t in the MinMax range. |
| Reset | void | Reset the MinMax. |
| Contain | bool | Return if the value is in the MinMax range. |
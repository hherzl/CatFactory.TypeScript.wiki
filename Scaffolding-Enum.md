# Scaffolding Enum

```csharp
var definition = new TypeScriptEnumDefinition
{
    Name = "Direction",
    Sets =
    {
        new NameValue("Up", "100"),
        new NameValue("Down", "200"),
        new NameValue("Right", "300"),
        new NameValue("Left", "400")
    }
};

TypeScriptEnumBuilder.CreateFiles(ScaffoldingPaths.TsFilesPath, string.Empty, true, definition);
```

Output code:

```typescript
export  enum Direction {
	Up = 100,
	Down = 200,
	Right = 300,
	Left = 400
}
```

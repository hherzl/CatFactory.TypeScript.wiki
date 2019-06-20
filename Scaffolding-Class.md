# Scaffolding Class

```csharp
var definition = new TypeScriptClassDefinition
{
    Documentation = new Documentation("Represents a product in wharehouse"),
    Name = "Product",
    Fields =
    {
        new FieldDefinition(AccessModifier.Public, "number", "id"),
        new FieldDefinition(AccessModifier.Public, "string", "productName"),
        new FieldDefinition(AccessModifier.Public, "number", "categoryId"),
        new FieldDefinition(AccessModifier.Public, "string", "unitPrice"),
        new FieldDefinition(AccessModifier.Public, "string", "description"),
        new FieldDefinition(AccessModifier.Public, "string", "tags"),
        new FieldDefinition(AccessModifier.Public, "Date", "releaseDate")
    }
};

TypeScriptClassBuilder.CreateFiles(@"C:\Projects", string.Empty, true, definition);
```

Output code:

```typescript
/** Represents a product in wharehouse */
export class Product {
	public id: number;
	public productName: string;
	public categoryId: number;
	public unitPrice: string;
	public description: string;
	public tags: string;
	public releaseDate: Date;
}
```

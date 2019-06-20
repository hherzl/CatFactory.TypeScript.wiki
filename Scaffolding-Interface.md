# Scaffolding Interface

```csharp
var definition = new TypeScriptInterfaceDefinition
{
    Name = "IWarehouseService",
    Methods =
    {
        new MethodDefinition("Response", "getProducts", new ParameterDefinition("string", "productName")),
        new MethodDefinition("Response", "getProduct", new ParameterDefinition("Product", "entity"))
    }
};

definition.AddImport("Response", "./Response");
definition.AddImport("Product", "./Product");

TypeScriptInterfaceBuilder.CreateFiles(ScaffoldingPaths.TsFilesPath, string.Empty, true, definition);
```

Output code:

```typescript
import { Response } from './Response';
import { Product } from './Product';

export interface IWarehouseService {
	getProducts(productName: string): Response;
	getProduct(entity: Product): Response;
}
```

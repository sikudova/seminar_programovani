# Cvičení 52: přetěžování metod (method overloading)

**Cíl:** naučit se používat přetěžování metod

Přetěžování metod (anglicky _method overloading_) je technika, která umožňuje mít více metod **se stejným názvem**, ale **s odlišnými parametry** (jejich pořadím, datovými typy nebo počtem).

Překladač vybere správnou variantu podle toho, jaké argumenty při volání předáte.

## Příklad

Vytvoř metodu `Add` ve třech variantách, každá vrátí součet zadaných vstupů:

```csharp
static int Add(int a, int b);
static int Add(int a, int b, int c);
static double Add(double a, double b);
```

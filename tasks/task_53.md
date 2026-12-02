# Cvičení 53: jednorozměrné pole

**Cíl:** ukázat si práci s jednorozměrným polem

## Jednorozměrné pole

Jednorozměrné pole je v C# datový typ, který umožňuje uložit více hodnot stejného datového typu (pod jednou proměnnou).

K jednotlivým prvkům pole se přistupuje pomocí indexů (indexace).

_An array is a data structure that contains a number of variables that are **accessed through computed indices**. The variables contained in an array are each called an **element** of that array. All elements of that array have **the same type**, and this type is called the element **type of the array**._

Základní vlastnosti pole:
* indexace od `0` po `n-1`, kde `n` je délka pole,
* pole má pevnou velikost, po vytvoření nelze měnit,
* pole je **referenční typ** (proměnná obsahuje odkaz na adresu pole v paměti).

 _A single-dimensional array is a sequence of like elements. You access an element through its index. The index is the element's ordinal position in the sequence. The first element in the array is at index 0. You create a single-dimensional array by using the new operator and specifying the array element type and the number of elements._

Příklad deklarace a inicializace pole:

```csharp
int[] array = new int[5];
string[] weekDays = ["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"];

Console.WriteLine(weekDays[0]);
Console.WriteLine(weekDays[1]);
```

Další možnosti deklarace a inicializace:

```csharp
string[] array = new string[2]; // creates array of length 2, default values
string[] array = new string[] { "A", "B" }; // creates populated array of length 2
string[] array = { "A" , "B" }; // creates populated array of length 2
string[] array = new[] { "A", "B" }; // creates populated array of length 2
string[] array = ["A", "B"]; // creates populated array of length 2
```

Deklarace pole bez inicializace (naplní se defaultními hodnotami):

```csharp
int[] array;
```

### Procházení jednorozměrného pole

K procházení pole se používají cykly, nejčastěji `for` cyklus a `foreach` cyklus.

Cyklus `for` pracuje s číselným indexem (obvykle `i` od `0` do `Length - 1`). Prvky je možné pomocí indexu číst i měnit.

```csharp
int[] scores = { 10, 20, 30, 40 };

for (int i = 0; i < scores.Length; i++)
{
    scores[i] += 5; // Přičte 5 přímo k prvku na indexu i
    Console.WriteLine($"Index {i}: {scores[i]}");
}
```

Cyklus `foreach` prochází pole prvek po prvku od prvního k poslednímu bez nutnosti ručně spravovat index nebo délku pole.

```csharp
string[] items = { "Meč", "Štít", "Lektvar" };

foreach (string item in items)
{
    Console.WriteLine(item);
}
```

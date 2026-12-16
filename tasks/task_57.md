# Cvičení 57: načítání čísel

**Cíl:** procvičení práce s jednorozměrným polem

Vytvořte program, který se uživatele zeptá na počet prvků, postupně načte jednotlivá čísla do jednorozměrného pole.

Dále vytvořte následující metody:
* `CreateArray(int size)` – vytvoří a vrátí nové jednorozměrné pole o zadané velikosti,
* `FillArray(int[] array)` – v cyklu se pro každý prvek pole zeptá uživatele na zadání čísla a uloží ho do pole,
* `CalculateSum(int[] array)` – vrátí součet všech prvků v poli,
* `FindMax(int[] array)` – najde a vrátí největší prvek v poli,
* `FindMin(int[] array)` – najde a vrátí nejmenší prvek v poli,
* `PrintArray(int[] array)` – vypíše pole ve formátu `[a, b, c]`,
* `CalculateAverage(int[] array)` – spočítá a vrátí aritmetický průměr prvků v poli,
* `CountEven(int[] array)` – spočítá a vrátí, kolik je v poli sudých čísel,
* `CreateReversedArray(int[] array)` – vytvoří a vrátí nové pole s prvky v obráceném pořadí; původní pole zůstane nezměněné,
* `SwapElements(int[] array, int indexA, int indexB)` – prohodí v poli dva prvky na zadaných indexech (ošetřete neplatné indexy),
* `MultiplyArray(int[] array, int multiplier)` – vynásobí každý prvek v poli zadaným číslem přímo v původním poli.

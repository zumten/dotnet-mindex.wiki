This class is the core of Mindex. It gives quick access to multi-level BinarySearch.

```csharp
public class ArraySegmentCollection<TRow>
{
    // Properties
    public ArraySegment<TRow>[] Segments { get; }
    public bool IsSearchable { get; }
    public int TotalCount => ArrayUtilities<TRow>.TotalCount(Segments);

    // Constructors
    public ArraySegmentCollection(TRow[] items);
    public ArraySegmentCollection(ArraySegment<TRow>[] segments, bool isSearchable);

    // Public functions
    public ArraySegmentCollection<TRow> ReduceByValues<TColumn>(Func<TRow, TColumn> getColumn, TColumn[] valuesToSearch, IComparer<TColumn> comparer);
    public ArraySegmentCollection<TRow> ReduceByRange<TColumn>(Func<TRow, TColumn> getColumn, TColumn start, TColumn end, IComparer<TColumn> comparer, bool preserveSearchability = false);
    public TRow[] Materialize();
    public TRow[] Materialize(Func<TRow, bool> predicate);
}
```

The concept is to build an array of elements sorted for specific needs and then reduce the result set multiple times using the *same order of criterias*.

```csharp
Import[] sortedImports = listOfImports
    .OrderBy(i => i.Origin)
    .ThenBy(i => i.ImportState)
    .ThenBy(i => i.QuantityType)
    .ThenBy(i => i.Date)
    .ToArray();

Import[] filteredImports = new ArraySegmentCollection<Import>(sortedImports)
    .ReduceByValues(i => i.Origin, new string[] {"CANADA", "UNITED STATES", "MEXICO"}, Comparer<string>.Default)
    .ReduceByValues(i => i.ImportState, new string[] { "Delhi" }, Comparer<string>.Default)
    .ReduceByValues(i => i.QuantityType, new string[] {"W", "M"}, Comparer<string>.Default)
    .ReduceByRange(i => i.Date, new DateTime(2015, 5, 1), new DateTime(2015, 5, 14), Comparer<DateTime>.Default)
    .Materialize();
```
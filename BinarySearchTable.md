This class is the core of Mindex. It gives quick access to multi-level BinarySearch.

```csharp
public class BinarySearchTable<TRow>
{
    // Properties
    public ArraySegment<TRow>[] Segments { get; }
    public bool IsSearchable { get; }
    public int TotalCount { get; }

    // Constructors
    public ArraySegmentCollection(TRow[] items);
    public ArraySegmentCollection(ArraySegment<TRow>[] segments, bool isSearchable);

    // Public functions
    public ArraySegmentCollection<TRow> ReduceByValues<TColumn>(Func<TRow, TColumn> getColumn, TColumn[] valuesToSearch, IComparer<TColumn> comparer = null);
    public ArraySegmentCollection<TRow> ReduceByRange<TColumn>(Func<TRow, TColumn> getColumn, TColumn start, TColumn end, IComparer<TColumn> comparer = null, bool preserveSearchability = false);
    public TRow[] Materialize();
    public TRow[] Materialize(Func<TRow, bool> predicate);
}
```

The concept is to build an array of elements sorted for specific needs and then reduce the result set multiple times using the **same order of criterias**.

```csharp
// Building the search table
Import[] sortedImports = listOfImports
    .OrderBy(i => i.Origin)
    .ThenBy(i => i.ImportState)
    .ThenBy(i => i.QuantityType)
    .ThenBy(i => i.Date)
    .ToArray();

// Defining the filters
string[] origins = {"CANADA", "UNITED STATES", "MEXICO"};
string[] importStates = { "Delhi" };
string[] quantityTypes = {"W", "M"};
DateTime fromDate = new DateTime(2015, 5, 1);
DateTime toDate = new DateTime(2015, 5, 14);

// Applying filters
Import[] filteredImports = new ArraySegmentCollection<Import>(sortedImports)
    .ReduceByValues(i => i.Origin, origins)
    .ReduceByValues(i => i.ImportState, importStates)
    .ReduceByValues(i => i.QuantityType, quantityTypes)
    .ReduceByRange(i => i.Date, fromDate, toDate)
    .Materialize();
```
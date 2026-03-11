The command tries to print values and objects are parseable PowerShell expression whenever possible.

## Basics

Use `Trace-Value` when you want to print directly to the console; and `Format-Value` when you want a formatted string value.
Both commands aim to produce readable and parseable PowerShell-like output.

```powershell
1, "abc", @{ A = 1 } | Trace-Value

Format-Value @{ Active = $true }
```

### Primitives

```powershell
$Null
$True
$False
1
1.0
1L
'This is some string'
[StringComparison] 'InvariantCultureIgnoreCase'
[datetime] '1970-01-01T01:23:45.000Z'
[guid] '00000000-0000-0000-0000-000000000000'
[Object]
```

> There would be a slight different in output for `Format-Value` if the root object is primitive.

### Collections

An ArrayList:

```powershell
[Collections.ArrayList] @(
  [PSCustomObject] @{
    Id = 1
  },
  [PSCustomObject] @{
    Id = 2
  }
)
```

### Dictionaries

Hashtable with both key and value being objects:

```powershell
@{
  [PSCustomObject] @{
    Id = 1
  } = [PSCustomObject] @{
    Id = 2
  }
}
```

## Marking object references

By default, `Trace-Value` detects shared and circular references and annotates them in output.
This helps avoid infinite traversal and makes object graphs easier to understand.

```powershell
$child = [pscustomobject]@{ Id = 1 }
$obj = [pscustomobject]@{
    Left  = $child
    Right = $child
}

Trace-Value $obj
Trace-Value $obj -DisableReferenceCheck
```

Without `-DisableReferenceCheck` it marks object referece `&1` and replaces subsequent encounters by `[Ref *1]`:

```powershell
[PSCustomObject] @{
  Left  = &1 [PSCustomObject] @{
    Id = 1
  }
  Right = [Ref *1]
}
```

while with `-DisableReferenceCheck` it serializes the same object multiple times in-place:

```powershell
[PSCustomObject] @{
  Left  = [PSCustomObject] @{
    Id = 1
  }
  Right = [PSCustomObject] @{
    Id = 1
  }
}
```

> With object reference markings, the output content will not be invalid PowerShell expression.

## Custom value formattings

Use `New-FormattingSession` to register type-specific formatting rules.
After testing custom rules, call `Exit-FormattingSession` to restore defaults.

```powershell
$session = New-FormattingSession
$session.RegisterFormatter([datetime], @{
    NoTypeName = $true
    Quoted     = $true
    Format     = { $_.ToString("yyyy-MM-dd") }
})

Format-Value (Get-Date)
Exit-FormattingSession
```

## Filtering values

Use `-Filter` to transform or redact values during formatting.
This is useful for masking secrets or simplifying complex objects.

```powershell
$redact = {
    if ($_.Key -match 'password|token') { '***' }
}

Trace-Value @{ user = 'alice'; password = 'p@ss' } -Filter $redact
```


## Commands

### `Exit-FormattingSession`

```powershell
Exit-FormattingSession
```

Closes the current formatting session and restores default formatting rules.

```powershell
$session = New-FormattingSession
$session.RegisterFormatter([datetime], @{ Format = { $_.ToString("yyyy-MM-dd") } })

Format-Value (Get-Date)  # Uses custom format

Exit-FormattingSession

Format-Value (Get-Date)  # Back to default format
```


### `Format-NonPrintableCharacter`

```powershell
Format-NonPrintableCharacter
    [[-Value] <string>]
    [[-BaseColor] <string>]
```

Pretty prints any non-printable character e.g. `\0` by encoding them as escaped sequence with VT colorings.

```powershell
Format-NonPrintableCharacter ([char]27)
# "`e[1;36m<x1B>`e[22m`e[39m"
```

#### Parameters

`-Value`

Value to encode.

`-BaseColor`

VT formatting sequence appended, default is `\e[39m`.


### `Format-Value`

```powershell
Format-Value
    [[-Value] <Object>]
    [-Colored]
    [-MaxDepth <int>]
    [-Filter <scriptblock[]>]
    [<CommonParameters>]
```

Formats value.

```powershell
# Format primitive values
Format-Value 42
Format-Value "hello"

# Format complex objects
Format-Value @{ Name = "Alice"; Age = 30 }
Format-Value @(1, 2, 3, @{ Id = 1 })

# With color output
Format-Value $data -Colored

# Limit depth
Format-Value $deepObject -MaxDepth 2

# Filter sensitive values
$filter = { if ($_.Key -eq 'Password') { '***' } }
Format-Value @{ User = 'admin'; Password = 'secret' } -Filter $filter
```

#### Parameters

`-Value` *ValueFromPipeline*

Value to format.

`-Colored`

Enables color.

`-MaxDepth`

Maximum depth on object traversal. Default is 5.

`-Filter`

A list of script blocks that transforms an unformattable object to a human-readable value, or to redact sensitive values.


### `New-FormattingSession`

```powershell
New-FormattingSession
```

It returns a formatting session object for registering custom formatters.

```powershell
$settings = New-FormattingSession

$Formatter = @{
    NoTypeName = $true
    Quoted     = $true
    Format     = { "{0:N}" -f $_ }
}
$settings.RegisterFormatter([MyType], $Formatter, $ApplyToInheritedClass)
```


### `Test-ObjectKind`

```powershell
Test-ObjectKind
    [[-Value] <Object>]
```

Returns one of the following value: `Primitive`, `Object`, `Collection`, `Dictionary`, `OrderedDictionary`.

> `Trace-Value` and `Format-Value` depends on the value to determine output format of the value.

```powershell
Test-ObjectKind 42                    # Primitive
Test-ObjectKind "string"              # Primitive
Test-ObjectKind @{ A = 1 }            # Dictionary
Test-ObjectKind [ordered]@{ A = 1 }   # OrderedDictionary
Test-ObjectKind @(1, 2, 3)            # Collection
Test-ObjectKind ([pscustomobject]@{ Id = 1 })  # Object
```

#### Remarks

`Primitive`
- A primitive type (`Type.IsPrimitive` is `true`)
- System.Void
- System.Type
- System.String

`Dictionary`
- System.Collections.IDictionary
- System.Collections.Specialized.StringDictionary
- System.Collections.Specialized.NameObjectCollectionBase
- System.Collections.Generic.IDictionary<TKey, TValue>
- System.Collections.Generic.IReadOnlyDictionary<TKey, TValue>

`OrderedDictionary`
- System.Collections.Specialized.IOrderedDictionary
- System.Collections.Generic.OrderedDictionary<TKey, TValue>

`Collection`
- System.Collections.IEnumerable
- System.Collections.Generic.IEnumerable&lt;T>

`Object`
- Any other type that is not the above


### `Trace-Value`

```powershell
Trace-Value
    [[-InputValue] <Object>]
    [-NoColor]
    [-DisableReferenceCheck]
    [-Stream]
    [-MaxDepth <int>]
    [-Filter <scriptblock[]>]
    [<CommonParameters>]
```

Pretty prints value on screen or output stream.

```powershell
# Print to console with color
@{ Name = "Alice"; Age = 30 } | Trace-Value

# Print multiple values
1, "hello", @{ A = 1 } | Trace-Value

# Without color
Trace-Value $data -NoColor

# Disable reference checking for circular references
Trace-Value $circularObj -DisableReferenceCheck

# Stream output line by line
Trace-Value $largeObject -Stream

# Limit traversal depth
Trace-Value $deepObject -MaxDepth 3

# Filter sensitive values
$redact = { if ($_.Key -match 'password') { '***' } }
Trace-Value @{ user = 'admin'; password = 'p@ss' } -Filter $redact
```

#### Parameters

`-InputValue` *ValueFromPipeline*

Value to format.

`-NoColor`

Disables color.

`-DisableReferenceCheck`

Disables marking visited object as references.

`-Stream`

Whether to stream formatted line by line when traversing nested objects.
Setting this flag will also set `DisableReferenceCheck`.

`-MaxDepth`

Maximum depth on object traversal. Default is 5.

`-Filter`

A list of script blocks that transforms an unformattable object to a human-readable value, or to redact sensitive values.


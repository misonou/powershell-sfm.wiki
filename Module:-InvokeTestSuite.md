A lightweight testing framework for PowerShell scripts.

## Executing test suite

Run test files with `Invoke-TestSuite`.
You can filter test files, test names, and choose whether to update snapshots.

```powershell
Invoke-TestSuite
Invoke-TestSuite -File "*.tests.ps1" -Pattern "Transcript*"
Invoke-TestSuite -UpdateSnapshot
```

## Test cases

Define test groups with `Describe` and individual tests with `It`.
Use `BeforeAll`, `BeforeEach`, `AfterEach`, and `AfterAll` for setup/teardown hooks.

```powershell
Describe "Math" {
	BeforeEach { $script:value = 2 }

	It "adds values" {
		($value + 3) | Should -Be 5
	}
}
```

## Assertions

Use `Should` for value assertions and shape/pattern checks.
Use `Assert-Error` and `Assert-Transcript` for error and transcript-oriented verification.

```powershell
42 | Should -Be 42
"hello" | Should -Match "^he"

Assert-Error { throw "boom" }
Assert-Transcript { Write-Transcript "hello" }
```


## Mock functions

Create and control mock behavior with `New-MockFunction` and `Mock`.
Inspect and manage invocation history with `Get-MockInvocation`, `Clear-Mock`, and `Reset-Mock`.

```powershell
$fn = New-MockFunction { "real" }
$fn | Mock -ReturnValue "fake"

& $fn | Should -Be "fake"
$fn | Get-MockInvocation | Should -HaveCount 1
```


## Test globals

### `$Expect`

Factory for assymetric assertions.

```powershell
$data | Should -Equal @{ a = $Expect.ObjectContaining($props) }
$data | Should -Equal @{ a = $Expect.SameObject($other) }
```

### `$TestContext`

Exposes information on current test.

```powershell
@{
    Module            = [Module]
    CurrentTest       = "Test name"
    ProcessName       = "pwsh"
}
```

### `$TestContext.CompareValue`

Calls the internal deep comparison function.

```powershell
$TestContext.CompareValue($actual, $expected)
```

### `$TestContext.GetMockObject`

Gets the internal mock state object.

```powershell
$TestContext.GetMockObject($mock)
$TestContext.GetMockObject("MyMockFunction")
```

### `$TestContext.RegisterFormatter`

Registers custom formatters.

```powershell
$Formatter = @{
    NoTypeName = $true
    Quoted     = $true
    Format     = { "{0:N}" -f $_ }
}
$TestContext.RegisterFormatter([MyType], $Formatter, $ApplyToInheritedClass)
```


## Commands

### `AfterAll`

```powershell
AfterAll
	[-ScriptBlock] <scriptblock>
    [<CommonParameters>]
```

Registers a hook that runs once after all tests in the current `Describe` scope are completed.

```powershell
Describe "Database" {
	BeforeAll { $conn = Open-Connection }
	AfterAll { $conn.Close() }

	It "queries data" { }
	It "writes data" { }
}
```

#### Parameters

`-ScriptBlock`

Hook script block executed once after all tests in the current `Describe` scope.


### `AfterEach`

```powershell
AfterEach
	[-ScriptBlock] <scriptblock>
    [<CommonParameters>]
```

Registers a hook that runs after each `It` test case in the current `Describe` scope.

```powershell
Describe "File operations" {
	AfterEach { Remove-Item "temp.txt" -ErrorAction Ignore }

	It "creates file" { New-Item "temp.txt" }
	It "writes file" { Set-Content "temp.txt" "data" }
}
```

#### Parameters

`-ScriptBlock`

Hook script block executed after each `It` test in the current `Describe` scope.


### `Assert-Error`

```powershell
Assert-Error
	[-Filter] <Object>
	[-ScriptBlock] <scriptblock>
	[-Count <int>]
	[-PassThru]
    [<CommonParameters>]

Assert-Error
	[-ScriptBlock] <scriptblock>
	[-Count <int>]
	[-PassThru]
    [<CommonParameters>]
```

Runs the script block and asserts that matching errors were produced.

```powershell
# Assert any error occurred
Assert-Error { throw "boom" }

# Assert specific error message pattern
Assert-Error "not found" { Get-Item "missing.txt" }

# Assert exact error count
Assert-Error -Count 2 {
	throw "error 1"
	throw "error 2"
}

# Filter with script block
Assert-Error { $_.Exception -is [IO.FileNotFoundException] } {
	Get-Item "missing.txt"
}
```

#### Parameters

`-ScriptBlock`

Hook script block executed once before tests in the current `Describe` scope.

`-Filter`

Can be a script block predicate. If a non-scriptblock value is provided, it is treated as a message/error-id pattern.

`-ScriptBlock`

Script block to execute and inspect for matching errors.

`-Count`

Enforces exact count of matched errors.

`-PassThru`

Outputs matched `ErrorRecord` objects.


### `Assert-Transcript`

```powershell
Assert-Transcript
	[-ScriptBlock] <scriptblock>
	[[-Replace] <scriptblock>]
	[<CommonParameters>]
```

Captures transcript output from the script block and compares it with snapshot using `Should -MatchSnapshot`.

```powershell
Assert-Transcript {
	Write-Transcript "Processing items"
	Write-Transcript "Complete"
}

# Normalize timestamps before comparison
Assert-Transcript -Replace { $_ -replace '\d{4}-\d{2}-\d{2}', 'YYYY-MM-DD' } {
	Write-Transcript "Log at $(Get-Date)"
}
```

#### Parameters

`-ScriptBlock`

Script block that produces transcript output for snapshot assertion.

`-Replace`

Lets you normalize volatile text (timestamps, IDs, paths) before snapshot matching.


### `BeforeAll`

```powershell
BeforeAll
	[-ScriptBlock] <scriptblock>
	[<CommonParameters>]
```

Registers a hook that runs once before tests in the current `Describe` scope start.

```powershell
Describe "API Tests" {
	BeforeAll {
		$script:apiClient = Initialize-ApiClient
		$script:testData = Import-Csv "test-data.csv"
	}

	It "fetches users" { }
	It "creates user" { }
}
```

#### Parameters

`-Mock`

Mock object, script block, or function name whose invocation history will be cleared.


### `BeforeEach`

```powershell
BeforeEach
	[-ScriptBlock] <scriptblock>
	[<CommonParameters>]
```

Registers a hook that runs before each `It` test case in the current `Describe` scope.

```powershell
Describe "Calculator" {
	BeforeEach { $script:calc = [Calculator]::new() }

	It "adds numbers" { $calc.Add(2, 3) | Should -Be 5 }
	It "subtracts numbers" { $calc.Subtract(5, 2) | Should -Be 3 }
}
```

#### Parameters

`-Name`

Optional function name for the mock. If omitted, a generated name is used.

`-ScriptBlock`

Base implementation used to build the mock function.


### `Clear-Mock`

```powershell
Clear-Mock
	[-Mock] <Object>
	[<CommonParameters>]
```

Clears invocation history of the mock while keeping current implementations.

```powershell
$fn = New-MockFunction { "result" }
& $fn
& $fn

$fn | Get-MockInvocation | Should -HaveCount 2

$fn | Clear-Mock
$fn | Get-MockInvocation | Should -HaveCount 0
```

#### Parameters

`-Mock` *ValueFromPipeline*

Mock object, script block, or function name to reset.


### `Describe`

```powershell
Describe
	[-Name] <string>
	[-ScriptBlock] <scriptblock>
	[-Skip]
	[<CommonParameters>]
```

Defines a test scope and collects nested `It` declarations and hooks.

Nested `Describe` names are concatenated with parent scope names.

```powershell
Describe "User Module" {
	Describe "Get-User" {
		It "returns user by id" { }
		It "handles missing user" { }
	}

	Describe "New-User" -Skip {
		It "creates user" { }
	}
}
```

#### Parameters

`-Name`

Display name of the test scope.

`-ScriptBlock`

Body that declares nested `Describe`, `It`, and hook calls.

`-Skip`

Skips this scope and all nested tests.


### `Format-Diff`

```powershell
Format-Diff
	[[-ActualValue] <Object>]
	[[-ExpectedValue] <Object>]
```

Returns a line-by-line colored diff string used by snapshot and assertion failures.


### `Get-MockInvocation`

```powershell
Get-MockInvocation
	[-Mock] <Object>
	[[-BlockKind] <TokenKind>]
	[<CommonParameters>]
```

Returns recorded mock invocation records.

```powershell
$fn = New-MockFunction { param($x) $x * 2 }
& $fn 5
& $fn 10

$fn | Get-MockInvocation
# Returns array of invocation records

$fn | Get-MockInvocation -BlockKind Process
# Filters to Process block invocations only
```

#### Parameters

`-Mock` *ValueFromPipeline*

Mock object, script block, or function name to read invocations from.

`-BlockKind`

Filters by `Begin`, `Process`, or `End`.


### `Invoke-TestSuite`

```powershell
Invoke-TestSuite
	[[-File] <Object>]
	[[-Pattern] <string>]
	[[-WorkspaceDirectory] <string>]
	[-UpdateSnapshot]
	[-DisableHostOutput]
	[-Exit]
	[<CommonParameters>]
```

Discovers test files and executes them as a suite.

```powershell
# Run all tests
Invoke-TestSuite

# Run specific test files
Invoke-TestSuite -File "*User*.tests.ps1"

# Filter by test name pattern
Invoke-TestSuite -Pattern "should handle errors"

# Update snapshots
Invoke-TestSuite -UpdateSnapshot

# Exit with error code on failure (CI mode)
Invoke-TestSuite -Exit
```

#### Parameters

`-File`

Controls filename filter (default: `*.tests.ps1`).

`-Pattern`

Filters test names.

`-WorkspaceDirectory`

Root folder used to discover matching test files recursively.

`-UpdateSnapshot`

Writes snapshot updates.

`-DisableHostOutput`

Suppresses direct host output while tests are running.

`-Exit`

Exits process with non-zero code when failed tests exist.


### `It`

```powershell
It
	[-Name] <string>
	[-ScriptBlock] <scriptblock>
	[-Skip]
	[<CommonParameters>]
```

Declares a test case under the current `Describe` scope.

Must be inside `Describe` and cannot be nested inside another `It`.

```powershell
Describe "String operations" {
	It "converts to uppercase" {
		"hello".ToUpper() | Should -Be "HELLO"
	}

	It "splits on delimiter" {
		"a,b,c".Split(',') | Should -HaveCount 3
	}

	It "handles unicode" -Skip {
		# Test skipped
	}
}
```

#### Parameters

`-Name`

Test case name appended to current `Describe` scope name.

`-ScriptBlock`

Test case body.

`-Skip`

Marks the case as skipped.


### `Mock`

```powershell
Mock
	[-Mock] <Object>
	[-Implementation] <scriptblock>
	[-Once]
	[<CommonParameters>]

Mock
	[-Mock] <Object>
	[-ReturnValue] <Object>
	[-Once]
	[<CommonParameters>]
```

Adds a mock implementation to a mock function.

New implementation is inserted with high precedence.

```powershell
$fn = New-MockFunction { param($x) $x * 2 }

# Mock with return value
$fn | Mock -ReturnValue 42
& $fn 5 | Should -Be 42

# Mock with implementation
$fn | Mock -Implementation { param($x) $x * 10 }
& $fn 5 | Should -Be 50

# One-time mock
$fn | Mock -ReturnValue 99 -Once
& $fn | Should -Be 99
& $fn 5 | Should -Be 50  # Falls back to previous mock
```

#### Parameters

`-Mock` *ValueFromPipeline*

Target mock function/object to update.

`-Implementation`

Script block used as replacement implementation.

`-ReturnValue`

Convenience value returned by an auto-generated implementation script block.

`-Once`

Removes the implementation after one use.


### `New-MockFunction`

```powershell
New-MockFunction
	[-Name] <string>
	[[-ScriptBlock] <scriptblock>]
	[<CommonParameters>]

New-MockFunction
	[[-ScriptBlock] <scriptblock>]
	[<CommonParameters>]
```

Creates a mockable function wrapper and attaches mock metadata.

- Named form creates a function in script scope.
- Unnamed form returns an invokable script block mock.

```powershell
# Named mock function
New-MockFunction -Name Get-Data { "real data" }
Get-Data | Should -Be "real data"
Get-Data | Mock -ReturnValue "fake data"
Get-Data | Should -Be "fake data"

# Unnamed mock (script block)
$fn = New-MockFunction { param($x) $x + 1 }
& $fn 5 | Should -Be 6
$fn | Mock -ReturnValue 100
& $fn 5 | Should -Be 100
```

#### Parameters

`-Name`

Optional function name for the mock. If omitted, a generated name is used.

`-ScriptBlock`

Base implementation used to build the mock function.


### `Register-AsymmetricComparer`

```powershell
Register-AsymmetricComparer
	[-Name] <string>
	[-Predicate] <scriptblock>
	[<CommonParameters>]
```

Registers a custom asymmetric comparer factory on `$Expect`.

The comparer is later used by `Should -MatchObject` or `Should -Eq` style deep comparisons by evaluating your predicate.

```powershell
# Register a matcher: $Expect.StartsWith("prod-")
Register-AsymmetricComparer StartsWith {
	param($actual, $prefix)
	$actual -is [string] -and $actual.StartsWith($prefix)
}

@{ Name = "prod-api" } |
	Should -MatchObject @{ Name = $Expect.StartsWith("prod-") }
```

#### Parameters

`-Name`

Method name added to `$Expect` (for example, `Any` enables `$Expect.Any(...)`).

`-Predicate`

Script block that performs the comparison. First argument is the actual value, followed by the arguments passed to the generated `$Expect.<Name>(...)` call.


### `Reset-Mock`

```powershell
Reset-Mock
	[-Mock] <Object>
	[<CommonParameters>]
```

Resets a mock to its initial state by clearing all invocations and keeping only the base implementation.

```powershell
$fn = New-MockFunction { "original" }
$fn | Mock -ReturnValue "mocked"

& $fn | Should -Be "mocked"
$fn | Get-MockInvocation | Should -HaveCount 1

$fn | Reset-Mock

& $fn | Should -Be "original"  # Back to base implementation
$fn | Get-MockInvocation | Should -HaveCount 1  # Invocation count reset
```

#### Parameters

`-Mock` *ValueFromPipeline*

Mock object, script block, or function name to reset.


### `Should`

```powershell
Should
	[[-ActualValue] <Object>]
	[-Not]
	[-Assert <int>]
	[-Be <Object>]
	[-BeNull]
	[-BeTruthy]
	[-BeFalsy]
	[-Eq <Object>]
	[-Le <Object>]
	[-Lt <Object>]
	[-Ge <Object>]
	[-Gt <Object>]
	[-In <Object>]
	[-Like <string>]
	[-Match <string>]
	[-Contain <Object>]
	[-ContainEqual <Object>]
	[-BeInstanceOf <type>]
	[-HaveCount <int>]
	[-HaveBeenCalled]
	[-HaveBeenCalledTimes <int>]
	[-Throw]
	[-MatchObject <Object>]
	[-MatchSnapshot]
	[-MatchInlineSnapshot <string>]
	[[-Comparer] <scriptblock>]
	[<CommonParameters>]
```

Core assertion command.

Supports identity, value, collection, pattern, exception, mock-invocation, object-shape, and snapshot assertions.

#### Parameters

> For each operator, see details in individual sections.

`-ActualValue` *ValueFromPipeline*

Actual value from pipeline or argument to assert against.

`-Not`

Negates the assertion.

`-Comparer`

Overrides default comparer for `Eq`, `MatchSnapshot` and `MatchInlineSnapshot`.

### `Should -Assert`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-Assert <int>]
    [<CommonParameters>]
```

Asserts expected assertion count in the current test.

```powershell
It "makes exactly 3 assertions" {
	1 | Should -Be 1
	2 | Should -Be 2
	3 | Should -Be 3
	Should -Assert 3
}
```

### `Should -Be`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-Be <Object>]
    [<CommonParameters>]
```

Asserts identity/equality using reference-aware comparison.

```powershell
42 | Should -Be 42
"hello" | Should -Be "hello"

$obj = [pscustomobject]@{ Id = 1 }
$obj | Should -Be $obj  # Same reference

$other = [pscustomobject]@{ Id = 1 }
$obj | Should -Not -Be $other  # Different references
```

### `Should -BeNull`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-BeNull]
    [<CommonParameters>]
```

Asserts the actual value is `$null`.

```powershell
$null | Should -BeNull
$notDefined | Should -BeNull

$value = Get-Item "missing.txt" -ErrorAction Ignore
$value | Should -BeNull

0 | Should -Not -BeNull
"" | Should -Not -BeNull
```

### `Should -BeTruthy`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-BeTruthy]
    [<CommonParameters>]
```

Asserts PowerShell truthy evaluation.

```powershell
$true | Should -BeTruthy
1 | Should -BeTruthy
"hello" | Should -BeTruthy
@(1,2,3) | Should -BeTruthy

$false | Should -Not -BeTruthy
$null | Should -Not -BeTruthy
```

### `Should -BeFalsy`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-BeFalsy]
    [<CommonParameters>]
```

Asserts PowerShell falsy evaluation.

```powershell
$false | Should -BeFalsy
$null | Should -BeFalsy
0 | Should -BeFalsy
"" | Should -BeFalsy

$true | Should -Not -BeFalsy
1 | Should -Not -BeFalsy
```

### `Should -Eq`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-Eq <Object>]
    [-Comparer <scriptblock>]
    [<CommonParameters>]
```

Asserts deep equality using comparer.

```powershell
@{ Name = "Alice" } | Should -Eq @{ Name = "Alice" }
@(1,2,3) | Should -Eq @(1,2,3)

# Custom comparer
$comparer = { param($a, $b) $a.Id -eq $b.Id }
$obj1 = [pscustomobject]@{ Id = 1; Name = "A" }
$obj2 = [pscustomobject]@{ Id = 1; Name = "B" }
$obj1 | Should -Eq $obj2 -Comparer $comparer
```

### `Should -Le`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-Le <Object>]
    [<CommonParameters>]
```

Asserts each value is less than or equal to expected value.

```powershell
5 | Should -Le 10
5 | Should -Le 5
1,2,3 | Should -Le 3

"a" | Should -Le "b"
(Get-Date "2024-01-01") | Should -Le (Get-Date)
```

### `Should -Lt`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-Lt <Object>]
    [<CommonParameters>]
```

Asserts each value is less than expected value.

```powershell
5 | Should -Lt 10
1,2,3 | Should -Lt 4

"a" | Should -Lt "z"
(Get-Date "2020-01-01") | Should -Lt (Get-Date)
```

### `Should -Ge`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-Ge <Object>]
    [<CommonParameters>]
```

Asserts each value is greater than or equal to expected value.

```powershell
10 | Should -Ge 5
10 | Should -Ge 10
5,6,7 | Should -Ge 5

"z" | Should -Ge "a"
(Get-Date) | Should -Ge (Get-Date "2020-01-01")
```

### `Should -Gt`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-Gt <Object>]
    [<CommonParameters>]
```

Asserts each value is greater than expected value.

```powershell
10 | Should -Gt 5
5,6,7 | Should -Gt 4

"z" | Should -Gt "a"
(Get-Date) | Should -Gt (Get-Date "2020-01-01")
```

### `Should -In`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-In <Object>]
    [<CommonParameters>]
```

Asserts each value exists in expected collection.

```powershell
2 | Should -In @(1,2,3)
"apple" | Should -In @("apple", "banana", "cherry")

1,2 | Should -In @(1,2,3,4,5)

"x" | Should -Not -In @("a", "b", "c")
```

### `Should -Like`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-Like <string>]
    [<CommonParameters>]
```

Asserts wildcard pattern match.

```powershell
"hello world" | Should -Like "*world"
"test.txt" | Should -Like "*.txt"
"Error: Not found" | Should -Like "Error:*"

"hello" | Should -Not -Like "*world*"
```

### `Should -Match`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-Match <string>]
    [<CommonParameters>]
```

Asserts regex match.

```powershell
"hello123" | Should -Match "\d+"
"user@example.com" | Should -Match "^[\w.]+@[\w.]+$"
"Error 404" | Should -Match "Error \d+"

"hello" | Should -Not -Match "\d"
```

### `Should -Contain`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-Contain <Object>]
    [<CommonParameters>]
```

Asserts collection containment using `-contains`.

```powershell
@(1,2,3) | Should -Contain 2
@("a","b","c") | Should -Contain "b"

$obj = [pscustomobject]@{ Id = 1 }
@($obj) | Should -Contain $obj  # Same reference

@(1,2,3) | Should -Not -Contain 5
```

### `Should -ContainEqual`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-ContainEqual <Object>]
    [<CommonParameters>]
```

Asserts collection contains an element equal by deep comparer.

```powershell
@(
	@{ Id = 1; Name = "Alice" },
	@{ Id = 2; Name = "Bob" }
) | Should -ContainEqual @{ Id = 2; Name = "Bob" }

@(
	[pscustomobject]@{ X = 1 },
	[pscustomobject]@{ X = 2 }
) | Should -ContainEqual ([pscustomobject]@{ X = 1 })
```

### `Should -BeInstanceOf`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-BeInstanceOf <type>]
    [<CommonParameters>]
```

Asserts value is of the specified type.

```powershell
"hello" | Should -BeInstanceOf [string]
42 | Should -BeInstanceOf [int]
@(1,2,3) | Should -BeInstanceOf [array]
(Get-Date) | Should -BeInstanceOf [datetime]

$obj = [pscustomobject]@{ Id = 1 }
$obj | Should -BeInstanceOf [pscustomobject]
```

### `Should -HaveCount`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-HaveCount <int>]
    [<CommonParameters>]
```

Asserts number of piped values.

```powershell
1,2,3 | Should -HaveCount 3
@() | Should -HaveCount 0
"single" | Should -HaveCount 1

Get-ChildItem *.txt | Should -HaveCount 5
```

### `Should -HaveBeenCalled`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-HaveBeenCalled]
    [<CommonParameters>]
```

Asserts mock has at least one `Process` invocation.

```powershell
$fn = New-MockFunction { "result" }

& $fn
$fn | Should -HaveBeenCalled

$fn2 = New-MockFunction { "unused" }
$fn2 | Should -Not -HaveBeenCalled
```

### `Should -HaveBeenCalledTimes`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-HaveBeenCalledTimes <int>]
    [<CommonParameters>]
```

Asserts exact `Process` invocation count for mock.

```powershell
$fn = New-MockFunction { "result" }

& $fn
& $fn
& $fn

$fn | Should -HaveBeenCalledTimes 3
```

### `Should -Throw`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-Throw]
    [<CommonParameters>]
```

Asserts script block throws an exception.

```powershell
{ throw "error" } | Should -Throw
{ Get-Item "missing.txt" } | Should -Throw
{ 1 / 0 } | Should -Throw

{ 1 + 1 } | Should -Not -Throw
```

### `Should -MatchObject`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-MatchObject <Object>]
    [<CommonParameters>]
```

Asserts asymmetric deep match against expected object.

```powershell
# Partial object matching
@{ Name = "Alice"; Age = 30; City = "NYC" } |
	Should -MatchObject @{ Name = "Alice"; Age = 30 }

# With $Expect matchers
@{ Id = 1; Data = "test" } |
	Should -MatchObject @{ Id = $Expect.Any([int]) }

# Nested matching
@{ User = @{ Name = "Bob" }; Count = 5 } |
	Should -MatchObject @{ User = @{ Name = "Bob" } }
```

### `Should -MatchSnapshot`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-MatchSnapshot]
    [-Comparer <scriptblock>]
    [<CommonParameters>]
```

Asserts value matches stored snapshot for current test.

```powershell
# First run creates snapshot
@{ Name = "Alice"; Age = 30 } | Should -MatchSnapshot

# Subsequent runs compare against stored snapshot
Get-UserData | Should -MatchSnapshot

# Update with Invoke-TestSuite -UpdateSnapshot
```

### `Should -MatchInlineSnapshot`

```powershell
Should
    [-ActualValue <Object>]
    [-Not]
    [-MatchInlineSnapshot <string>]
    [-Comparer <scriptblock>]
    [<CommonParameters>]
```

Asserts value matches provided inline snapshot string.

```powershell
@{ Name = "Alice" } | Should -MatchInlineSnapshot '@{
  Name = ''Alice''
}'

# Framework auto-updates inline snapshots with -UpdateSnapshot
$data | Should -MatchInlineSnapshot ''
# After update: Should -MatchInlineSnapshot '@{ Value = 42 }'
```

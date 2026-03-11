## Getting started

Use `Initialize-Transcript` to set log output location, formatting transforms, and default runtime behavior.
This is typically called once at script entry.

```powershell
$options = @{
	LogDirectory = "./logs"
	LogFileName  = "{0:yyyyMMdd-HHmmss}.log"
	EnableColor  = $true
}
Initialize-Transcript @options

Write-Transcript "Message"
```

## Operation scope

Use `Enter-Operation` and `Exit-Operation` to group work into a named unit and emit consistent start/end logs.
For most cases, `Invoke-Operation` is the simpler wrapper.

```powershell
$scope = Enter-Operation -Name "BuildAssets" -Message "minifying" -ElapsedTime
try {
	# your work here
}
catch {
	Exit-Operation -Scope $scope -ErrorRecord $_
	throw
}
Exit-Operation -Scope $scope
```

```powershell
Invoke-Operation "BuildAssets" {
	Write-Transcript "Running build..."
} -ElapsedTime
```

## Error handling

Use `Trace-Error` to register and deduplicate errors inside operation flow, and `Format-Error` to render readable details.

```powershell
try {
	throw "boom"
}
catch {
	Trace-Error $_
}
```

## Printing progress

Use `Update-OperationProgress` for in-place progress lines in interactive consoles.
Use `Clear-OperationProgress` when done.

```powershell
1..3 | ForEach-Object {
	Update-OperationProgress "Step $_ / 3"
	Start-Sleep -Milliseconds 200
}
Clear-OperationProgress
```

## Remote scripting

Use `Register-RemoteImport` and `Invoke-RemoteOperation` to run script blocks remotely while preserving transcript behavior.
The module can include dependent functions/modules/assemblies automatically for the remote side.

```powershell
Invoke-RemoteOperation -ComputerName server01 -ScriptBlock {
	Write-Transcript "Hello from $env:COMPUTERNAME"
}
```


## Commands

### `Clear-OperationProgress`

```powershell
Clear-OperationProgress
```

Clears interactive progress lines drawn by `Update-OperationProgress` and restores console area.

```powershell
1..10 | ForEach-Object {
	Update-OperationProgress "Processing item $_ of 10"
	Start-Sleep -Milliseconds 100
}
Clear-OperationProgress
Write-Host "Processing complete"
```


### `Enter-Operation`

```powershell
Enter-Operation
	[[-Name] <string>]
	[[-Message] <string>]
	[-ElapsedTime]
	[<CommonParameters>]
```

Begins an operation scope, writes an operation header, and returns a scope object for `Exit-Operation`.

```powershell
# Basic operation scope
$scope = Enter-Operation -Name "Deploy"
try {
	# deployment work
	Exit-Operation -Scope $scope
}
catch {
	Exit-Operation -Scope $scope -ErrorRecord $_
	throw
}

# With message and elapsed time
$scope = Enter-Operation -Name "Build" -Message "compiling sources" -ElapsedTime
# ... work ...
Exit-Operation -Scope $scope
```

#### Parameters

`-Name`

Operation name written to transcript. Defaults to caller command name.

`-Message`

Optional message shown next to operation name.

`-ElapsedTime`

Enables duration text in completion/failure message.


### `Exit-Operation`

```powershell
Exit-Operation
	[-Scope] <Object>
	[[-ErrorRecord] <ErrorRecord>]
	[-PassThru]
	[<CommonParameters>]
```

Closes an operation scope created by `Enter-Operation` and writes completion or failure transcript summary.

```powershell
# Normal completion
$scope = Enter-Operation -Name "Task"
# ... work ...
Exit-Operation -Scope $scope

# With error
$scope = Enter-Operation -Name "Task"
try {
	throw "Failed"
}
catch {
	Exit-Operation -Scope $scope -ErrorRecord $_
}

# Return scope object
$result = Exit-Operation -Scope $scope -PassThru
```

#### Parameters

`-Scope`

Scope object returned by `Enter-Operation` or `Invoke-Operation`.

`-ErrorRecord`

Error record to associate with the scope before exiting.

`-PassThru`

When set, returns the closed scope object.


### `Format-Error`

```powershell
Format-Error
	[[-InputObject] <Object>]
	[[-SkipFrame] <int>]
	[[-SkipLastFrame] <int>]
	[[-AppendStackTrace] <string>]
	[[-SourceMapping] <hashtable>]
	[-TraceOnly]
	[-Stream]
```

Formats exception/error records into readable multiline diagnostics. Includes normalized position/stack details.

```powershell
# Format an error record
try {
	throw "Something went wrong"
}
catch {
	Format-Error $_
}

# Skip stack frames
Format-Error $error[0] -SkipFrame 1

# Trace only (no message)
Format-Error $error[0] -TraceOnly

# Return as array of lines
$lines = Format-Error $error[0] -Stream
```

#### Parameters

`-InputObject`

Error record or exception to format.

`-SkipFrame`

Number of leading script stack frames to omit.

`-SkipLastFrame`

Number of trailing script stack frames to omit.

`-AppendStackTrace`

Additional stack trace text appended after detected traces.

`-SourceMapping`

Mapping table used to translate generated script locations back to original sources.

`-TraceOnly`

Outputs only trace details without top-level message.

`-Stream`

Returns lines as an array instead of a single joined string.


### `Get-TranscriptConfiguration`

```powershell
Get-TranscriptConfiguration
```

Returns active transcript settings (host/file transforms, log path, default remoting parameters, and color state).

```powershell
# Get current configuration
$config = Get-TranscriptConfiguration

# Access properties
$config.LogDirectory
$config.LogFileName
$config.EnableColor
$config.TransformHostOutput
```


### `Initialize-Transcript`

```powershell
Initialize-Transcript
	[[-LogDirectory] <string>]
	[[-LogFileName] <string>]
	[[-TransformHostOutput] <scriptblock>]
	[[-TransformFileOutput] <scriptblock>]
	[[-EnableColor] <switch>]
```

Initializes transcript session state.

```powershell
# Basic initialization
Initialize-Transcript -LogDirectory "./logs" -LogFileName "{0:yyyyMMdd}.log"

# With color enabled
Initialize-Transcript -LogDirectory "./logs" -EnableColor

# With custom transforms
$transformHost = { $_ -replace '\d{4}-\d{2}-\d{2}', 'DATE' }
$transformFile = { $_ }
Initialize-Transcript -LogDirectory "./logs" `
	-TransformHostOutput $transformHost `
	-TransformFileOutput $transformFile
```

#### Parameters

`-LogDirectory`

Directory where log file will be created.

`-LogFileName`

Log file name template. Supports date formatting placeholders.

`-TransformHostOutput`

Filter script block applied to host output lines.

`-TransformFileOutput`

Filter script block applied to file output lines.

`-EnableColor`

Enables VT color output for console transcript.


### `Invoke-ForEach`

```powershell
Invoke-ForEach
	[[-InputObject] <Object>]
	[-Message] <Object>
	[-ScriptBlock] <scriptblock>
	[[-Name] <string>]
	[<CommonParameters>]

Invoke-ForEach
	[[-InputObject] <Object>]
	[-ScriptBlock] <scriptblock>
	[[-Name] <string>]
	[<CommonParameters>]
```

Pipeline helper that executes a script block per input item, with optional per-item operation logging.

```powershell
# Simple iteration
1..5 | Invoke-ForEach { param($x) $x * 2 }

# With operation logging per item
$files | Invoke-ForEach -Message { "Processing $_" } -ScriptBlock {
	param($file)
	Write-Transcript "Processing $file"
	# ... work ...
}

# With custom operation name
$items | Invoke-ForEach -Message { "Item: $_" } -Name "ProcessItem" -ScriptBlock {
	param($item)
	# ... work ...
}
```

#### Parameters

`-InputObject` *ValueFromPipeline*

Value from pipeline passed to the action script block.

`-Message`

When supplied, each item is wrapped in `Enter-Operation`/`Exit-Operation`.

`-ScriptBlock`

Action invoked for each input item.

`-Name`

Operation name used when `-Message` is enabled.


### `Invoke-Operation`

```powershell
Invoke-Operation
	[-Name] <string>
	[-ScriptBlock] <scriptblock>
	[-ElapsedTime]
	[-Skip]
	[-AsCustomObject]
	[<CommonParameters>]

Invoke-Operation
	[-ScriptBlock] <scriptblock>
	[-Skip]
	[-AsCustomObject]
	[<CommonParameters>]
```

Executes script block under transcript-aware operation scope.

```powershell
# Simple operation
Invoke-Operation { Write-Transcript "Hello" }

# Named operation
Invoke-Operation "BuildAssets" {
	Write-Transcript "Building..."
	# ... work ...
}

# With elapsed time
Invoke-Operation "Deploy" {
	# ... work ...
} -ElapsedTime

# Skip operation (logs as skipped)
Invoke-Operation "OptionalTask" { } -Skip

# Return scope object with outputs/errors
$result = Invoke-Operation "Task" {
	Write-Output "result"
} -AsCustomObject
$result.Outputs
$result.Errors
```

#### Parameters

`-Name`

Operation name written when using name-based parameter set.

`-ScriptBlock`

Script block to execute inside operation scope.

`-ElapsedTime`

Shows elapsed time in completion/failure message.

`-AsCustomObject`

Returns a scope object including `Outputs`, `Errors`, and timing.

`-Skip`

Logs skipped operation instead of running the script block.


### `Invoke-RemoteOperation`

```powershell
Invoke-RemoteOperation
	[-ComputerName] <string[]>
	[[-Arguments] <Object>]
	[[-ScriptBlock] <scriptblock>]
	[[-UseSSL] <switch>]
	[[-Credential] <pscredential>]
	[[-Authentication] <AuthenticationMechanism>]
	[[-Function] <scriptblock[]>]
	[[-Assembly] <object[]>]
	[[-Module] <object[]>]
	[<CommonParameters>]

Invoke-RemoteOperation
	[-Session] <PSSession[]>
	[[-Arguments] <Object>]
	[[-ScriptBlock] <scriptblock>]
	[[-Function] <scriptblock[]>]
	[[-Assembly] <object[]>]
	[[-Module] <object[]>]
	[<CommonParameters>]
```

Runs a script block remotely while preserving transcript behavior and richer error traces.

Automatically resolves/imports dependent functions/modules/assemblies.

```powershell
# Basic remote execution
Invoke-RemoteOperation -ComputerName "server01" -ScriptBlock {
	Write-Transcript "Running on $env:COMPUTERNAME"
	Get-Service
}

# Multiple computers
Invoke-RemoteOperation -ComputerName "server01","server02" -ScriptBlock {
	Write-Transcript "Hello from $env:COMPUTERNAME"
}

# With arguments
Invoke-RemoteOperation -ComputerName "server01" -Arguments "IIS" -ScriptBlock {
	param($serviceName)
	Get-Service $serviceName
}

# With credentials and SSL
$cred = Get-Credential
Invoke-RemoteOperation -ComputerName "server01" -Credential $cred -UseSSL -ScriptBlock {
	# ... work ...
}

# Using existing session
$session = New-PSSession -ComputerName "server01"
Invoke-RemoteOperation -Session $session -ScriptBlock {
	Write-Transcript "Using existing session"
}

# Include functions and modules
Invoke-RemoteOperation -ComputerName "server01" `
	-Function { function MyHelper { "helper" } } `
	-Module "MyModule" `
	-ScriptBlock {
		MyHelper
	}
```

#### Parameters

`-ComputerName`

Target computer names for remoting.

`-Session`

Existing remoting sessions to execute against.

`-Arguments`

Argument list passed to remote main script block.

`-ScriptBlock`

Remote script block to execute.

`-UseSSL`

Uses HTTPS transport for computer-name remoting.

`-Credential`

Credential used for remote connection.

`-Authentication`

Authentication mechanism for remote connection.

`-Function`

Additional function script blocks to include in remote script.

`-Assembly`

Assemblies to import in remote session before execution.

`-Module`

Modules to import in remote session before execution.


### `Register-RemoteImport`

```powershell
Register-RemoteImport
	[-Command] <CommandInfo[]>
	[<CommonParameters>]

Register-RemoteImport
	[-Function] <scriptblock[]>
	[<CommonParameters>]
```

Registers function/alias definitions that may be injected into remote execution contexts.

```powershell
# Register function by command
function Get-CustomData { "data" }
Register-RemoteImport -Command (Get-Command Get-CustomData)

# Later, it's automatically available in remote operations
Invoke-RemoteOperation -ComputerName "server01" -ScriptBlock {
	Get-CustomData  # Available without explicit import
}

# Register function by script block
Register-RemoteImport -Function { function MyHelper { "helper" } }

# Register multiple functions
$functions = Get-Command Get-Data, Set-Data
Register-RemoteImport -Command $functions
```

#### Parameters

`-Command`

Commands whose function and alias definitions should be registered for remoting.

`-Function`

Function script blocks to register explicitly for remoting.




### `Trace-Error`

```powershell
Trace-Error
	[-ErrorRecord] <ErrorRecord>
	[-Silent]
	[[-ErrorTrace] <string>]
	[<CommonParameters>]
```

Marks errors as handled in current transcript scope and records them for operation context.

Avoids duplicate reporting for the same exception instance.

```powershell
# Mark error as handled
try {
	throw "Something failed"
}
catch {
	Trace-Error $_
}

# Silent mode (no immediate output)
try {
	throw "Error"
}
catch {
	Trace-Error $_ -Silent
	# Handle error without logging
}

# With additional trace information
try {
	throw "Error"
}
catch {
	$trace = "Additional context: $($_.ScriptStackTrace)"
	Trace-Error $_ -ErrorTrace $trace
}
```

#### Parameters

`-ErrorRecord`

Error record to mark and track.

`-Silent`

Suppresses immediate transcript output for first-time handling.

`-ErrorTrace`

Supplemental trace text cached for later formatting.



### `Update-OperationProgress`

```powershell
Update-OperationProgress
	[-Message] <string>
	[<CommonParameters>]
```

Updates in-place progress text in interactive console (non-redirected output only).

```powershell
# Show progress during loop
$total = 100
1..$total | ForEach-Object {
	Update-OperationProgress "Processing $_ of $total"
	Start-Sleep -Milliseconds 50
}
Clear-OperationProgress

# Show file processing progress
Get-ChildItem *.txt | ForEach-Object {
	Update-OperationProgress "Processing $($_.Name)"
	# ... process file ...
}
Clear-OperationProgress

# Clear progress with empty message
Update-OperationProgress ""
```

#### Parameters

`-Message`

Progress message text. Empty value clears progress display.


### `Write-Transcript`

```powershell
Write-Transcript
	[[-Message] <Object>]
	[[-Level] <string>]
	[[-Indent] <int>]
	[-FileOnly]
	[-ConsoleOnly]
	[-SkipEmptyLine]
	[[-Buffer] <Text.StringBuilder>]
	[<CommonParameters>]
```

Writes formatted transcript message to host and/or log file.

```powershell
# Basic message
Write-Transcript "Processing started"

# With level
Write-Transcript "Warning: High memory usage" -Level Warning
Write-Transcript "Error occurred" -Level Error
Write-Transcript "Debug info" -Level Debug

# File only (no console output)
Write-Transcript "Internal log message" -FileOnly

# Console only (no log file)
Write-Transcript "User message" -ConsoleOnly

# With indentation
Write-Transcript "Main task" -Indent 0
Write-Transcript "Sub task 1" -Indent 1
Write-Transcript "Sub task 2" -Indent 1

# Multi-line with skip empty lines
$message = "Line 1`n`nLine 3"
Write-Transcript $message -SkipEmptyLine

# Pipeline input
"Task 1", "Task 2" | Write-Transcript
```

#### Parameters

`-Message` *ValueFromPipeline*

Message object or record to write.

`-Level`

Accepts `Info`, `Debug`, `Warning` or `Error`. When omitted, it detects error or warning records automatically.

`-FileOnly`

Writes only to transcript log file.

`-ConsoleOnly`

Writes only to console/host output.

`-Indent`

Indent level in 2-space units.

`-SkipEmptyLine`

Omits empty lines from multi-line message output.

`-Buffer`

Target string builder buffer used before flush.


### `XInvoke-Operation`

```powershell
XInvoke-Operation
	[-Name] <string>
	[-ScriptBlock] <scriptblock>
	[-ElapsedTime]
	[-AsCustomObject]
	[<CommonParameters>]

XInvoke-Operation
	[-ScriptBlock] <scriptblock>
	[-AsCustomObject]
	[<CommonParameters>]
```

Shorthand for `Invoke-Operation -Skip`.

```powershell
# Skip operation with name
XInvoke-Operation "OptionalTask" {
	# This won't execute
	Write-Transcript "Skipped"
}

# Skip without name
XInvoke-Operation {
	# This won't execute
}
```

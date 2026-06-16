# Convert-ChocolateyPackage

## SYNOPSIS
Converts a Chocolatey package to another format.

## SYNTAX

### ByPath (Default)
```
Convert-ChocolateyPackage -Path <String[]> -ToFormat <String> [-IgnoreDependencies] [-ForceSelfService]
 [-Force] [-CacheLocation <String>] [-NoProgress] [-Timeout <Int32>] [-ProxyLocation <String>]
 [-ProxyCredential <PSCredential>] [-ProxyBypassList <String[]>] [-ProxyBypassOnLocal] [-AllowUnofficialBuild]
 [-FailOnStandardError] [-UseSystemPowerShell] [-SkipCompatibilityChecks] [-IgnoreHttpCache]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### AllInDirectory
```
Convert-ChocolateyPackage [-IncludeAll] -ToFormat <String> [-IgnoreDependencies] [-ForceSelfService] [-Force]
 [-CacheLocation <String>] [-NoProgress] [-Timeout <Int32>] [-ProxyLocation <String>]
 [-ProxyCredential <PSCredential>] [-ProxyBypassList <String[]>] [-ProxyBypassOnLocal] [-AllowUnofficialBuild]
 [-FailOnStandardError] [-UseSystemPowerShell] [-SkipCompatibilityChecks] [-IgnoreHttpCache]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Wraps `choco convert` to convert a `.nupkg` file into a different package format.
Currently supports converting to Microsoft Intune (`.intunewin`) format.

This command requires Chocolatey for Business.

## EXAMPLES

### EXAMPLE 1
```
Convert-ChocolateyPackage -Path 'sysinternals.2024.1.0.nupkg' -ToFormat intune
```

Converts the sysinternals nupkg to a Microsoft Intune package.

### EXAMPLE 2
```
Convert-ChocolateyPackage -IncludeAll -ToFormat intune
```

Converts all `.nupkg` files in the current directory to Intune format.

### EXAMPLE 3
```
Get-ChildItem -Filter '*.nupkg' | Select-Object -ExpandProperty FullName | Convert-ChocolateyPackage -ToFormat intune
```

Converts each nupkg found by pipeline to Intune format.

## PARAMETERS

### -AllowUnofficialBuild
Allow the command to run when using an unofficial Chocolatey build.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CacheLocation
Location for Chocolatey's download cache.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -FailOnStandardError
Fail if Chocolatey writes to the standard error stream.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Force
Force the conversion behavior.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ForceSelfService
Force the command to be handled through Chocolatey self-service when the feature
is enabled.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -IgnoreDependencies
Ignore package dependencies during conversion.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -IgnoreHttpCache
Ignore cached HTTP responses.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -IncludeAll
Convert all `.nupkg` files found in the current working directory.

```yaml
Type: SwitchParameter
Parameter Sets: AllInDirectory
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -NoProgress
Do not show progress percentages.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Path
Path to the `.nupkg` file to convert.
Accepts pipeline input and multiple values.

```yaml
Type: String[]
Parameter Sets: ByPath
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -ProxyBypassList
Regular-expression list of hosts that should bypass the proxy.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ProxyBypassOnLocal
Bypass the proxy for local connections.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ProxyCredential
Credential to authenticate to the proxy.

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ProxyLocation
Explicit proxy location to use for the Chocolatey command.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SkipCompatibilityChecks
Skip Chocolatey and licensed extension compatibility warnings.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Timeout
Command execution timeout in seconds.
Use `0` for infinite timeout.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ToFormat
Target format for the conversion.
The only currently supported value is `intune`.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -UseSystemPowerShell
Run PowerShell in an external process instead of the embedded host.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Void
## NOTES
https://docs.chocolatey.org/en-us/create/commands/convert/

## RELATED LINKS




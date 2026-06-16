# Optimize-ChocolateyPackage

## SYNOPSIS
Optimizes installed Chocolatey packages to reduce disk space usage.

## SYNTAX

```
Optimize-ChocolateyPackage [[-Name] <String[]>] [-ReduceNupkgOnly] [-ForceSelfService] [-Force]
 [[-CacheLocation] <String>] [-NoProgress] [[-Timeout] <Int32>] [[-ProxyLocation] <String>]
 [[-ProxyCredential] <PSCredential>] [[-ProxyBypassList] <String[]>] [-ProxyBypassOnLocal]
 [-AllowUnofficialBuild] [-FailOnStandardError] [-UseSystemPowerShell] [-SkipCompatibilityChecks]
 [-IgnoreHttpCache] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Wraps `choco optimize` to reduce the on-disk footprint of installed packages.
With Package Optimizer:

- Each `.nupkg` file is reduced to 5 KB or less.
- Zip and installer files are automatically removed from the package directory.
- Zip and installer files are removed from the TEMP cache.

This command requires Chocolatey Licensed Edition.

## EXAMPLES

### EXAMPLE 1
```
Optimize-ChocolateyPackage
```

Optimizes all installed packages, removing redundant installers and reducing
nupkg file sizes.

### EXAMPLE 2
```
Optimize-ChocolateyPackage -Name 'googlechrome'
```

Optimizes only the googlechrome package.

### EXAMPLE 3
```
Optimize-ChocolateyPackage -ReduceNupkgOnly
```

Reduces nupkg file sizes without removing downloaded installers.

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
Position: 2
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
Force the optimization behavior.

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

### -Name
Package id to optimize.
When omitted, all installed packages are optimized.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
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

### -ProxyBypassList
Regular-expression list of hosts that should bypass the proxy.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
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
Position: 5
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
Position: 4
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ReduceNupkgOnly
Reduce only the size of the `.nupkg` file; leave downloaded installers in place.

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
Position: 3
Default value: 0
Accept pipeline input: True (ByPropertyName)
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
https://docs.chocolatey.org/en-us/choco/commands/optimize/

## RELATED LINKS




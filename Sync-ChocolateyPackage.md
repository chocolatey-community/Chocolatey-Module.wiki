# Sync-ChocolateyPackage

## SYNOPSIS
Synchronizes Chocolatey with software installed outside of Chocolatey.

## SYNTAX

```
Sync-ChocolateyPackage [[-Id] <String>] [[-PackageId] <String>] [[-OutputDirectory] <String>]
 [-ForceSelfService] [-Force] [[-CacheLocation] <String>] [-NoProgress] [[-Timeout] <Int32>]
 [[-ProxyLocation] <String>] [[-ProxyCredential] <PSCredential>] [[-ProxyBypassList] <String[]>]
 [-ProxyBypassOnLocal] [-AllowUnofficialBuild] [-FailOnStandardError] [-UseSystemPowerShell]
 [-SkipCompatibilityChecks] [-IgnoreHttpCache] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Wraps `choco sync` to scan the system for software that has been installed
outside Chocolatey, generates Chocolatey packages for those programs, and
baselines them against the Chocolatey package list.

Returns one `PSCustomObject` per synchronized entry with properties
`PackageId`, `DisplayName`, `Version`, and `NewPackage` (`[bool]`).

This command requires Chocolatey for Business.

## EXAMPLES

### EXAMPLE 1
```
Sync-ChocolateyPackage
```

Synchronizes all software installed outside of Chocolatey.

### EXAMPLE 2
```
Sync-ChocolateyPackage -Id 'Putty'
```

Synchronizes the Putty entry from Programs and Features into Chocolatey.

### EXAMPLE 3
```
Sync-ChocolateyPackage -Id 'Putty' -PackageId 'putty.portable'
```

Synchronizes Putty and assigns it the custom package id 'putty.portable'.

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
Position: 4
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
Force the sync behavior.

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

### -Id
Display Name of the software entry in Programs and Features to synchronize.
When omitted, all untracked software is synchronized.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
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

### -OutputDirectory
Directory where generated Chocolatey package files should be saved.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -PackageId
Custom Chocolatey package id to assign when synchronizing a specific program.
Used together with `-Id`.
Requires Chocolatey for Business.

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

### -ProxyBypassList
Regular-expression list of hosts that should bypass the proxy.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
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
Position: 7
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
Position: 6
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
Position: 5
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

### System.Management.Automation.PSObject
## NOTES
https://docs.chocolatey.org/en-us/choco/commands/sync/

## RELATED LINKS




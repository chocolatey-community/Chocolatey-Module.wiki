# Publish-ChocolateyPackage

## SYNOPSIS
Pushes a Chocolatey package file to a source feed.

## SYNTAX

```
Publish-ChocolateyPackage [-Path] <String[]> [[-Source] <String>] [[-ApiKey] <String>] [-Force]
 [[-CacheLocation] <String>] [-NoProgress] [[-Timeout] <Int32>] [[-ProxyLocation] <String>]
 [[-ProxyCredential] <PSCredential>] [[-ProxyBypassList] <String[]>] [-ProxyBypassOnLocal]
 [-AllowUnofficialBuild] [-FailOnStandardError] [-UseSystemPowerShell] [-SkipCompatibilityChecks]
 [-IgnoreHttpCache] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Wraps `choco push` to publish one or more `.nupkg` files to a Chocolatey-compatible
package feed.
Requires a source URL and, for authenticated feeds such as the
Chocolatey Community Repository, an API key.

## EXAMPLES

### EXAMPLE 1
```
Publish-ChocolateyPackage -Path '.\mypackage.1.0.0.nupkg' -Source 'https://push.chocolatey.org/' -ApiKey 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
```

Pushes mypackage 1.0.0 to the Chocolatey Community Repository.

### EXAMPLE 2
```
Publish-ChocolateyPackage -Path '.\mypackage.1.0.0.nupkg' -Source 'https://proget.example.com/nuget/choco/'
```

Pushes the package to an internal ProGet feed (no API key needed if the feed allows anonymous push).

### EXAMPLE 3
```
Get-ChildItem -Path '.\output\' -Filter '*.nupkg' | Select-Object -ExpandProperty FullName | Publish-ChocolateyPackage -Source 'https://internalrepo/nuget/choco/'
```

Publishes every nupkg in the output folder via pipeline.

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

### -ApiKey
API key for the target source feed.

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
Force the push behavior.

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
Path to the `.nupkg` file to publish.
Accepts pipeline input and multiple values.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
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

### -Source
Source feed URL to push the package to.
Required for the Chocolatey Community
Repository (https://push.chocolatey.org/).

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

### System.Void
## NOTES
https://docs.chocolatey.org/en-us/choco/commands/push/

## RELATED LINKS




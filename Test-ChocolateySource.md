# Test-ChocolateySource

## SYNOPSIS
Verify the source settings matches the given parameters.

## SYNTAX

```
Test-ChocolateySource [-Name] <String> [[-Source] <String>] [-Disabled] [-BypassProxy] [-SelfService]
 [[-Priority] <Int32>] [[-Credential] <PSCredential>] [[-KeyUser] <Object>] [[-Key] <Object>]
 [<CommonParameters>]
```

## DESCRIPTION
This command compares the properties of the source found by name, with the parameters given.

## EXAMPLES

### EXAMPLE 1
```
Test-ChocolateySource -source https://chocolatey.org/api/v2 -priority 0
```

## PARAMETERS

### -BypassProxy
Bypass Proxy - Is this source explicitly bypass any explicitly or
system configured proxies?
Defaults to false.
Available in 0.10.4+.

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

### -Credential
Validate Credential used with authenticated feeds.

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Disabled
Test whether the source to is registered but disabled.
By default it checks if enabled.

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

### -Key
API Key for the registered source (used instead of credential when password length > 240 char).

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -KeyUser
API Key User for the registered source.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
Name - the name of the source to find for comparison.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Priority
Priority - The priority order of this source as compared to other
sources, lower is better.
Defaults to 0 (no priority).
All priorities
above 0 will be evaluated first, then zero-based values will be
evaluated in config file order.
Available in 0.9.9.9+.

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

### -SelfService
Is Self-Service ?
- Is this source be allowed to be used with self-
service?
Requires business edition (v1.10.0+) with feature
'useBackgroundServiceWithSelfServiceSourcesOnly' turned on.
Defaults to
false.
Available in 0.10.4+.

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
Source - The source.
This can be a folder/file share or an http location.
If it is a url, it will be a location you can go to in a browser and
it returns OData with something that says Packages in the browser,
similar to what you see when you go to https://chocolatey.org/api/v2/.
Defaults to empty.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### System.Boolean
## NOTES
https://github.com/chocolatey/choco/wiki/CommandsSource

## RELATED LINKS




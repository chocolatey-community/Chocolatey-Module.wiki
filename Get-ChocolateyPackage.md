# Get-ChocolateyPackage

## SYNOPSIS
List the packages installed on the local machine.

## SYNTAX

```
Get-ChocolateyPackage [[-Name] <String>] [[-Version] <String>] [-ByIdOnly] [-IdStartsWith] [-Exact]
 [-ByPassCache] [<CommonParameters>]
```

## DESCRIPTION
Retrieve the list of packages installed locally or to search for a specific package
installed, with a specific version.

## EXAMPLES

### EXAMPLE 1
```
Get-ChocolateyPackage -Name chocolatey
```

## PARAMETERS

### -ByIdOnly
ByIdOnly - Only return packages where the id contains the search filter.
Available in 0.9.10+.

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

### -ByPassCache
ByPassCache - Bypass the local cache of packages and get the latest list from

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Exact
Exact - Only return packages with this exact name.
Available in 0.9.10+.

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

### -IdStartsWith
IdStartsWith - Only return packages where the id starts with the search
filter.
Available in 0.9.10+.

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
Name or part of the name of the Package to search for.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Version
Version of the package you're looking for.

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

## NOTES
https://github.com/chocolatey/choco/wiki/CommandsList

## RELATED LINKS




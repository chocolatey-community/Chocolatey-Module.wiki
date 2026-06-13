# Enable-ChocolateyFeature

## SYNOPSIS
Disable a Chocolatey Feature

## SYNTAX

```
Enable-ChocolateyFeature [-Name] <String> [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Allows you to enable a Chocolatey Feature usually accessed by choco feature enable -n=bob

## EXAMPLES

### EXAMPLE 1
```
Enable-ChocolateyFeature -Name 'MyChocoFeatureName'
```

## PARAMETERS

### -Name
Name of the Chocolatey Feature to disable

```yaml
Type: String
Parameter Sets: (All)
Aliases: Feature

Required: True
Position: 1
Default value: None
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
https://github.com/chocolatey/choco/wiki/CommandsFeature

## RELATED LINKS




# Install-ChocolateyLicense

## SYNOPSIS
Installs a Chocolatey license file.

## SYNTAX

### Path (Default)
```
Install-ChocolateyLicense -Path <String> [-InstallDir <String>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

### Content
```
Install-ChocolateyLicense -Content <String> [-InstallDir <String>] 
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Installs a Chocolatey license file into the standard Chocolatey license
folder from either a source file path or raw XML content.

## EXAMPLES

### EXAMPLE 1
```
Install-ChocolateyLicense -Path C:\secure\chocolatey.license.xml
```

### EXAMPLE 2
```
Install-ChocolateyLicense -Content $licenseXml
```

## PARAMETERS

### -Content
Raw Chocolatey license XML content.

```yaml
Type: String
Parameter Sets: Content
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -InstallDir
Path where Chocolatey is installed.
Defaults to the resolved
ChocolateyInstall path.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: (Get-ChocolateyInstallPath -ErrorAction 'Stop')
Accept pipeline input: False
Accept wildcard characters: False
```

### -Path
Path to a Chocolatey license XML file.

```yaml
Type: String
Parameter Sets: Path
Aliases:

Required: True
Position: Named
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

### System.IO.FileInfo
## NOTES

## RELATED LINKS




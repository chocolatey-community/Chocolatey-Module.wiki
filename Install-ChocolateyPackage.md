# Install-ChocolateyPackage

## SYNOPSIS
Installs a Chocolatey package or a list of packages (sometimes specified as a packages.config).

## SYNTAX

```
Install-ChocolateyPackage [-Name] <String[]> [[-Version] <String>] [[-Source] <Object>]
 [[-Credential] <PSCredential>] [-Force] [[-CacheLocation] <String>] [-NoProgress] [-AcceptLicense]
 [[-Timeout] <Int32>] [-x86] [[-InstallArguments] <String>] [[-InstallArgumentsSensitive] <String>]
 [[-PackageParameters] <String>] [[-PackageParametersSensitive] <String>] [-OverrideArguments] [-NotSilent]
 [-ApplyArgsToDependencies] [-AllowDowngrade] [-IgnoreDependencies] [-ForceDependencies] [-SkipPowerShell]
 [-IgnoreChecksum] [-AllowEmptyChecksum] [-ignorePackageCodes] [-UsePackageCodes] [-StopOnFirstFailure]
 [-SkipCache] [-UseDownloadCache] [-SkipVirusCheck] [-VirusCheck] [[-VirusPositive] <Int32>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Once the Chocolatey Software has been installed (see Install-ChocolateySoftware) this command
allows you to install Software packaged for Chocolatey.

## EXAMPLES

### EXAMPLE 1
```
Install-ChocolateyPackage -Name Chocolatey -Version 0.10.8
```

## PARAMETERS

### -AcceptLicense
AcceptLicense - Accept license dialogs automatically.
Reserved for future use.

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

### -AllowDowngrade
AllowDowngrade - Should an attempt at downgrading be allowed?
Defaults to false.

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

### -AllowEmptyChecksum
Allow Empty Checksums - Allow packages to have empty/missing checksums
for downloaded resources from non-secure locations (HTTP, FTP).
Use this
switch is not recommended if using sources that download resources from
the internet.
Overrides the default feature 'allowEmptyChecksums' set to
'False'.
Available in 0.10.0+.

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

### -ApplyArgsToDependencies
Apply Install Arguments To Dependencies  - Should install arguments be
applied to dependent packages?
Defaults to false.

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
CacheLocation - Location for download cache, defaults to %TEMP% or value
in chocolatey.config file.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Credential
Credential used with authenticated feeds.
Defaults to empty.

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

### -Force
Force - force the behavior.
Do not use force during normal operation -
it subverts some of the smart behavior for commands.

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

### -ForceDependencies
ForceDependencies - Force dependencies to be reinstalled when force
installing package(s).
Must be used in conjunction with --force.
Defaults to false.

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

### -IgnoreChecksum
IgnoreChecksums - Ignore checksums provided by the package.
Overrides
the default feature 'checksumFiles' set to 'True'.
Available in 0.9.9.9+.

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
IgnoreDependencies - Ignore dependencies when installing package(s).
Defaults to false.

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

### -ignorePackageCodes
IgnorePackageExitCodes - Exit with a 0 for success and 1 for non-success,
no matter what package scripts provide for exit codes.
Overrides the
default feature 'usePackageExitCodes' set to 'True'.
Available in 0.-9.10+.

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

### -InstallArguments
InstallArguments - Install Arguments to pass to the native installer in
the package.
Defaults to unspecified.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 7
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -InstallArgumentsSensitive
InstallArgumentsSensitive - Install Arguments to pass to the native
installer in the package that are sensitive and you do not want logged.
Defaults to unspecified.
Available in 0.10.1+.
[Licensed editions](https://chocolatey.org/compare) only.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 8
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Name
Package Name to install, either from a configured source, a specified one such as a folder,
or the current directory '.'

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

### -NoProgress
Do Not Show Progress - Do not show download progress percentages.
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

### -NotSilent
NotSilent - Do not install this silently.
Defaults to false.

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

### -OverrideArguments
OverrideArguments - Should install arguments be used exclusively without
appending to current package passed arguments?
Defaults to false.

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

### -PackageParameters
PackageParameters - Parameters to pass to the package, that should be handled by the ChocolateyInstall.ps1

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 9
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -PackageParametersSensitive
PackageParametersSensitive - Package Parameters to pass the package that
are sensitive and you do not want logged.
Defaults to unspecified.
Available in 0.10.1+.
[Licensed editions](https://chocolatey.org/compare) only.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 10
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SkipCache
Skip Download Cache - Use the original download even if a private CDN
cache is available for a package.
Overrides the default feature
'downloadCache' set to 'True'.
Available in 0.9.10+.
[Licensed editions](https://chocolatey.org/compare)
only.
See https://chocolatey.org/docs/features-private-cdn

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

### -SkipPowerShell
Skip Powershell - Do not run chocolateyInstall.ps1.
Defaults to false.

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

### -SkipVirusCheck
Skip Virus Check - Skip the virus check for downloaded files on this run.
Overrides the default feature 'virusCheck' set to 'True'.
Available
in 0.9.10+.
[Licensed editions](https://chocolatey.org/compare) only.
See https://chocolatey.org/docs/features-virus-check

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
Source - The source to find the package(s) to install.
Special sources
include: ruby, webpi, cygwin, windowsfeatures, and python.
To specify
more than one source, pass it with a semi-colon separating the values (-
e.g.
"'source1;source2'").
Defaults to default feeds.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StopOnFirstFailure
Stop On First Package Failure - stop running install, upgrade or
uninstall on first package failure instead of continuing with others.
Overrides the default feature 'stopOnFirstPackageFailure' set to 'False'.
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

### -Timeout
CommandExecutionTimeout (in seconds) - The time to allow a command to
finish before timing out.
Overrides the default execution timeout in the
configuration of 2700 seconds.
'0' for infinite starting in 0.10.4.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -UseDownloadCache
Use Download Cache - Use private CDN cache if available for a package.
Overrides the default feature 'downloadCache' set to 'True'.
Available
in 0.9.10+.
[Licensed editions](https://chocolatey.org/compare) only.
See https://chocolate-
y.org/docs/features-private-cdn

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

### -UsePackageCodes
UsePackageExitCodes - Package scripts can provide exit codes.
Use those
for choco's exit code when non-zero (this value can come from a
dependency package).
Chocolatey defines valid exit codes as 0, 1605,
1614, 1641, 3010. 
Overrides the default feature 'usePackageExitCodes'
set to 'True'.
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

### -Version
Version - A specific version to install.
Defaults to unspecified.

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

### -VirusCheck
Virus Check - check downloaded files for viruses.
Overrides the default
feature 'virusCheck' set to 'True'.
Available in 0.9.10+.
Licensed editions only.
See https://chocolatey.org/docs/features-virus-check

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

### -VirusPositive
Virus Check Minimum Scan Result Positives - the minimum number of scan
result positives required to flag a package.
Used when virusScannerType
is VirusTotal.
Overrides the default configuration value
'virusCheckMinimumPositives' set to '5'.
Available in 0.9.10+.
Licensed
editions only.
See https://chocolatey.org/docs/features-virus-check

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 11
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -x86
ForceX86 - Force x86 (32bit) installation on 64 bit systems.
Defaults to false.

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

## NOTES
https://github.com/chocolatey/choco/wiki/CommandsInstall

## RELATED LINKS




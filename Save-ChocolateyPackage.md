# Save-ChocolateyPackage

## SYNOPSIS
Saves Chocolatey packages locally and can internalize them when licensed features are available.

## SYNTAX

### ByName (Default)
```
Save-ChocolateyPackage -Name <String[]> [-Version <String>] [-Source <Object>] [-Credential <PSCredential>]
 [-Prerelease] [-OutputDirectory <String>] [-Force] [-CacheLocation <String>] [-NoProgress] [-AcceptLicense]
 [-Timeout <Int32>] [-ProxyLocation <String>] [-ProxyCredential <PSCredential>] [-ProxyBypassList <String[]>]
 [-ProxyBypassOnLocal] [-AllowUnofficialBuild] [-FailOnStandardError] [-UseSystemPowerShell]
 [-SkipCompatibilityChecks] [-IgnoreHttpCache] [-IgnoreDependencies] [-IgnoreUnfound]
 [-DisablePackageRepositoryOptimizations] [-IgnoreChecksum] [-AllowEmptyChecksum] [-AllowEmptyChecksumSecure]
 [-RequireChecksum] [-IgnoreDependenciesFromSource <String>] [-Internalize] [-ResourcesLocation <String>]
 [-DownloadLocation <String>] [-InternalizeAllUrls] [-AppendUseOriginalLocation] [-SkipCache]
 [-UseDownloadCache] [-SkipVirusCheck] [-VirusCheck] [-VirusPositive <Int32>] [-ForceSelfService]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### InstalledPackages
```
Save-ChocolateyPackage [-InstalledPackages] [-Version <String>] [-Source <Object>] [-Credential <PSCredential>]
 [-Prerelease] [-OutputDirectory <String>] [-Force] [-CacheLocation <String>] [-NoProgress] [-AcceptLicense]
 [-Timeout <Int32>] [-ProxyLocation <String>] [-ProxyCredential <PSCredential>] [-ProxyBypassList <String[]>]
 [-ProxyBypassOnLocal] [-AllowUnofficialBuild] [-FailOnStandardError] [-UseSystemPowerShell]
 [-SkipCompatibilityChecks] [-IgnoreHttpCache] [-IgnoreDependencies] [-IgnoreUnfound]
 [-DisablePackageRepositoryOptimizations] [-IgnoreChecksum] [-AllowEmptyChecksum] [-AllowEmptyChecksumSecure]
 [-RequireChecksum] [-IgnoreDependenciesFromSource <String>] [-Internalize] [-ResourcesLocation <String>]
 [-DownloadLocation <String>] [-InternalizeAllUrls] [-AppendUseOriginalLocation] [-SkipCache]
 [-UseDownloadCache] [-SkipVirusCheck] [-VirusCheck] [-VirusPositive <Int32>] [-ForceSelfService]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Wraps `choco download` to download one or more packages to a local directory.
When the Chocolatey Licensed Extension is installed, this command can also use
licensed download features such as private CDN download cache, virus scan
switches, and package internalization.
Licensed-only parameters throw when
no Chocolatey license file is installed.

Throws a terminating error when the choco output indicates that one or more
packages were not downloaded (output contains `not downloaded`).

## EXAMPLES

### EXAMPLE 1
```
Save-ChocolateyPackage -Name 'sysinternals' -OutputDirectory 'C:\packages'
```

Downloads the latest sysinternals package into `C:\packages`.

### EXAMPLE 2
```
Save-ChocolateyPackage -Name 'notepadplusplus.install' -Internalize -ResourcesLocation '\server\packages'
```

Downloads and internalizes the package using licensed Chocolatey features.

## PARAMETERS

### -AcceptLicense
Accept license dialogs automatically.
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

### -AllowEmptyChecksum
Allow empty or missing checksums for downloaded resources from non-secure locations.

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

### -AllowEmptyChecksumSecure
Allow empty checksums for downloaded resources from secure locations.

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

### -AppendUseOriginalLocation
Append `-UseOriginalLocation` to internalized helper calls.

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

### -Credential
Credential used with authenticated feeds.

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

### -DisablePackageRepositoryOptimizations
Disable Chocolatey's package repository query optimizations.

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

### -DownloadLocation
Local download location to use during internalization.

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
Force the download behavior when Chocolatey supports it.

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
Force handling through Chocolatey self-service when available.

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
Ignore checksums provided by the package.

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
Ignore package dependencies while downloading packages.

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

### -IgnoreDependenciesFromSource
Ignore dependencies that are already present on the named configured source.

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

### -IgnoreHttpCache
Ignore cached HTTP responses when querying sources.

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

### -IgnoreUnfound
Continue downloading remaining packages when one package cannot be found.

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

### -InstalledPackages
Save all currently installed Chocolatey packages instead of specifying package names.

```yaml
Type: SwitchParameter
Parameter Sets: InstalledPackages
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Internalize
Internalize the package by downloading external resources and recompiling it.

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

### -InternalizeAllUrls
Internalize all discovered URLs, not only known helper-based downloads.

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
Package name to save from the configured source or a specified source.

```yaml
Type: String[]
Parameter Sets: ByName
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -NoProgress
Do not show download progress percentages.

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
Directory where downloaded package files should be saved.
Defaults to the current directory.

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

### -Prerelease
Include prerelease packages when resolving a package to download.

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

### -RequireChecksum
Require packages to provide checksums for downloaded resources.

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

### -ResourcesLocation
Resources location to use during internalization.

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

### -SkipCache
Bypass Chocolatey's private CDN download cache.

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

### -SkipVirusCheck
Skip the licensed virus check for downloaded files.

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
Source to find the package(s) to download.
Defaults to configured sources.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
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
Position: Named
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -UseDownloadCache
Use Chocolatey's private CDN download cache when available.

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

### -Version
Specific version to download.
Defaults to the latest available version.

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

### -VirusCheck
Enable the licensed virus check for downloaded files.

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
Minimum number of positive virus scan results required to flag a package.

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
https://docs.chocolatey.org/en-us/choco/commands/download/

## RELATED LINKS




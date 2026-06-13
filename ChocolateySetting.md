# ChocolateySetting

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | System.String | Name - the name of the Setting. | |
| **Ensure** | Write | Ensure | Indicate whether the Chocolatey Setting should be enabled or disabled on the system. | `Absent`, `Present` |
| **Value** | Write | System.String | Value - the value of the Setting, if ensure is set to present. When Ensure is absent, the setting's value is cleared. | |
| **Reasons** | Read | ChocolateyReason[] | | |

## Description

Chocolatey lets you set or unset general Settings.
This resources lets you set or unset a Setting.

## Examples

### Example 1


This is an unofficial module with DSC resource to Install and configure Chocolatey.


```powershell
configuration Example
{
    Import-DscResource -ModuleName Chocolatey

    Node localhost {
        ChocolateySetting ChococacheLocation {
            Ensure = 'Present'
            Name   = 'cacheLocation'
            Value  = 'C:\Temp\Choco'
        }
    }
}
```


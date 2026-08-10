# New-UniversalAutomationRepositoryPackage

## SYNOPSIS
Creates an offline PowerShell Universal automation repository package.

## SYNTAX

```
New-UniversalAutomationRepositoryPackage [-BuiltModuleManifest] <String> [-OutputDirectory] <String>
 [-ModuleVersion] <String> [[-StagingDirectoryName] <String>] [[-ZipName] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Stages the built module and its required modules using the PowerShell
Universal repository layout, creates a <ModuleName>.psd1 repository
manifest, and compresses it.

## EXAMPLES

### EXAMPLE 1
```
New-UniversalAutomationRepositoryPackage @packageParameters -Confirm:$false
```

## PARAMETERS

### -BuiltModuleManifest
Path to the manifest of the built project module.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ModuleVersion
Built module version used for the repository manifest and default zip name.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OutputDirectory
Directory where the staging folder and zip package are created.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -StagingDirectoryName
Name of the temporary repository staging directory.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: PsuRepository
Accept pipeline input: False
Accept wildcard characters: False
```

### -ZipName
Optional explicit name for the generated zip package.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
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




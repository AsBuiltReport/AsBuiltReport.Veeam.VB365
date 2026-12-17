<!-- ********** DO NOT EDIT THESE LINKS ********** -->
<p align="center">
    <a href="https://www.asbuiltreport.com/">
        <img src="https://raw.githubusercontent.com/AsBuiltReport/.github/main/assets/repo-banners/AsBuiltReport.Veeam.VB365.png" alt="AsBuiltReport.Veeam.VB365" width="880"></a>
</p>
<p align="center">
    <a href="https://www.powershellgallery.com/packages/AsBuiltReport.Veeam.VB365/" alt="PowerShell Gallery Version">
        <img src="https://img.shields.io/powershellgallery/v/AsBuiltReport.Veeam.VB365.svg?color=1F5FD0" /></a>
    <a href="https://www.powershellgallery.com/packages/AsBuiltReport.Veeam.VB365/" alt="PS Gallery Downloads">
        <img src="https://img.shields.io/powershellgallery/dt/AsBuiltReport.Veeam.VB365.svg?color=012456" /></a>
    <a href="https://www.powershellgallery.com/packages/AsBuiltReport.Veeam.VB365/" alt="PS Platform">
        <img src="https://img.shields.io/powershellgallery/p/AsBuiltReport.Veeam.VB365.svg?color=FFD02B" /></a>
</p>
<p align="center">
    <a href="https://github.com/AsBuiltReport/AsBuiltReport.Veeam.VB365/graphs/commit-activity" alt="GitHub Last Commit">
        <img src="https://img.shields.io/github/last-commit/AsBuiltReport/AsBuiltReport.Veeam.VB365/master.svg" /></a>
    <a href="https://raw.githubusercontent.com/AsBuiltReport/AsBuiltReport.Veeam.VB365/master/LICENSE" alt="GitHub License">
        <img src="https://img.shields.io/github/license/AsBuiltReport/AsBuiltReport.Veeam.VB365.svg" /></a>
    <a href="https://github.com/AsBuiltReport/AsBuiltReport.Veeam.VB365/graphs/contributors" alt="GitHub Contributors">
        <img src="https://img.shields.io/github/contributors/AsBuiltReport/AsBuiltReport.Veeam.VB365.svg?color=012456"/></a>
</p>
<!-- ********** DO NOT EDIT THESE LINKS ********** -->

> [!WARNING]
> This community-maintained project is currently seeking a maintainer to help sustain ongoing development, address issues, review contributions, and keep compatibility with current Veeam Backup for Microsoft 365 releases.
>
> Maintainers and contributors can help by reporting issues, submitting pull requests, improving documentation, and testing new releases. This project has no sponsorship or direct support from Veeam, its employees, or any of its affiliates.

Veeam VB365 As Built Report is a PowerShell module that works in conjunction with [AsBuiltReport.Core](https://github.com/AsBuiltReport/AsBuiltReport.Core).

[AsBuiltReport](https://github.com/AsBuiltReport/AsBuiltReport) is an open-source community project that utilizes PowerShell to produce as-built documentation in multiple document formats for various vendors and technologies.

Please refer to the AsBuiltReport [website](https://www.asbuiltreport.com) for more detailed information about this project.

# <img src="https://raw.githubusercontent.com/AsBuiltReport/.github/main/assets/section-icons/sample-reports.svg" alt="" width="28" height="28" align="top"> Sample Reports

## Sample Report - Veeam Style with EnableHealthCheck

Sample Veeam VB365 As Built report HTML file: [Sample Veeam VB365 As Built Report.html](https://htmlpreview.github.io/?https://raw.githubusercontent.com/AsBuiltReport/AsBuiltReport.Veeam.VB365/dev/Samples/Sample%20Veeam%20VB365%20As%20Built%20Report.html)

## Sample Diagram

Sample Veeam VB365 As Built report diagram file: [Sample Veeam VB365 As Built Report Diagram](https://github.com/AsBuiltReport/AsBuiltReport.Veeam.VB365/raw/dev/Samples/AsBuiltReport.Veeam.VB365.png)

![Sample Diagram](Samples/AsBuiltReport.Veeam.VB365.png)

# <img src="https://raw.githubusercontent.com/AsBuiltReport/.github/main/assets/section-icons/getting-started.svg" alt="" width="28" height="28" align="top"> Getting Started

Below are the instructions on how to install, configure, and generate a Veeam VB365 As Built report.

## <img src="https://raw.githubusercontent.com/AsBuiltReport/.github/main/assets/section-icons/supported-versions.svg" alt="" width="24" height="24" align="top"> Supported Versions

The Veeam VB365 As Built Report supports the following Veeam Backup for Microsoft 365 version:

- Veeam Backup for Microsoft 365 v6+

### PowerShell

This report is compatible with the following PowerShell versions:

| Windows PowerShell 5.1 |    PowerShell 7    |
| :--------------------: | :----------------: |
|   :white_check_mark:   | :white_check_mark: |

## <img src="https://raw.githubusercontent.com/AsBuiltReport/.github/main/assets/section-icons/system-requirements.svg" alt="" width="24" height="24" align="top"> System Requirements

PowerShell 5.1 or PowerShell 7 and the following PowerShell modules are required for generating a Veeam VB365 As Built Report:

- [Veeam.Archiver.PowerShell Module](https://helpcenter.veeam.com/docs/vbo365/powershell/getting_started.html?ver=70)
- [AsBuiltReport.Core Module](https://www.powershellgallery.com/packages/AsBuiltReport.Core/)
- [AsBuiltReport.Chart Module](https://www.powershellgallery.com/packages/AsBuiltReport.Chart/)
- [AsBuiltReport.Diagram Module](https://www.powershellgallery.com/packages/AsBuiltReport.Diagram/)
- [AsBuiltReport.Veeam.VB365 Module](https://www.powershellgallery.com/packages/AsBuiltReport.Veeam.VB365/)

### <img src="https://raw.githubusercontent.com/AsBuiltReport/.github/main/assets/section-icons/required-privileges.svg" alt="" width="20" height="20" align="top"> Required Privileges

Only users with Local Administrator group permissions can generate a Veeam VB365 As Built Report.

## <img src="https://raw.githubusercontent.com/AsBuiltReport/.github/main/assets/section-icons/module-installation.svg" alt="" width="24" height="24" align="top"> Module Installation

### PowerShell

```powershell
Install-Module AsBuiltReport.Core
Install-Module AsBuiltReport.Diagram
Install-Module AsBuiltReport.Chart
Install-Module AsBuiltReport.Veeam.VB365
```

`AsBuiltReport.Chart` is used for report chart generation. This replaces the legacy `PScriboCharts` dependency.

### GitHub

If you are unable to use the PowerShell Gallery, you can still install the module manually. Ensure you repeat the following steps for the [system requirements](https://github.com/AsBuiltReport/AsBuiltReport.Veeam.VB365#wrench-system-requirements) also.

1. Download the code package / [latest release](https://github.com/AsBuiltReport/AsBuiltReport.Veeam.VB365/releases/latest) zip from GitHub.
2. Extract the zip file.
3. Copy the folder `AsBuiltReport.Veeam.VB365` to a path that is set in `$env:PSModulePath`.
4. Open a PowerShell terminal window and unblock the downloaded files with:
    ```powershell
    $path = (Get-Module -Name AsBuiltReport.Veeam.VB365 -ListAvailable).ModuleBase; Unblock-File -Path $path\*.psd1; Unblock-File -Path $path\Src\Public\*.ps1; Unblock-File -Path $path\Src\Private\*.ps1
    ```
5. Close and reopen the PowerShell terminal window.

_Note: You are not limited to installing the module to those example paths; you can add a new entry to the environment variable PSModulePath if you want to use another path._

## <img src="https://raw.githubusercontent.com/AsBuiltReport/.github/main/assets/section-icons/configuration.svg" alt="" width="24" height="24" align="top"> Configuration

The Veeam VB365 As Built Report utilizes a JSON file to allow configuration of report information, options, detail, and health checks.

A Veeam VB365 report configuration file can be generated by executing the following command:

```powershell
New-AsBuiltReportConfig -Report Veeam.VB365 -FolderPath <User specified folder> -Filename <Optional>
```

Executing this command will copy the default Veeam VB365 report JSON configuration to a user-specified folder.

All report settings can then be configured via the JSON file.

The following provides information on how to configure each schema within the report's JSON file.

<!-- ********** DO NOT CHANGE THE REPORT SCHEMA SETTINGS ********** -->

### Report

The **Report** schema provides configuration of the Veeam VB365 report information.

| Sub-Schema          | Setting      | Default                     | Description                                                  |
| ------------------- | ------------ | --------------------------- | ------------------------------------------------------------ |
| Name                | User defined | Veeam VB365 As Built Report | The name of the As Built Report                              |
| Version             | User defined | 1.0                         | The report version                                           |
| Status              | User defined | Released                    | The report release status                                    |
| ShowCoverPageImage  | true / false | true                        | Toggle to enable/disable the display of the cover page image |
| ShowTableOfContents | true / false | true                        | Toggle to enable/disable table of contents                   |
| ShowHeaderFooter    | true / false | true                        | Toggle to enable/disable document headers & footers          |
| ShowTableCaptions   | true / false | true                        | Toggle to enable/disable table captions/numbering            |

### Options

The **Options** schema allows certain options within the report to be toggled on or off.

| Sub-Schema             | Setting             | Default | Description                                                                                  |
| ---------------------- | ------------------- | ------- | -------------------------------------------------------------------------------------------- |
| BackupServerPort       | TCP Port            | 9191    | Specifies the custom port for the backup service.                                            |
| ReportStyle            | Veeam/AsBuiltReport | Veeam   | Sets the report style template.                                                              |
| EnableCharts           | true/false          | true    | Enables or disables report chart generation.                                                 |
| EnableDiagrams         | true/false          | true    | Enables or disables the creation of infrastructure diagrams.                                 |
| EnableDiagramsDebug    | true/false          | false   | Enables or disables the diagram debug option.                                                |
| DiagramWaterMark       | string              | empty   | Sets the watermark for the diagram.                                                          |
| DiagramTheme           | string              | White   | Sets the diagram theme. Options are Black, White, or Neon.                                   |
| ExportDiagrams         | true/false          | false   | Enables or disables the option to export diagrams.                                           |
| ExportDiagramsFormat   | string array        | png     | Sets the format for exporting the infrastructure diagram. Options are dot, png, pdf, or svg. |
| EnableDiagramSignature | true/false          | false   | Enables or disables the diagram signature in the bottom right corner.                        |
| SignatureAuthorName    | string              | empty   | Sets the author name for the diagram signature.                                              |
| SignatureCompanyName   | string              | empty   | Sets the company name for the diagram signature.                                             |
| RoundUnits             | int                 | 1       | Sets the rounding units for data values.                                                     |
| UpdateCheck            | true/false          | true    | Enables or disables the update check option.                                                 |

### InfoLevel

The **InfoLevel** schema allows configuration of each section of the report at a granular level. The following sections can be set.

There are 3 levels (0-2) of detail granularity for each section as follows:

| Setting | InfoLevel         | Description                                                          |
| :-----: | ----------------- | -------------------------------------------------------------------- |
|    0    | Disabled          | Does not collect or display any information                          |
|    1    | Enabled / Summary | Provides summarized information for a collection of objects          |
|    2    | Adv Summary       | Provides condensed, detailed information for a collection of objects |

The table below outlines the default and maximum **InfoLevel** settings for each Infrastructure section.

| Sub-Schema      | Default Setting | Maximum Setting |
| --------------- | :-------------: | :-------------: |
| ServerConfig    |        1        |        1        |
| License         |        1        |        2        |
| Proxy           |        1        |        2        |
| Repository      |        1        |        2        |
| Organization    |        1        |        2        |
| EncryptionKey   |        1        |        2        |
| CloudCredential |        1        |        2        |

The table below outlines the default and maximum **InfoLevel** settings for each Jobs section.

| Sub-Schema    | Default Setting | Maximum Setting |
| ------------- | :-------------: | :-------------: |
| BackupJob     |        1        |        2        |
| BackupCopyJob |        1        |        2        |

The table below outlines the default and maximum **InfoLevel** settings for each Restore Session section.

| Sub-Schema     | Default Setting | Maximum Setting |
| -------------- | :-------------: | :-------------: |
| RestoreSession |        1        |        2        |
| RestorePoint   |        1        |        1        |

### Healthcheck

The **Healthcheck** schema is used to toggle health checks on or off.

## <img src="https://raw.githubusercontent.com/AsBuiltReport/.github/main/assets/section-icons/examples.svg" alt="" width="24" height="24" align="top"> Examples

There are a few examples listed below on running the AsBuiltReport script against a Veeam Backup Server. Refer to the `README.md` file in the main AsBuiltReport project repository for more examples.

```powershell
# Generate a Veeam VB365 As Built Report for Backup Server 'veeam-vbr365.pharmax.local' using specified credentials. Export report to HTML & DOCX formats. Use default report style. Append timestamp to report filename. Save reports to 'C:\Users\Jon\Documents'
PS C:\> New-AsBuiltReport -Report Veeam.VB365 -Target veeam-vbr365.pharmax.local -Username 'Domain\veeam_admin' -Password 'P@ssw0rd' -Format Html,Word -OutputFolderPath 'C:\Users\Jon\Documents' -Timestamp

# Generate a Veeam VB365 As Built Report for Backup Server veeam-vbr365.pharmax.local using specified credentials and report configuration file. Export report to Text, HTML & DOCX formats. Use default report style. Save reports to 'C:\Users\Jon\Documents'. Display verbose messages to the console.
PS C:\> New-AsBuiltReport -Report Veeam.VB365 -Target veeam-vbr365.pharmax.local -Username 'Domain\veeam_admin' -Password 'P@ssw0rd' -Format Html,Word -OutputFolderPath 'C:\Users\Jon\Documents' -ReportConfigFilePath 'C:\Users\Jon\AsBuiltReport\AsBuiltReport.Veeam.VB365.json' -Verbose

# Generate a Veeam VB365 As Built Report for Backup Server veeam-vbr365.pharmax.local using stored credentials. Export report to HTML & Text formats. Use default report style. Highlight environment issues within the report. Save reports to 'C:\Users\Jon\Documents'.
PS C:\> $Creds = Get-Credential
PS C:\> New-AsBuiltReport -Report Veeam.VB365 -Target veeam-vbr365.pharmax.local -Credential $Creds -Format Html,Text -OutputFolderPath 'C:\Users\Jon\Documents' -EnableHealthCheck

# Generate a Veeam VB365 As Built Report for Backup Server veeam-vbr365.pharmax.local using stored credentials. Export report to HTML & DOCX formats. Use default report style. Reports are saved to the user profile folder by default. Attach and send reports via e-mail.
PS C:\> New-AsBuiltReport -Report Veeam.VB365 -Target veeam-vbr365.pharmax.local -Username 'Domain\veeam_admin' -Password 'P@ssw0rd' -Format Html,Word -OutputFolderPath 'C:\Users\Jon\Documents' -SendEmail
```

### <img src="https://raw.githubusercontent.com/AsBuiltReport/.github/main/assets/section-icons/log-collection.svg" alt="" width="20" height="20" align="top"> Log Collection

The `Get-AbrVboLog` cmdlet can be used to collect AsBuiltReport.Veeam.VB365 logs for troubleshooting purposes. This cmdlet collects the logs and diagnostic information from the powershell host running the report and saves them to a specified output folder.

```powershell
# Collect powershell host logs and diagnostic information. Save logs to 'C:\Users\Jon\Desktop\'.
PS C:\> Get-AbrVboLog -OutputFolderPath 'C:\Users\Jon\Desktop\' -IncludeErrorDetails
```

## <img src="https://raw.githubusercontent.com/AsBuiltReport/.github/main/assets/section-icons/known-issues.svg" alt="" width="24" height="24" align="top"> Known Issues

- Error when generating a report in Word format.
  - Error Message: New-AsBuiltReport : The variable '$Images' cannot be retrieved because it has not been set
  - Fix: Disable the generation of the cover page image. Set ShowCoverPageImage to false

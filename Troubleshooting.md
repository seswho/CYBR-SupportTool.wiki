# Components are not detected
Running the CYBRSupportTool.exe does not detect any component although there is at least one component installed.

## Blocked files
Check that the files are not blocked by windows.
Occasionally when downloading files from the internet, Windows marks these files as Blocked. You can see it if you Right click the file -> Properties and then at the bottom there is a button of Unblock.

![Troubleshooting blocked files](https://user-images.githubusercontent.com/11990765/92561794-88e89880-f27d-11ea-816f-faaad7e0b0d8.png)

Click this button to unblock the file.
You will need to do that for all files in the folder.

## Error in the Detect script
Open powershell
Run the Detect.ps1 script in powershell in Debug mode

```powershell
.\Detect.ps1 -Debug -Verbose
```

Review the output on the screen and in the SupportTool_Detect.log log file.
Possible issues:
* Powershell execution policy is preventing the script to run
* Powershell version is not supported (lower than Powershell 2)
* Powershell is running in a language mode that is blocking use of some commands. For more information: https://blogs.msdn.microsoft.com/powershell/2017/11/02/powershell-constrained-language-mode/"

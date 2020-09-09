# Included Files
The CyberArk support tool comes in a ZIP file containing the following files:
|File Name|File Description
---------|----------------
|CYBRSupportTool.exe|Main application file
|CYBRSupportTool.exe.config|Application configuration file
|\bin\CYBRSupportTool-Shared|Powershell module files that are used in the collection scripts
|Detect.ps1|A script to detect installed components
|Main.ps1|A script that collects the required information from each selected component
|Collect-Vault-Logs.ps1|A script to collect Vault configuration and log files
|Collect-CVM-Logs.ps1|A script to collect Cluster Vault Manager configuration and log files
|Collect-PADR-Logs.ps1|A script to collect Vault Disaster Recovery configuration and log files
|Collect-RabbitMQ-Logs.ps1|A script to collect RabbitMQ for Distributed Vaults configuration and log files
|Collect-CPM-Logs.ps1|A script to collect CPM configuration and log files
|Collect-PVWA-Logs.ps1|A script to collect PVWA configuration and log files
|Collect-PSM-Logs.ps1|A script to collect PSM configuration and log files
|Collect-AIM-Logs.ps1|A script to collect AIM configuration and log files
|Collect-EPM-Logs.ps1|A script to collect EPM configuration and log files

All the above files must be in the same folder with the above names.

# Output and Log files
## Output folder
The tool’s output is a ZIP file for every collected component with all relevant logs and configuration files. This ZIP file is created under a folder named “LogsOutput”.
In order to change this path, you can follow these steps:
1.	Edit the Main.ps1 script
2.	Change the path of “$ZipLocationFolder” parameter to the requested path
>Note that the ‘$ScriptLocation’ parameter contains the current script location path and by default this folder is created under it
Log files


After running the tool, two log files are created that includes all the steps taken by the tool.
1.	SupportTool_Detect.log - Includes information about detected installed components
2.	SupportTool.log - Includes all information about the tool actions


In order to change the log files path, you can follow these steps:
1.	For the Detection script, edit the Detect.ps1 script. For the Main script, edit the Main.ps1 script
2.	Change the path of “$LOG_FILE_PATH” parameter to the requested path
>Note that the ‘$ScriptLocation’ parameter contains the current script location path and by default this folder is created under it



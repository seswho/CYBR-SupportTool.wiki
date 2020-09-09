# Using the CYBRSupportTool.exe
Unzip the files to a folder (for example \CYBRSupportTool).
Run the CYBRSupportTool.exe
After running, the tool will automatically detect the installed components on the server (see image of a Lab server with Vault, CPM, PVWA and PSM installed):

![Support Tool main screen](https://user-images.githubusercontent.com/11990765/92561688-59399080-f27d-11ea-83e6-5f92c2fe824a.png)
  
Select the relevant component to collect their logs and click on ‘Next’.
for detailed information about what is collected see specific component section below.
The next screen will allow you to select a time frame which is relevant to the logs to be collected. 
The lower section includes a script output that will report the progress of the logs collection process.
By default the log will contain verbose information (writing in Debug Mode), this switch can be turned off for smaller log files.

![Select time frame](https://user-images.githubusercontent.com/11990765/92561728-69517000-f27d-11ea-8a45-e0860fe8bb27.png)

Once clicking on ‘Collect’ the log collection process will begin and will show in the ‘Script output’ pane the script output log.

![Collecting logs and configurations](https://user-images.githubusercontent.com/11990765/92561752-75d5c880-f27d-11ea-9013-a5c4488eb322.png)

If you wish, once the script finishes you can click on ‘Previous’ to select a different component that might be installed or select a different time frame of collection and run again.
 
# Using the Scripts
In order to run the tools manually using the scripts, please use only the Main.ps1 script.
In order to Detect the components and get their install path, run the Detect.ps1 - the script will print out on the screen the required information.

## Usage
```powershell
Main.ps1 -ComponentName <string> -InstallPath <string> [-Collect]   [-OSInfo] [-EventViewer] [-TimeframeFrom <string>]
[-TimeframeTo <string>] [-AdditionalPaths <string[]>] [<CommonParameters>]
```

|Parameter Name|Type|Description
|--------------|----|-----------
|*Collect*|Switch|Describes that the script should collect information
|*ComponentName*|String|Available values are: Vault, CVM, PADR, RabbitMQ, CPM, PVWA, PSM, AIM, EPM
|*InstallPath*|String|The installation path of the selected component
|OSInfo|Switch|Describes whether to collect OS information (MSInfo32)
|EventViewer|Switch|Describes whether to collect Event Viewer logs (according to time frame)
|TimeFrameFrom|String|Date time to collect logs from (Default will be 72 hours). The time frame format should be according to the current local of the machine running the tool
|TimeFrameTo|String|Date time to collect logs to (Default will be the current time). The time frame format should be according to the current local of the machine running the tool
|AdditionalPaths|String Array|A collection of paths (separated by comma) for additional paths to collect files from


## Usage Examples
Collect all the relevant information of a CPM server between March 13 and April 10 run the following command from PowerShell:
```powershell
.\Main.ps1 –Collect –ComponentName CPM –InstallPath “C:\Program Files (x86)\CyberArk\Password Manager” –OSInfo –TimeframeFrom “13/03/2017 10:00” –TimeframeTo “10/04/2017 20:00”
```

Collecting Logs, Event viewer and configuration information of a PSM server from the last 72 hours installed in non-default path:
```powershell
.\Main.ps1 –Collect –ComponentName PSM –InstallPath “D:\CyberArk\PSM” –EventViewer
```
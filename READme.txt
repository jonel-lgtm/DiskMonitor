1. convert the powershell.exe -ExecutionPolicy Bypass -File "C:\Users\WDAGUtilityAccount\Desktop\Powershell\DiskMonitorGui2.ps1" into shortcut in your desktop and

 put the powershell.exe -ExecutionPolicy Bypass -File "C:\Users\WDAGUtilityAccount\Desktop\Powershell\DiskMonitorGui2.ps1" and save

2. create a task scheduler and assign the powershell.exe you created and under actions additional arguments put this script powershell.exe -ExecutionPolicy Bypass -File "C:\Users\WDAGUtilityAccount\Desktop\Powershell\DiskMonitorGui2.ps1"
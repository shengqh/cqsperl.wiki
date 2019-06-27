In Windows 10,
```
Stop docker etc
Type “Hyper-V Manager” in task-bar search box and run it.
Select your PC in the left hand pane (Mine is called DESKTOP-CBP**)
Right click on the correct virtual machine (Mine is called MobyLinuxVM)
Select “Turn off” (If it is running)
Right click on it again and select “Move”
Follow the prompts

in docker desktop context menu --> settings --> Advanced --> Disk image location,
before restarting otherwise it creates one again in C: drive.
```

If you have issue with setting disk image location in docker desktop, move the old image to other place, change disk image location, close docker desktop, move the old image back, restart docker desktop.

# Ubuntu Multipass


## Bootcamp

```
multipass launch --name dw


```

[Using VirtualBox in Multipass on Windows](https://multipass.run/docs/using-virtualbox-in-multipass-windows):
```
multipass set local.driver=virtualbox
PS> & $env:USERPROFILE\Downloads\PSTools\PsExec.exe -s -i $env:VBOX_MSI_INSTALL_PATH\VirtualBox.exe
```

## Nework

[Networking tricks with Multipass in Virtualbox on Windows (Bridged interfaces and Port Forwards)](https://jon.sprig.gs/blog/post/1574)

```

C:\WINDOWS\system32>C:\Users\JON\Downloads\sysinternals\PsExec64.exe -s "c:\program files\oracle\virtualbox\vboxmanage" modifyvm "witty-kelpie" --nic2 bridged --bridgeadapter2 "DisplayLink Network Adapter NCM" --nic3 bridged --bridgeadapter3 "Intel(R) Dual Band Wireless-AC 8260" --nic4 bridged --bridgeadapter4 "Intel(R) Ethernet Connection I219-LM"
C:\WINDOWS\system32>C:\Users\JON\Downloads\sysinternals\PsExec64.exe -s "c:\program files\oracle\virtualbox\vboxmanage" showvminfo "witty-kelpie"



```


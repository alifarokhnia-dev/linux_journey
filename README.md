# linux_journey
Welcome!
this is where I record each step I take through learning linux.


# Chapter 101.1 Determine and Configure hardware.

<p></p>



<strong>lspci</strong>
- we can list all devices connected using pci.
- see information about devices by using option -v like: lspci -v
- list info about a specific hardware using Id like: lspci -s 01:00.1
- to see the kernel module that is being used use -k option


<strong>lsusb</strong>
- list all devices connected using usb ports
- see information about a specific device using -d option
- printing more specific details using -v as same as lspci
- see usb devices hierarchical tree using -t option: lsusb -t


<strong>lsmod</strong>
- list all currently loaded kernel modules
- the output will be in three columns (Module name, amount of ram occupied by module in bytes , depending modules)


<strong>modprobe</strong>
- remove or reload existing modules => modprobe -r module | modprobe module
  

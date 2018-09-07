Welcome to the fedora-provisioning wiki!

Odd issues where OS hangs during the powerdown process.  
This seems to happen most often on Laptops. - Only really tested Dell laptops that have Nvidia GPUs.  


edit `/etc/default/grub`  
add `acpi_rev_override=1` to the `GRUB_CMDLINE_LINUX_DEFAULT` parameters  

update grub:
UEFI: `grub2-mkconfig -o /boot/efi/EFI/fedora/grub.cfg`  
BIOS: `grub2-mkconfig -o /boot/grub2/grub.cfg`

References:  
https://askubuntu.com/questions/951415/ubuntu-16-04-hangs-on-shutdown-restart-dell-xps-15-9560  
https://forums.fedoraforum.org/showthread.php?301299-Howto-Update-Grub-on-EFI-system  
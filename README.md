# Resovling DGX Spark Issues

1. Host cannot connect (and already exists)
    
    This started when the Nvidia Sync could not connect with the host (DGX Spark). It had been working fine and then it said the daemon was not started. I probably did too much but the following is what got me back connected to the host. 

    - For this one I removed the ssh keys from the host and my Mac.
    
    - Then I went to `~/.ssh/authorized_keys` on the host removed the entry their.

    - In the `known_hosts` file and the `known_hosts.old` on both the host and on the Mac, remove what pertains to DGX Spark and your Mac. In other words, 

    - On my Mac, go to `/Users/<username>/Library/Application Support/NVIDIA/Sync/config/ssh_config`
    and remove what you find there.

    - I also uninstalled/reinstalled Nvidia Sync.

    - After you do the reinstall it will require you to add a device to begin once you open Nvidia Sync. Enter the details for the host as before and it should connect.

    - I *also* removed the `.nvwb` folder from my Mac. **Wrong thing to do** because this file pertains to Nvidia Workbench. I had to do a uninstall/reinstall to get that back. **DO NOT REMOVE .nvwb** 

    - this [url](https://forums.developer.nvidia.com/t/dgx-spark-gb10-faq/347344) gave me some clue. 


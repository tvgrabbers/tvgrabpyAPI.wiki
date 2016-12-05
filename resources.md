##What resources does the script use.

To give an idea here some 24 hour graphs from my Mythtv backend. Next to Mythtv it also runs Samba, LDAP, DHCP, DNS, NFS, etc. It is an older ASRock board with a quad-core AMD Athlon II X2 245 (2,9 GHz) and 6 GB memory. I'm using a HD-Homerun quad network tuner. The script is running at 5:50 for 84 channels and 14 days. In both situations you see at 17:00 tv_grap_py_API running a 4 day update for 14 channels in fast modus. The extra load in the evening is MythTV running recordings and possibly me watching them.

First from running the old tv_grab_nl.py version 2.2.20:  

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/cpuold.png)

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/loadold.png)

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/memoryold.png)

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/processesold.png)

And With the new tv_grab_py_API version 1.0.5

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/cpu.png)

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/load.png)

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/memory.png)

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/processes.png)


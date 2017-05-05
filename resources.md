## What resources does the script use.

To give an idea here some 24 hour graphs from my Mythtv backend. Next to Mythtv it also runs Samba, LDAP, DHCP, DNS, NFS, etc. It is an older ASRock board with a dual-core AMD Athlon II X2 245 (2,9 GHz) and 6 GB memory. I'm using a HD-Homerun quad network tuner. The script is running at 5:50 for 84 channels and 14 days. In both situations you see at 17:00 tv_grap_py_API running a 4 day update for 14 channels in fast modus. The extra load in the evening is MythTV running recordings and possibly me watching them. The processor usage is from one of the cores and should be similar on the other three.

First from running the old tv_grab_nl.py version 2.2.20:  

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/cpuold.png)

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/loadold.png)

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/memoryold.png)

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/processesold.png)

```
Fetch statistics for 33443 programms on 84 channels:
 Start time: 2016-12-04 06:00
   End time: 2016-12-04 07:12
   Duration: 1:12:05.449722
  3711 page(s) fetched, of which 257 failed
 10210 cache hits
   552 succesful ttvdb.com lookups
    90    failed ttvdb.com lookups
 Time/fetch: 1.16557524171 seconds

    18 page(s) fetched from theTVDB.com
     0 failure(s) on theTVDB.com

     4   base page(s) fetched from tvgids.nl
  2127 detail page(s) fetched from tvgids.nl
     7 failure(s) on tvgids.nl

   142   base page(s) fetched from tvgids.tv
   412 detail page(s) fetched from tvgids.tv
   255 failure(s) on tvgids.tv

     1   base page(s) fetched from rtl.nl
     0 failure(s) on rtl.nl

     7   base page(s) fetched from npo.nl
     0 failure(s) on npo.nl

   305   base page(s) fetched from horizon.tv
     1 failure(s) on horizon.tv

    16   base page(s) fetched from humo.be
     0 failure(s) on humo.be

     5   base page(s) fetched from vpro.nl
     0 failure(s) on vpro.nl

    72   base page(s) fetched from nieuwsblad.be
     0 failure(s) on nieuwsblad.be

     7   base page(s) fetched from primo.eu
   357 detail page(s) fetched from primo.eu
     0 failure(s) on primo.eu

    15   base page(s) fetched from vrt.be
     1 failure(s) on vrt.be

     0   base page(s) fetched from virtual
     0 failure(s) on virtual

     7   base page(s) fetched from oorboekje.nl
     0 failure(s) on oorboekje.nl
```

And With the new tv_grab_py_API version 1.0.5  

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/cpu.png)

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/load.png)

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/memory.png)

![](https://github.com/tvgrabbers/tvgrabpyAPI/wiki/graphs/processes.png)

```
Verzamel statistieken van 22535 programma's voor 81 zenders:
  Start tijd: 2016-12-05 05:50
   Eind tijd: 2016-12-05 06:48
        Duur: 0:58:30.617885
   970 pagina('s) opgehaald, waarvan 231 faalden
   580 cache vonst(en)
  1398 succesvolle ttvdb.com verwijzingen
   339   misluktte ttvdb.com verwijzingen
 Tijd/pagina: 3.61919369588 seconds

    40 pagina('s) opgehaald van theTVDB.com
    26 mislukking(en) op theTVDB.com

   291  basis pagina('s) opgehaald van tvgids.tv
     0 detail pagina('s) opgehaald van tvgids.tv
   180 mislukking(en) op tvgids.tv

     3  basis pagina('s) opgehaald van tvgids.nl
   295 detail pagina('s) opgehaald van tvgids.nl
     0 mislukking(en) op tvgids.nl

     4  basis pagina('s) opgehaald van primo.eu
   166 detail pagina('s) opgehaald van primo.eu
     0 mislukking(en) op primo.eu

     1  basis pagina('s) opgehaald van rtl.nl
     0 mislukking(en) op rtl.nl

     4  basis pagina('s) opgehaald van npo.nl
     0 mislukking(en) op npo.nl

   135  basis pagina('s) opgehaald van horizon.tv
    51 mislukking(en) op horizon.tv

     8  basis pagina('s) opgehaald van humo.be
     0 mislukking(en) op humo.be

     4  basis pagina('s) opgehaald van vpro.nl
     0 mislukking(en) op vpro.nl

    25  basis pagina('s) opgehaald van nieuwsblad.be
     0 mislukking(en) op nieuwsblad.be

    29  basis pagina('s) opgehaald van vrt.be
     0 mislukking(en) op vrt.be

     3  basis pagina('s) opgehaald van oorboekje.nl
     0 mislukking(en) op oorboekje.nl
```

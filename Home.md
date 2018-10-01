# Installeren
**Je hebt deze programma's nodig:**
* [FileZilla client](https://filezilla-project.org/)
* [MobaXterm](https://mobaxterm.mobatek.net/download.html)

Aanrader:
* [Atom](https://atom.io)

of voor slechte PCs:
* [Notepad++](https://notepad-plus-plus.org/)


## Eerste keer opstarten
**SSH-client (hiermee typ je commando's in de linux server):**
1. Start MobaXterm
2. _Start a new remote session (ctrl+shift+N)_
3. Kies SSH
4. Remote host: `lilo.science.ru.nl`, Specify username: `lplas`, Port `22`
5. Enter
6. Nu wordt je science-wachtwoord gevraagd, type deze in en zeg dat Moba hem moet onthouden

Voila! Je kan in deze terminal linux-commands typen. Ook kan je programma's met een GUI opstarten, zoals `gedit`. Deze hebben alleen een kleine vertraging dus dat is niet fijn om in te programmeren.

Sluit je SSH-sessie af met het linux-commando `exit`.

Je wilt nu graag je .py-bestanden schrijven op een andere computer, en niet in de terminal. Hiervoor is het handig om te verbinden met de netwerkschijf van de science-account. De inhoud van de schijf is precies je `/home/lplas/` directory op linux.

**Netwerkschijf (Windows) (Optie 1)**
Volg [deze instructies](http://wiki.science.ru.nl/cncz/Netwerkschijf?setlang=en) om een map in Windows te krijgen die automatisch synct met je netwerkschijf. Dit werkt bij mij niet altijd.

**Netwerkschijf (Windows) (Optie 2)**
Dit is minder fijn dan optie 1, je moet namelijk op een knop drukken om je bestanden te syncen. 

1. Open FileZilla
2. File > Site Manager
3. New Site
4. Rename (en noem hem `science`)
5. Bij General: Host: `lilo.science.ru.nl`, Port: (leeg), Protocol: `SFTP - SSH File Transfer Protocol`, Logon Type: `Normal`, User: `lplas`, Password: (je science wachtwoord)
6. Connect

Je krijgt nu boven een log, onder een statusschermpje, en in het midden een 2x2 raster. De linker twee zijn jouw computer, de rechter twee zijn de science server. Boven selecteer je een map, onder zie je de inhoud van de geselecteerde map. Als je een bestand wilt overzetten, ga in je in beide kanten naar de goede map (bron- en bestemmingsmap), en dubbelklik je het over te zetten bestand. Overschrijven is meestal prima.

**Netwerkschijf (Linux)**
Volg [deze instructies](http://wiki.science.ru.nl/cncz/Netwerkschijf?setlang=en) om een map in Windows te krijgen die automatisch synct met je netwerkschijf.


## Tweede keer opstarten

**SSH-client (hiermee typ je commando's in de linux server):**
1. Start MobaXterm
2. Sessions > User Sessions > lilo.science.ru.nl (lplas)

**Netwerkschijf (Windows) (Optie 1)**
Misschien moet je dit opnieuw doen.

**Netwerkschijf (Windows) (Optie 2)**
1. Open FileZilla
2. File > Site Manager
3. Dubbleklik `science`.

# In python werken
Op de science server heb ik twee _virtual environments_ gezet, eentje voor python 2.7 en eentje voor 3.5. Deze zitten in de mappen `/home/lplas/py2` en `/home/lplas/py3`. 
In de Python2-environment in geinstalleerd:
* numpy
* scipy
* sparsesvd
* dissect

In de Python3-environment in geinstalleerd:
* numpy
* scipy
* tensorflow (zonder GPU, de science-server heeft wel 40 cores (een normale PC 4) dus misschien valt de traagheid mee)
* polyglot
* reach

Je moet dus, voordat je een `python` commando runt, kiezen welke versie, en dus welke packages, je wilt gebruiken. 

Stel dat je kiest voor python2. Doe dan het commando
```
source /home/lplas/py2/bin/activate
```
met `py3` in plaats van `py2` als je dat wilt. Als het goed is begint je prompt nu niet met `lplas@lilo5:~$` maar met `(py2) lplas@lilo5:~$`. Je zit nu in een omgeving die het commando `python` verbindt met de goede versie (in dit geval 2.7) die ook toegang heeft tot alle packages.

Als je klaar bent, of wilt switchen naar python 3, doe dan:
```
deactivate
```

Ik raad aan (als je niet op de harde schijf werkt) om al je python-bestanden op te slaan in `/home/lplas/py2/projectjes/`, of `/home/lplas/py3/projectjes/`, afhankelijk van de versie de je nodig hebt voor dat bestand. 

Het python3-programma `/home/lplas/py3/projectjes/programma.py` start je dus met:
```
source /home/lplas/py3/bin/activate
cd /home/lplas/py3/projectjes
python programma.py
```

Ik raad aan om vanaf een Windows-computer met Atom het bestand programma.py verder aan te passen.

# Grote bestanden
Om op een externe harde schijf te werken moet je fysiek op de universiteit zijn. Sluit de harde schijf aan op een linux-computer, en kijk met de file explorer waar de map zich bevindt (waarschijnlijk iets als `/media/lplas/******/`). [Of doe dit. ](https://askubuntu.com/questions/285539/detect-and-mount-devices)Je kan ook overwegen om [extra schijfruimte te huren](http://wiki.science.ru.nl/cncz/Diskruimte#.5BNetwerk_schijven.5D.5BNetwork_shares.5D) bij CNCZ. 
Een derde optie is om grote bestanden op de [temp drive](http://wiki.science.ru.nl/cncz/Diskruimte#.5BTijdelijke_gedeelde_schijfruimte.5D.5BTemporary_shared_diskspace.5D) van de RU te zetten. Deze netwerkschijf is praktisch onbeperkt groot, maar heeft geen backup, en alle bestanden van 21 dagen oud worden verwijderd. 

# Programma op achtergrond runnen
Stel je wilt het script `hello.py` op de achtergrond laten lopen, en ondertussen iets anders doen, of zelfs de terminal sluiten of de SSH connectie verbreken.
Hiervoor gebruik je `tmux`. Dit is een programma dat altijd aan staat, en zelf verschillende terminals bevat. Je kan dus in een van die terminals je programma opstarten, en daarna staat je eigen terminal hier los van.

Om vanuit een normale terminal naar je bestaande tmux-terminal (sessie) te gaan, typ:

```
tmux attach
```

als er nog geen bestaande sessie is moet je een nieuwe aanmaken. Dit kan met:
```
tmux attach
```

Om uit de sessie te gaan zonder deze af te sluiten (terwijl een script aan het runnen is, bijvoorbeeld) doe je eerst Ctrl+B en daarna D (van detach). Je kan nu de terminal sluiten, en later met `tmux attach` terug komen.
Om een sessie af te sluiten doe je eerst Ctrl+B en daarna X (van ?). Typ nu 'y' en dan ENTER. 

Je kan met tmux ook meerdere sessies tegelijkertijd open hebben, kijk hiervoor naar de [cheat sheet](https://tmuxcheatsheet.com/).

Verder kan je de output van een command (bijvoorbeeld dat van `python hello.py`) opslaan in een tekstbestand:
```
python hello.py > tekstje.txt
```

Er is een kleine kans dat de tmux-sessie wordt afgesloten voordat je de volgende ochtend de output terug hebt kunnen lezen; dan is dit dus handig.

Let op! Als je de computer afsluit wordt tmux natuurlijk ook afgesloten. Het is dus de bedoeling dat je dit gebruikt op `lilo`, niet op de beheerde linux-computers. Je kan vanuit de terminal van de beheerde linux-computers op `lilo` komen met het commando:
```
ssh plas@lilo.science.ru.nl
```
en daarna dus `tmux attach`.

Succes!
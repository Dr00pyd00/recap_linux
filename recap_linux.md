
# Linux Notes 


### `find` 

 find <path ou chercher> <flags>  

- `-name` : nom a chercher ( -iname caseinsensitive )
- `-type` : f=file, d=directory, l=link, etc 
- `-perm` : persmission genre -4000 : au minimum ces bits 
- `-user` : par user 
- `-size` : - ou + ou rien pour exact. avec lettres: c=bytes / k=ko / M=mo / G /giga/ b=block=512octets
- `-path` : motfi de chemin : -path "*/logs/*" 
- `-empty` : cherche fichiers vides 
- `-mtime` : modification en jours 
- `-mmin` : modification en minutes   [ find ~/ -type f -mtime -1 : modifier ya moins de 24h ]
- `-uid -group -gid` : identifiant user, groupe proprio , identifiant group
- `-maxdepth` : profondeur max 
- `-prune` : exclure un repertoire 

- `-exec <cmd> {}` : execute la commande sur tout les resultats 

---
### `du` 

disk usage.

- `-h` : human readable 

>checker tailles dans un dossier trier par taille:  du -h --max-depth=1 ~/ | sort -hr  

>combien un dossier occupe: du -sh ~/dossier

>combien d'espace reste il sur le disk: df -h /
---
### `umask` 

set les permisions de base vanilla.  
>tres safe: umask 027 -> empeche tout 'autres' 
---
### `ps` 

>echo $$ : affiche PID
>echo $PPID : affiche PPID 

- `ps -ef` : Every Processus / Full Format 
- `ps aux` : a=all / u=afficher users / x=inclus process sans terminal 
- `ps -o pid,ppid,cmd,stat` : o=output -> on choisi les colonnes 
- `ps -p <PID> -f` : selectionner un PID et full afficher 
- `-o etime` : elapse temps depuis lequel le process tourne

- ` --sort=%cpu` : exemple de trie
   
- `pgrep cron` : rechercher process par nom : donne son PID 
- `pkill <name>` : signal par nom 

- `pgrep -af <nom du programme>` : -a=all / -f=full cherche de maniere plus large le nom complet 

---
### trie 

-`cut -d: -fN` : d=delimiter / f=partie que l'on garde 
-`sort -r -n ` : r=reverse / n=number (prend en compte les chiffres humain) 
- `uniq -c` : si deux lignes identique se suivent les fusionnent ( sort avant ) / c=count afficher 


### `top` 

Visualtion des processus.   
#### RACCOURCIS 
- `h` : affiche aide 
- `q` : quitter 
- `P` : trie consommation de CPU 
- `M` : trie consommation de RAM 
- `T` : trie par temps CPU cumule 
- `1` : afficher chaque CPU 
- `c` : afficher la commande (la colonne COMMAND) complete 
- `u` : filter par user 
- `k` : sig pour un process
- `d` : change le delay de refresh
- `o` : mettre un filtre  ex: COMMAND=sleep
- `i` : retire un prefiltre -> enleve de la liste si %CPU=0 


#### ETATS: 
- `R` : running 
- `S` : sleeping 
- `D` : sleep ininterrompable 
- `T` : stopped 
- `Z` : zombie 

#### COLONNES 
- `PR` : priorite 
- `NI` : nice -> valeur de prio ajustable 
- `VIRT` : memoire virtuelle 
- `RES` : memoire physique utiliser 
- `SHR` : memoire partagee 
- `S` : State 
- `TIME+` : temps CPU cumule 

RES = resident (résidente) : la mémoire réellement occupée en RAM. C'est le vrai chiffre de consommation. Ici, 86184 Kio ≈ 84 Mo.
VIRT = virtual (virtuelle) : la mémoire que le processus a réservée, mais qu'il n'utilise pas forcément. dockerd a réservé 2,8 Go, mais n'en occupe vraiment que 84 Mo. C'est comme réserver 20 tables au restaurant et n'en occuper qu'une.
SHR = shared (partagée) : la partie de RES partagée avec d'autres processus, surtout les bibliothèques .so, chargées une seule fois en RAM pour tout le monde.

--- 

# Recap Claude du resume top 

    On reprend tout, ligne par ligne, élément par élément, avec **ta** sortie.

## Ligne 1 : l'état général

```
top - 13:07:07 up 2 days, 6:10,  1 user,  load average: 1.00, 0.90, 0.51
```

| Élément | Sens |
|---|---|
| `13:07:07` | l'heure actuelle |
| `up 2 days, 6:10` | *up* (allumée) : la machine tourne depuis **2 jours et 6 h 10** |
| `1 user` | 1 utilisateur connecté (toi) |
| `load average: 1.00` | la **charge** (la file à la caisse) en moyenne sur **la dernière minute** : en moyenne 1 processus voulait le processeur |
| `0.90` | la même chose sur **les 5 dernières minutes** |
| `0.51` | la même chose sur **les 15 dernières minutes** |

Lecture : la charge **monte** (0.51 → 0.90 → 1.00), donc il s'est passé quelque chose récemment. Et 1 sur 16 cœurs, c'est faible.

## Ligne 2 : les processus

```
Tasks: 63 total, 2 running, 61 sleeping, 0 stopped, 0 zombie
```

| Élément | Sens |
|---|---|
| `63 total` | 63 processus en tout |
| `2 running` | 2 en **`R`** : ils calculent ou veulent calculer. Ici, `yes` et `top` lui-même |
| `61 sleeping` | 61 en **`S`** : ils dorment en attendant quelque chose |
| `0 stopped` | 0 en **`T`** : en pause (Ctrl+Z, SIGSTOP) |
| `0 zombie` | 0 zombie : un processus **mort**, mais dont le parent n'a pas encore « récupéré » la fin. Quelques-uns, ce n'est pas grave ; beaucoup, c'est le signe d'un programme mal écrit |

## Ligne 3 : comment le processeur occupe son temps

```
%Cpu(s): 0.1 us, 6.2 sy, 0.0 ni, 93.7 id, 0.0 wa, 0.0 hi, 0.0 si, 0.0 st
```
C'est **la moyenne sur les 16 cœurs**. Le total fait 100 %.

| Élément | Anglais → français | Sens | Chez toi |
|---|---|---|---|
| `us` | *user* → utilisateur | le temps passé à exécuter **le code des programmes** | 0.1 % |
| `sy` | *system* → système | le temps passé **dans le noyau** (appels système) | **6.2 %** : `yes` qui écrit dans `/dev/null` |
| `ni` | *nice* → gentil | des programmes lancés avec une **priorité réduite** (ils laissent passer les autres) | 0 |
| `id` | *idle* → inactif | le temps passé **à ne rien faire** | **93.7 %** |
| `wa` | *I/O wait* → attente des entrées/sorties | **rien à faire, parce que des programmes attendent le disque** | 0 → le disque va bien |
| `hi` | *hardware interrupts* → interruptions matérielles | le temps passé à répondre au **matériel** (carte réseau, clavier...) | 0 |
| `si` | *software interrupts* → interruptions logicielles | du travail du noyau déclenché par ces interruptions (souvent le réseau) | 0 |
| `st` | *steal* → volé | dans une **machine virtuelle** : le temps « volé » par la machine hôte. Ton WSL est une VM, donc ce chiffre pourrait bouger si Windows était très occupé | 0 |

Au quotidien, seuls **`us`, `sy`, `id` et `wa`** comptent. Les autres, tu peux les ignorer.

## Ligne 4 : la RAM

```
MiB Mem : 15844.1 total, 12215.4 free, 3141.2 used, 717.5 buff/cache
```
Tous les nombres sont en **MiB** (*mebibyte*, mébioctet) ≈ en Mo.

| Élément | Sens |
|---|---|
| `15844.1 total` | toute la RAM : environ **15,5 Go** |
| `12215.4 free` | *free* (libre) : la RAM qui ne contient **rien du tout** |
| `3141.2 used` | *used* (utilisée) : la RAM **occupée par les programmes**. Dont les 2 Go de ton Python |
| `717.5 buff/cache` | *buffers / cache* (tampons / cache) : de la RAM où le noyau garde **les fichiers lus récemment**, pour les relire plus vite. Il la **rend** dès qu'un programme en a besoin |

## Ligne 5 : le swap... et la RAM disponible

```
MiB Swap: 4096.0 total, 4096.0 free, 0.0 used.  12702.9 avail Mem
```

| Élément | Sens |
|---|---|
| `4096.0 total` | la zone de **swap** sur le disque : 4 Go. C'est le **débordement de la RAM**, pas une sauvegarde |
| `4096.0 free` | la partie du swap inutilisée : tout |
| `0.0 used` | rien n'a débordé. C'est parfait |
| **`12702.9 avail Mem`** | ⚠️ **ceci parle de la RAM**, pas du swap. C'est rangé ici faute de place. *available memory* (mémoire disponible) : ce qu'un nouveau programme peut obtenir = le libre **+** le cache récupérable. **C'est LE chiffre de la mémoire.** |

## En une phrase

La machine tourne depuis 2 jours, **un cœur sur 16 est occupé** (par `yes`), le **disque va bien** (`wa` = 0), et **2 Go de RAM sont pris en plus** (par Python), mais il en reste plus de 12 Go disponibles.

Dis-moi quelle ligne reste floue, et on la reprend.



--- 
# recap lsof Claude 

# Récap `lsof`

**`lsof`** = *list open files* (lister les fichiers ouverts). Il affiche les **FD** des processus : tout ce qu'ils ont ouvert. Et comme tout est fichier, ça inclut les fichiers, les dossiers, le terminal, les pipes et les sockets réseau.

## Les commandes

| Commande | Anglais → français | Question à laquelle elle répond |
|---|---|---|
| `lsof -p PID` | *process id* → identifiant de processus | qu'est-ce que **ce processus** a ouvert ? |
| `lsof /chemin/fichier` | — | **qui** a ouvert ce fichier ? |
| `lsof -i :PORT` | *internet* → internet | qui utilise **ce port réseau** ? |
| `lsof -u nom` | *user* → utilisateur | qu'est-ce que **cet utilisateur** a ouvert ? |
| `lsof +L1` | *link count less than 1* → moins d'un lien | quels fichiers sont **supprimés mais encore ouverts** ? |
| `lsof` (seul) | — | tout, pour tous : des dizaines de milliers de lignes, à éviter |

**`sudo`** est nécessaire pour voir les processus des **autres** comptes (root, postgres, redis...). Sans lui, un résultat vide peut juste vouloir dire « rien que tu as le droit de voir ».

## Lire une ligne : seulement 3 colonnes comptent

| Colonne | Sens |
|---|---|
| `COMMAND`, `PID`, `USER` | quel processus, sous quel compte |
| **`FD`** | **quel ticket**, et comment il est ouvert |
| **`TYPE`** | **quel genre** de chose est ouverte |
| `DEVICE`, `SIZE/OFF`, `NODE` | détails techniques, à ignorer (sauf `SIZE/OFF` pour la taille d'un fichier) |
| **`NAME`** | **ce qui est ouvert** : chemin, port... |

## La colonne FD

| Valeur | Anglais → français | Sens |
|---|---|---|
| `0`, `1`, `2`, `3`... | — | le numéro du FD |
| `r` | *read* → lecture | ouvert en lecture |
| `w` | *write* → écriture | ouvert en écriture |
| `u` | *update* → mise à jour | lecture **et** écriture |
| `cwd` | *current working directory* → dossier courant | là où le processus a été lancé (**hérité du shell**, pas le dossier du binaire) |
| `rtd` | *root directory* → dossier racine | presque toujours `/` |
| `txt` | *text* (le code du programme) | **le programme** qui s'exécute |
| `mem` | *memory* → mémoire | une **bibliothèque** `.so` chargée |

## La colonne TYPE

| Valeur | Anglais → français | Sens |
|---|---|---|
| `REG` | *regular* → normal | un fichier normal |
| `DIR` | *directory* → dossier | un dossier |
| `CHR` | *character device* → périphérique caractère | le terminal, `/dev/null`... |
| `FIFO` | *first in, first out* → premier entré, premier sorti | un **pipe** |
| `unix` | — | une **socket locale** (un fichier socket, comme `/run/docker.sock`) |
| `IPv4` / `IPv6` | *Internet Protocol* version 4 / 6 | une **socket réseau** |

## Les pièges à retenir

- **Pas de `sudo`** → les processus des autres comptes sont invisibles.
- **`lsof` montre l'instant présent** : un programme qui ouvre, écrit, puis referme son fichier (comme Redis avec son log) peut ne pas apparaître.
- **`(deleted)`** → le nom a été supprimé, mais le fichier existe encore tant qu'un processus le tient ouvert. La place disque n'est **pas** libérée : c'est la panne du « disque plein fantôme ».
- **`SIZE/OFF` à 0** alors qu'on a écrit → le programme garde peut-être le texte dans son **tampon** (`printf`, Python) : il faut un `fflush` ou un `flush()`.

## Les outils voisins

| Outil | Anglais → français | Usage |
|---|---|---|
| `ls -l /proc/PID/fd` | *file descriptors* → descripteurs de fichiers | la même liste, brute, directement depuis le noyau |
| `cp /proc/PID/fd/N fichier` | — | **récupérer** un fichier supprimé encore ouvert |
| `fuser -v fichier` | *file user* → utilisateur d'un fichier / *verbose* → bavard | qui utilise ce fichier, en version courte |
| `ss -tlnp` | *socket statistics* → statistiques des sockets | pour les ports : souvent plus rapide que `lsof -i` |

Si tu veux garder ce récap à portée de main, je peux en faire un doc.

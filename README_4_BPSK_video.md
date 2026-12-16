# 4 - Transmission/réception de vidéo en BPSK (USRP)

## Objectif
Transmettre un **fichier vidéo MP4** entre deux USRP B210 en **BPSK différentiel**, avec trame (préambule, en-tête, charge utile, postambule) et vérification **CRC32**, puis reconstruire la vidéo reçue.

## Fichiers
| Fichier | Rôle |
|---|---|
| `bpsk_video_transmitter.grc` | Émetteur (USRP B210 `3245CE9`) |
| `BPSK_video_receiver.grc` | Récepteur (USRP B210 `3245CE2`) |

> Le fichier émetteur contient aussi une chaîne de réception de test sur la même USRP. Pour une liaison entre deux machines, utiliser la partie TX côté émetteur et `BPSK_video_receiver.grc` côté récepteur.

## Chaîne d'émission
```
Fichier MP4 ► Stream to Tagged Stream (1024 octets) ► CRC32
   ► En-tête (Protocol Formatter) ► Mux [préambule | en-tête | données | postambule]
   ► Modulateur BPSK différentiel (4 éch./symbole, roll-off 0.35)
   ► ×0.5 ► USRP Sink
```
- Préambule et postambule : 2000 octets chacun (motif `0xC0 0xAF`).

## Chaîne de réception
```
USRP Source ► Filtre RRC ► Symbol Sync ► Costas Loop ► Décodeur de constellation
   ► Décodeur différentiel ► Correlate Access Code ► Repack bits ► CRC32 (check)
   ► Fichier MP4 reçu
```

## Paramètres
| Paramètre | Valeur |
|---|---|
| Fréquence | 2.462 GHz |
| Fréquence d'échantillonnage | 1 MS/s |
| Échantillons par symbole | 4 |
| Modulation | BPSK différentiel |
| Charge utile | 1024 octets/paquet |
| Gain RX | liste déroulante (12.5 à 49.6 dB, défaut 49.6) |
| Gain TX | curseur 0.3 à 1.0 (normalisé, défaut 0.5) |

## Utilisation
1. Modifier les chemins des fichiers :
   - émetteur : File Source (vidéo à envoyer) ;
   - récepteur : File Sink (`videousrpoutputvideo.mp4`).
2. Vérifier les numéros de série des USRP (`uhd_find_devices`) et les adapter dans les blocs UHD.
3. **Lancer d'abord le récepteur**, puis l'émetteur.
4. À la fin de la transmission, arrêter le récepteur et ouvrir le fichier MP4 reçu.
5. Observer les constellations (*Recovered Symbols*) : deux points nets (-1 et +1) indiquent une bonne synchronisation.

## Remarques
- Les paquets avec un CRC faux sont rejetés : un MP4 incomplet signifie des pertes (augmenter le gain, rapprocher les antennes).
- Faible puissance uniquement, antennes proches ou atténuateur.

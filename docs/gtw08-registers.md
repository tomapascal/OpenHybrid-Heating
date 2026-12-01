# GTW-08 register inventory

Extracted from the reference ESPHome configuration. Decimal holding-register addresses, slave 100, 9600 8N1. This is a configuration inventory, not a claim that every register responds. Diagnostic entries may be unsupported. Number and switch entries can write; do not use them without installation-specific validation. Manufacturer mapping and firmware version remain authoritative.

| Address | Entity | ESPHome section | Decode type | Unit | Mask | Notes |
|---:|---|---|---|---|---|---|
| 11 | DIAG 11 GTW-08 type d'appareil (brut) | sensor | U_WORD |  |  | DeviceInformationGtw08, UINT16 |
| 12 | DIAG 12 GTW-08 AP059 mapping alternatif (brut) | sensor | U_WORD |  |  | UINT8, v1.02 |
| 128 | GTW-08 Nombre de cartes | sensor | U_WORD |  |  |  |
| 129 | DIAG 129 Carte 1 type (brut) | sensor | U_WORD |  |  | 0xZZYY |
| 130 | DIAG 130 Carte 1 version logicielle (brut) | sensor | U_WORD |  |  | 0x2001 = SW02.01 |
| 131 | DIAG 131 Carte 1 version table de parametres (brut) | sensor | U_WORD |  |  |  |
| 132 | DIAG 132 Carte 1 version materielle (brut) | sensor | U_WORD |  |  |  |
| 135 | DIAG 135 Carte 2 type (brut) | sensor | U_WORD |  |  |  |
| 136 | DIAG 136 Carte 2 version logicielle (brut) | sensor | U_WORD |  |  |  |
| 141 | DIAG 141 Carte 3 type (brut) | sensor | U_WORD |  |  |  |
| 142 | DIAG 142 Carte 3 version logicielle (brut) | sensor | U_WORD |  |  |  |
| 147 | DIAG 147 Carte 4 type (brut) | sensor | U_WORD |  |  |  |
| 148 | DIAG 148 Carte 4 version logicielle (brut) | sensor | U_WORD |  |  |  |
| 189 | GTW-08 Nombre de zones | sensor | U_WORD |  |  |  |
| 200 | GTW-08 Reset decouverte (ecrire 90) | number | U_WORD |  |  |  |
| 272 | Puissance relative | sensor | U_WORD | % |  | Actual power output — UINT8, % |
| 273 | PAC Depart appareil (alt) | sensor | S_WORD | °C |  | Appliance Flow Temperature - INT16 0,01 C |
| 274 | PAC Retour appareil (alt) | sensor | S_WORD | °C |  | Appliance Return Temperature - INT16 0,01 C |
| 275 | DIAG 275 Statut bits demande (brut) | sensor | U_WORD |  |  | MainControlMonitoring, UINT8 bits |
| 276 | DIAG 276 Statut special bits (brut) | sensor | U_WORD |  |  | UINT8 bits |
| 277 | Code erreur PAC | sensor | U_WORD |  |  | 65535 = pas d'erreur |
| 278 | DIAG 278 Priorite erreur (brut) | sensor | U_WORD |  |  | ENUM8, 255 = aucune |
| 279 | DIAG 279 Statut appareil 1 bits (brut) | sensor | U_WORD |  |  | b1 PAC, b2 appoint 1, b3 appoint 2 |
| 279 | PAC Compresseur actif (279) | binary_sensor |  |  | 0x02 | Appliance status 1, bit 1 |
| 279 | PAC Appoint 1 declare (279 bit 2) | binary_sensor |  |  | 0x04 |  |
| 279 | PAC Appoint 2 declare (279 bit 3) | binary_sensor |  |  | 0x08 |  |
| 280 | DIAG 280 Statut appareil 2 bits (brut) | sensor | U_WORD |  |  |  |
| 280 | PAC Circulateur actif (280) | binary_sensor |  |  | 0x01 | Appliance status 2, bit 0 |
| 280 | PAC Chauffage actif (280) | binary_sensor |  |  | 0x20 | Appliance status 2, bit 5 |
| 384 | Température extérieure PAC | sensor | S_WORD | °C |  | AM027 — INT16, 0,01 °C |
| 385 | Mode saisonnier | text_sensor |  |  |  | AM091 — ENUM8 |
| 386 | PAC T ext limite haute chauffage (AP073) | sensor | U_WORD | °C |  | AP073 — UINT16, 0,01 °C (30,5 = desactive) |
| 390 | PAC Code alarme | sensor | S_WORD |  |  | INT16 — code d'alarme si condition d'alarme |
| 400 | Température départ | sensor | S_WORD | °C |  | AM016 — INT16, 0,01 °C |
| 401 | DIAG 401 Retour AM018 (brut) | sensor | U_WORD |  |  | INT16 0,01 C |
| 403 | PAC Depart cote PAC | sensor | S_WORD | °C |  | HM001 - INT16, 0,01 C |
| 404 | PAC Retour cote PAC | sensor | S_WORD | °C |  | HM002 - INT16, 0,01 C |
| 406 | Consigne départ chauffage | sensor | U_WORD | °C |  | PM002 — UINT16, 0,01 °C |
| 409 | Pression circuit | sensor | U_WORD | bar |  | AM019 — UINT8, 0,1 bar |
| 410 | PAC Debit circuit | sensor | U_WORD | L/min |  | AM056 — UINT16, 0,01 l/min |
| 411 | PAC Statut appareil | sensor | U_WORD |  |  | AM012 — ENUM8 |
| 412 | PAC Sous-statut appareil | sensor | U_WORD |  |  | AM014 — ENUM8 |
| 413 | DIAG 413 Puissance relative produite AM024 (brut) | sensor | U_WORD |  |  | UINT16 0,0001 |
| 418 | PAC Type de demande interne | sensor | U_WORD |  |  | 0 aucune, 7 chauffage, 8 rafraichissement |
| 419 | Démarrages compresseur | sensor | U_DWORD |  |  | PC002 — UINT32 |
| 421 | Heures de fonctionnement | sensor | U_DWORD | h |  | PC003 — UINT32, heures |
| 423 | DIAG 423 Appoint 1 demarrages AC030 (brut) | sensor | U_DWORD |  |  | UINT32 |
| 425 | DIAG 425 Appoint 1 heures AC028 (brut) | sensor | U_DWORD |  |  | UINT32 |
| 427 | DIAG 427 Appoint 2 demarrages AC031 (brut) | sensor | U_DWORD |  |  | UINT32 |
| 429 | DIAG 429 Appoint 2 heures AC029 (brut) | sensor | U_DWORD |  |  | UINT32 |
| 431 | PAC Heures sous tension (AC001) | sensor | U_DWORD | h |  | AC001 - UINT32, heures |
| 433 | Énergie consommée chauffage | sensor | U_DWORD | kWh |  | AC005 - UINT32, kWh |
| 435 | Énergie consommée ECS | sensor | U_DWORD | kWh |  | AC006 — UINT32, kWh |
| 439 | DIAG 439 Energie consommee annee (brut) | sensor | U_DWORD |  |  | UINT32 kWh, v1.02 |
| 441 | DIAG 441 Energie consommee appoint AC018 (brut) | sensor | U_DWORD |  |  | UINT32 kWh, v1.02 |
| 443 | DIAG 443 Energie delivree annee (brut) | sensor | U_DWORD |  |  | UINT32 kWh, v1.02 |
| 445 | Énergie produite chauffage | sensor | U_DWORD | kWh |  | AC008 — UINT32, kWh |
| 447 | Énergie produite ECS | sensor | U_DWORD | kWh |  | AC009 — UINT32, kWh |
| 451 | DIAG 451 Energie delivree appoint AC019 (brut) | sensor | U_DWORD |  |  | UINT32 kWh, v1.02 |
| 456 | DIAG 456 Courant unite exterieure HM062 (brut) | sensor | U_WORD |  |  | UINT16 0,1 A, v1.02 |
| 457 | DIAG 457 Mode unite exterieure (brut) | sensor | U_WORD |  |  | UINT16, v1.02 |
| 458 | PAC Consigne depart systeme (HM003) | sensor | U_WORD | °C |  | HM003 - UINT16, 0,01 C |
| 459 | PAC Vitesse circulateur (AM010) | sensor | U_WORD | % |  | AM010 - UINT16, 0,001 (1000 = 100 %) |
| 460 | DIAG 460 Puissance AM047 (brut) | sensor | U_DWORD |  |  | UINT32 0,01 kW, v1.02 |
| 462 | PAC COP natif (HM031) | sensor | U_WORD |  |  |  |
| 462 | DIAG 462 COP instantane HM031 (brut) | sensor | U_WORD |  |  | Boiler(Appliance), UINT16 0,001, v1.03 |
| 463 | DIAG 463 Seuil COP HM032 (brut) | sensor | U_WORD |  |  | UINT16 0,001, v1.03 |
| 464 | PAC Mode hybride (HP061) | text_sensor |  |  |  | HP061 — ENUM8 |
| 472 | Seuil COP autorisation PAC | number | U_WORD |  |  | HP054 — UINT16, 0,01, R/W |
| 476 | PAC Fonction entree blocage 1 (AP001) | text_sensor |  |  |  | AP001 — ENUM8, R/W (lu seulement ici) |
| 481 | Dégivrage en cours | binary_sensor |  |  |  | HM009 — 0: Non, 1: Oui |
| 482 | PAC Type d'appoint (HP029) | text_sensor |  |  |  | HP029 — ENUM8, R/W (lu seulement ici) |
| 487 | PAC T ext blocage appoint (HP000) | sensor | S_WORD | °C |  | HP000 — INT16, 0,01 °C |
| 488 | PAC Delai demarrage appoint (HP030) | sensor | U_WORD | min |  | HP030 — UINT16, minutes |
| 489 | PAC T ext mini arret PAC (HP051) | sensor | S_WORD | °C |  | HP051 — INT16, 0,01 °C |
| 493 | PAC Demarrages circulateur (AC027) | sensor | U_DWORD |  |  | AC027 - UINT32 |
| 500 | PAC Autorisation chauffage (lecture) | sensor | U_WORD |  |  | AP016 - 0:Non 1:Oui  (R/W) |
| 500 | PAC Autorisation chauffage | switch |  |  | 1 |  |
| 640 | PAC Type zone 1 | sensor | U_WORD |  |  |  |
| 649 | PAC Mode zone (CP320) | sensor | U_WORD |  |  | 0:Planification 1:Manuel 2:Antigel  (R/W) |
| 649 | PAC Mode zone 1 consigne | number | U_WORD |  |  | CP320 - 0:Planif 1:Manuel 2:Antigel (R/W) |
| 1100 | PAC Zone 1 Temperature depart (CM040) | sensor | S_WORD | °C |  |  |
| 1101 | PAC Zone 1 Consigne depart (CM070) | sensor | U_WORD | °C |  |  |
| 1102 | PAC Zone 1 Consigne ambiance (CM190) | sensor | S_WORD | °C |  |  |
| 1103 | PAC Zone 1 Temperature exterieure (CM210) | sensor | S_WORD | °C |  |  |
| 1104 | PAC Zone 1 Temperature ambiance (CM030) | sensor | S_WORD | °C |  |  |
| 1105 | PAC Zone 1 Temperature ambiance fine (CM260) | sensor | S_WORD | °C |  |  |
| 1108 | PAC Mode courant zone | sensor | U_WORD |  |  | 0:Planif 1:Manuel 2:Antigel 3:Temporaire 4:Vacances |
| 1109 | PAC Fonction courante zone | sensor | U_WORD |  |  | 0:Standby 1:Chauffage 2:Rafraichissement |
| 1152 | PAC Type zone 2 | sensor | U_WORD |  |  |  |
| 1664 | PAC Type zone 3 | sensor | U_WORD |  |  |  |
| 2176 | PAC Type zone 4 | sensor | U_WORD |  |  |  |
| 7153 | PAC Sonde exterieure raccordee | sensor | U_WORD |  |  | NM026 - registre CASCADE uniquement : |
| 9200 | DIAG 9200 Bloc hybride depart AM016 (brut) | sensor | U_WORD |  |  | Hybrid, INT16 0,01 C, v1.02 : test de reponse du bloc |
| 9221 | DIAG 9221 Bloc hybride HP061 (brut) | sensor | U_WORD |  |  | ENUM8, v1.02 |
| 9230 | DIAG 9230 COP instantane HM031 (brut) | sensor | U_WORD |  |  | Hybrid, UINT16 0,001, v1.02 |
| 9231 | DIAG 9231 Seuil COP HM032 (brut) | sensor | U_WORD |  |  | UINT16 0,001, v1.02 |
| 21020 | PAC Repli - mode demande (21020) | number | U_WORD |  |  |  |
| 21021 | PAC Repli - strategie (21021) | number | U_WORD |  |  |  |
| 21022 | PAC Repli - duree maintien min (21022) | number | U_WORD |  |  |  |
| 21024 | PAC Repli - consigne temperature C (21024) | number | S_WORD |  |  |  |
| 21025 | PAC Repli - type demande (21025) | number | U_WORD |  |  |  |

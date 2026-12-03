# NF1AA3 – Activitat Cracking de contrasenyes

**Alumne:** Biel Clave Navarro  
**Mòdul:** Seguretat Informàtica

## 1. Introducció

En aquesta pràctica analitzarem la seguretat de les contrasenyes d'un sistema Linux mitjançant Kali Linux i les eines John the Ripper i Johnny.

L'objectiu és comprovar la resistència de les contrasenyes i conèixer diferents mètodes d'auditoria.

## 2. Accés a Ubuntu Server

Iniciem la màquina Ubuntu Server i accedim al menú GRUB per comprovar les opcions d'arrencada.

**[CAPTURA 1 – Menú GRUB]**

**[CAPTURA 2 – Configuració d'arrencada]**

**[CAPTURA 3 – Ubuntu Server iniciat]**

## 3. Preparació de Kali Linux

Instal·lem les eines necessàries per a la pràctica:

```bash
sudo apt install john johnny
```

Comprovem la IP de Kali:

```bash
ip a
```

**[CAPTURA 4 – Instal·lació de John i Johnny]**

**[CAPTURA 5 – IP de Kali Linux]**

## 4. Preparació dels fitxers

En aquesta part treballem amb els dos fitxers principals de comptes de Linux:

- `/etc/passwd`
- `/etc/shadow`

**[CAPTURA 6 – Preparació dels fitxers]**

## 5. Utilització de Johnny

Iniciem la interfície gràfica de Johnny:

```bash
johnny
```

**[CAPTURA 7 – Inici de Johnny]**

**[CAPTURA 8 – Interfície principal]**

A continuació, preparem l'anàlisi i seleccionem el fitxer de prova.

**[CAPTURA 9 – Selecció del fitxer]**

**[CAPTURA 10 – Comptes detectats]**

## 6. Comprovació de contrasenyes

Realitzem les comprovacions amb els diferents mètodes disponibles.

### 6.1. Diccionari RockYou

Utilitzem el diccionari RockYou com a exemple de llista de contrasenyes habituals.

**[CAPTURA 11 – Preparació del diccionari]**

**[CAPTURA 12 – Configuració de Johnny]**

**[CAPTURA 13 – Resultats de l'anàlisi]**

### 6.2. Comprovació addicional

Finalment, revisem els comptes que encara no tenen un resultat identificat.

**[CAPTURA 14 – Comptes pendents]**

**[CAPTURA 15 – Comprovació addicional]**

**[CAPTURA 16 – Resultats finals]**

**[CAPTURA 17 – Resum de Johnny]**

## 7. Resultats

Anotem els resultats obtinguts durant la pràctica.

| Usuari | Resultat | Mètode |
|---|---|---|
| [Usuari 1] | [Recuperada / No recuperada] | [Mètode] |
| [Usuari 2] | [Recuperada / No recuperada] | [Mètode] |
| [Usuari 3] | [Recuperada / No recuperada] | [Mètode] |
| [Usuari 4] | [Recuperada / No recuperada] | [Mètode] |
| [Usuari 5] | [Recuperada / No recuperada] | [Mètode] |
| [Usuari 6] | [Recuperada / No recuperada] | [Mètode] |

## 8. Mesures de seguretat

Per millorar la seguretat del sistema, podem aplicar aquestes mesures:

- Utilitzar contrasenyes llargues i segures.
- Evitar contrasenyes habituals.
- Protegir els fitxers del sistema.
- Restringir l'accés físic al servidor.
- Protegir la configuració de GRUB.
- Limitar els accessos SSH.

## 9. Conclusions

Amb aquesta pràctica hem après com es protegeixen les contrasenyes a Linux i hem conegut eines com John the Ripper i Johnny.

També hem pogut estudiar diferents mètodes per comprovar la seguretat de les contrasenyes i entendre la importància d'utilitzar claus d'accés robustes.
# NF1AA3 – Activitat Cracking de contrasenyes

**Alumne:** Biel Clave Navarro  
**Mòdul:** Seguretat Informàtica

## 1. Introducció

En aquesta pràctica analitzarem la seguretat de les contrasenyes d'un sistema Linux mitjançant Kali Linux i les eines John the Ripper i Johnny.

L'objectiu és comprovar la resistència de les contrasenyes i conèixer diferents mètodes d'auditoria.

## 2. Accés a Ubuntu Server

Iniciem Ubuntu Server i comprovem el sistema:

```bash
rw init=/bin/bash
```

**[CAPTURA 1 – Menú GRUB]**

**[CAPTURA 2 – Opcions d'arrencada]**

**[CAPTURA 3 – Ubuntu Server iniciat]**

## 3. Preparació de Kali Linux

Instal·lem John the Ripper i Johnny:

```bash
sudo apt install john johnny
```

Comprovem la instal·lació:

```bash
john --version
```

Consultem la IP de Kali:

```bash
ip a
```

**[CAPTURA 4 – Instal·lació de John i Johnny]**

**[CAPTURA 5 – IP de Kali Linux]**

## 4. Preparació dels fitxers

Identifiquem els fitxers principals dels comptes de Linux:

```bash
ls -l /etc/passwd /etc/shadow
```

Consultem informació general dels usuaris:

```bash
cat /etc/passwd
```

**[CAPTURA 6 – Fitxers i permisos]**

## 5. Utilització de Johnny

Obrim Johnny des de la terminal:

```bash
johnny
```

També podem consultar l'ajuda de John:

```bash
john --help
```

**[CAPTURA 7 – Inici de Johnny]**

**[CAPTURA 8 – Interfície principal]**

Seleccionem un fitxer de prova preparat per a l'auditoria.

**[CAPTURA 9 – Selecció del fitxer]**

**[CAPTURA 10 – Fitxer de prova carregat]**

## 6. Comprovació de contrasenyes

### 6.1. Diccionari RockYou

Comprovem els diccionaris disponibles:

```bash
ls /usr/share/wordlists/
```

Consultem el tipus de fitxer:

```bash
file /usr/share/wordlists/rockyou.txt*
```

**[CAPTURA 11 – Comprovació del diccionari]**

A Johnny revisem la configuració de l'anàlisi amb les dades de prova.

**[CAPTURA 12 – Configuració de Johnny]**

Observem els resultats:

**[CAPTURA 13 – Resultats de l'anàlisi]**

### 6.2. Comprovació addicional

Tornem a consultar la versió de John:

```bash
john --version
```

Obrim Johnny per revisar els resultats:

```bash
johnny
```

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

- Utilitzar contrasenyes llargues i segures.
- Evitar contrasenyes habituals.
- Protegir els fitxers del sistema.
- Restringir l'accés físic al servidor.
- Protegir la configuració de GRUB.
- Limitar els accessos SSH.

## 9. Conclusions

Amb aquesta pràctica hem après com es protegeixen les contrasenyes a Linux i hem conegut eines com John the Ripper i Johnny.

També hem pogut estudiar diferents mètodes per comprovar la seguretat de les contrasenyes i entendre la importància d'utilitzar claus d'accés robustes.
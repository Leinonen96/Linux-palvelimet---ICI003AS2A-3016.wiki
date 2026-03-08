# h7 Maalisuora

**Tekijä:** Tuomas Leinonen  
**Päivämäärä:** 08.03.2026  
**Kurssi:** Linux palvelimet 2026

## Ympäristö

### Isäntäkone (Host)
- Windows 11 Pro
- Intel i9-10900K CPU
- 64 GB RAM
- NVIDIA RTX 4080 SUPER

### Pilvipalvelin (DigitalOcean Droplet)
- Debian 13 x64
- 1 GB RAM
- 1 CPU
- 25 GB SSD
- Sijainti: Amsterdam (AMS3)

---

## Tehtävät

### a) Hei maailma kolmella kielellä
*Kirjoita ja aja "Hei maailma" kolmella kielellä.*

#### Esivalmistelut

**20:05** Ennen ohjelmointia varmistin että tarvittavat työkalut ovat asennettuina. Päivitin ensin pakettiluettelot ja tarkistin Python 3:n ja GCC-kääntäjän saatavuuden:

```bash
sudo apt-get update
sudo apt-get install python3 gcc
```

Molemmat olivat jo asennettuina: Python 3.13.5-1 ja GCC 4:14.2.0-1.

#### 1. Bash

**20:15** Loin Bash-skriptin `hello_bash.sh` micro-editorilla:

```bash
micro hello_bash.sh
```

Skriptin sisältö:

![Bash-skriptin sisältö](a_hellobash_hellobashfile.png)

Tein skriptistä suoritettavan ja ajoin sen:

```bash
chmod +x hello_bash.sh
./hello_bash.sh
```

![Bash-skriptin ajo](a_hellobash_output.png)

Skripti tulosti onnistuneesti: `Hello world Bash`

#### 2. Python

**20:35** Loin Python-ohjelman `hello_python.py` micro-editorilla:

```bash
micro hello_python.py
```

Ohjelman sisältö:
```python
print("Hello world Python")
```

Ajoin ohjelman Python 3 -tulkilla:

```bash
python3 hello_python.py
```

Ohjelma tulosti: `Hello world Python`

#### 3. C

**21:00** Loin C-ohjelman `hello_c.c` micro-editorilla:

```bash
micro hello_c.c
```

Ohjelman sisältö:
```c
#include <stdio.h>

int main() {
    printf("Hello world C\n");
    return 0;
}
```

Käänsin ohjelman GCC-kääntäjällä ja ajoin sen:

```bash
gcc hello_c.c -o hello_c
./hello_c
```

![C-ohjelman kääntö ja ajo](a_helloc.png)

Ohjelma tulosti: `Hello world C`

---

### b) Lähdeviitteet

Tarkistettu ja lisätty lähdeviitteet kaikkiin raportteihin h1 alkaen. Kaikki tehtävät perustuvat Tero Karvisen kurssimateriaaliin.

---

### c) Oma komento kaikille käyttäjille
*Laita Linuxiin uusi, itse tekemäsi komento niin, että kaikki käyttäjät voivat ajaa sitä.*

#### Komennon luominen

**21:30** Loin uuden komennon `tervehdi` micro-editorilla:

```bash
micro tervehdi
```

Komennon sisältö:
```bash
#!/bin/bash
echo "Moro! Tämä on Tuomaksen oma järjestelmänlaajuinen komento."
```

Tein skriptistä suoritettavan:

```bash
chmod +x tervehdi
```

#### Komennon asentaminen järjestelmänlaajuisesti

Siirsin komennon `/usr/local/bin/`-hakemistoon, joka on tarkoitettu paikallisesti asennetuille ohjelmille ja on kaikilla käyttäjillä $PATH-muuttujassa:

```bash
sudo mv tervehdi /usr/local/bin/
```

#### Toimivuuden testaus

Testasin komennon toimivuutta vaihtamalla hakemistoon `/tmp` ja ajamalla komennon:

```bash
cd /tmp
tervehdi
```

![Tervehdi-komennon testaus](a_tervehdi.png)

Komento toimi onnistuneesti hakemistosta riippumatta ja tulosti: `Moro! Tämä on Tuomaksen oma järjestelmänlaajuinen komento.`

**Tulkinta:**
- Komento toimii mistä tahansa hakemistosta, koska se on PATH-muuttujassa
- Kaikki järjestelmän käyttäjät voivat ajaa komentoa
- Komento ei vaadi sudo-oikeuksia ajettaessa

---

## Lähteet

Karvinen, T. 2026. Linux Palvelimet 2026 alkukevät. https://terokarvinen.com/linux-palvelimet/

Karvinen, T. 2018. Hello World Python3, Bash, C, C++, Go, Lua, Ruby, Java – Programming Languages on Ubuntu 18.04. https://terokarvinen.com/2018/hello-python3-bash-c-c-go-lua-ruby-java-programming-languages-on-ubuntu-18-04/

Karvinen, T. 2007. Shell Scripting. https://terokarvinen.com/2007/12/04/shell-scripting-4/

<img width="592" height="82" alt="CreationOfNewCommandAndExeRights MVToBin" src="https://github.com/user-attachments/assets/fa60ad02-13fe-493f-8981-495f6b263983" />
<img width="534" height="95" alt="TestCPrintProgramAfterGCCImage" src="https://github.com/user-attachments/assets/f8cd50a4-6e33-4921-ad0a-b43a77c15112" />
<img width="367" height="182" alt="MicroCPrintFunctionPrintImage" src="https://github.com/user-attachments/assets/7f59c217-0d63-499d-8548-5046804c5382" />
<img width="530" height="78" alt="TerminalTestPythonScriptImage" src="https://github.com/user-attachments/assets/70b3eb63-5b5b-4013-b11d-e02e16111b49" />
<img width="335" height="119" alt="microWritePythonPrintImage" src="https://github.com/user-attachments/assets/ce63ee7d-0ad9-4358-b4c6-3b49607c1a70" />
<img width="718" height="404" alt="bashScripTestTerminalImage" src="https://github.com/user-attachments/assets/510f945a-8659-46df-b6c0-481e7193e7b7" />
<img width="337" height="106" alt="bashImageMicrowriting" src="https://github.com/user-attachments/assets/341faead-e83e-4479-a3cd-6b7df5a6da91" />
<img width="548" height="42" alt="TestCommand" src="https://github.com/user-attachments/assets/c13dcd7c-a5f5-4da0-8995-cace8ee57837" />

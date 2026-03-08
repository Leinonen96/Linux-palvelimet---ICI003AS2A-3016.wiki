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

<img width="337" alt="Bash-skriptin sisältö micro-editorissa" src="https://github.com/user-attachments/assets/974d67f0-2c90-4eae-9b6c-b2eea47ccb9d" />

Tein skriptistä suoritettavan ja ajoin sen:

```bash
chmod +x hello_bash.sh
./hello_bash.sh
```

<img width="718" alt="Bash-skriptin suoritus terminaalissa" src="https://github.com/user-attachments/assets/21e9a569-a070-407b-bba0-29d0ce5ab059" />

Skripti tulosti onnistuneesti: `Hello world Bash`

#### 2. Python

**20:35** Loin Python-ohjelman `hello_python.py` micro-editorilla:

```bash
micro hello_python.py
```

Ohjelman sisältö:

<img width="335" alt="Python-ohjelman sisältö micro-editorissa" src="https://github.com/user-attachments/assets/fc08e165-08a1-425e-ae40-04540950abfd" />

```python
print("Hello world Python")
```

Ajoin ohjelman Python 3 -tulkilla:

```bash
python3 hello_python.py
```

<img width="530" alt="Python-ohjelman suoritus terminaalissa" src="https://github.com/user-attachments/assets/57485f72-a10b-4b37-81f4-8ad5c40c765b" />

Ohjelma tulosti: `Hello world Python`

#### 3. C

**21:00** Loin C-ohjelman `hello_c.c` micro-editorilla:

```bash
micro hello_c.c
```

Ohjelman sisältö:

<img width="367" alt="C-ohjelman sisältö micro-editorissa" src="https://github.com/user-attachments/assets/a6cb772b-ca85-499d-a074-04f95d852af9" />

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

<img width="534" alt="C-ohjelman kääntäminen GCC:llä ja suoritus" src="https://github.com/user-attachments/assets/12f9d1c9-25ac-4d7b-8ffd-ec1884aa42c4" />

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

<img width="592" alt="Komennon luominen, suoritusoikeuksien asetus ja siirto /usr/local/bin/" src="https://github.com/user-attachments/assets/e068e606-f448-4514-8978-073b92a139af" />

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

<img width="548" alt="Tervehdi-komennon testaus eri hakemistosta" src="https://github.com/user-attachments/assets/2a5656f8-ef56-4038-a3aa-937a87c622ee" />

Komento toimi onnistuneesti hakemistosta riippumatta ja tulosti: `Moro! Tämä on Tuomaksen oma järjestelmänlaajuinen komento.`

**Tulkinta:**
- Komento toimii mistä tahansa hakemistosta, koska se on PATH-muuttujassa
- Kaikki järjestelmän käyttäjät voivat ajaa komentoa
- Komento ei vaadi sudo-oikeuksia ajettaessa

---

## Lähteet

- Karvinen, T. 2026. Linux Palvelimet 2026 alkukevät. https://terokarvinen.com/linux-palvelimet/
- Karvinen, T. 2018. Hello World Python3, Bash, C, C++, Go, Lua, Ruby, Java – Programming Languages on Ubuntu 18.04. https://terokarvinen.com/2018/hello-python3-bash-c-c-go-lua-ruby-java-programming-languages-on-ubuntu-18-04/
- Karvinen, T. 2007. Shell Scripting. https://terokarvinen.com/2007/12/04/shell-scripting-4/
- Tekstin jäsentelyssä on hyödynnetty Claude Sonnet tekoälyä

# Raportti: h1 Oma Linux

**Tekijä:** Tuomas Leinonen
**Päivämäärä:** 18.01.2026

---

## x) Lue ja tiivistä: Raportin kirjoittaminen

### Tiivistelmä Tero Karvisen (2006) ohjeista raportin laadintaan

* **Toistettavuus:** Raportin tulee olla niin tarkka, että lukija voi saavuttaa saman lopputuloksen omassa ympäristössään.
* **Reaaliaikaisuus:** Muistiinpanot tehdään työn aikana. Raportti kirjoitetaan imperfektissä, kuten "asensin" ja "vaihdoin".
* **Täsmällisyys:** Mukaan merkitään kellonajat, käytetyt laitteet, ohjelmistoversiot ja täydelliset komennot.
* **Tulosten varmistus:** Jokainen vaihe varmennetaan havainnoilla. Pelkkä asennuksen maininta ei riitä, vaan onnistuminen on todistettava.

---

## a) Linuxin asennus virtuaalikoneeseen

### 1. Tiivistelmä ja ympäristö

Asensin Debian 13 (Trixie) -käyttöjärjestelmän virtuaalikoneeseen. Tavoitteena oli luoda suojattu ja käytettävyydeltään hiottu ympäristö kurssin jatkotehtäviä varten.

**Isäntäkone (Host):**

* Windows 11 Pro
* Intel i9-10900K CPU
* 64 GB RAM
* NVIDIA RTX 4080 SUPER

**Virtuaalikone (Guest):**

* Debian 13 (64-bit)
* 8192 MB RAM
* 5 CPU-ydintä
* 60 GB VDI-levy (sijainti F-asemalla)

---

### 2. Vaiheet ja loki

* **06:20:** Latasin `debian-live-13.3.0-amd64-xfce.iso`.

* **06:40:** Virtuaalikone luotiin VirtualBoxilla. EFI jätettiin pois päältä Karvisen ohjeiden mukaisesti.

* **06:50:** Käynnistin järjestelmän Live-tilaan. Vaihdoin näppäimistön suomeksi komennolla:

```bash
setxkbmap fi
```

**Havainto:** ÅÄÖ-merkit alkoivat toimia heti.

![Live keyboard layout](https://github.com/user-attachments/assets/6eee1224-58a3-4cf8-900c-3ba2b283079d)

![Live keyboard layout](https://github.com/user-attachments/assets/fb4d1a18-8dd3-4981-b815-06738f709449)

* **07:12:** Aloitin varsinaisen asennuksen Calamares-ohjelmalla.

**Valinnat:**

* Sijainti: Helsinki

* Näppäimistö: Finnish

* Osiointi: Erase disk (60 GB)

![Live keyboard layout](https://github.com/user-attachments/assets/78f1bb8b-cd2a-4011-93f1-7c25883b6a46)

* **07:30:** Asennus valmistui. Poistin asennusmedian ja kirjauduin sisään tunnuksella `tuomas`.

* **07:35:** Järjestelmän päivitys ja tietoturva.

![Live keyboard layout](https://github.com/user-attachments/assets/7a1927e4-ca0d-4731-8c77-7cf54cd49437)

```bash
sudo apt-get update
sudo apt-get -y dist-upgrade
sudo apt-get -y install ufw
sudo ufw enable
```

**Havainto:**

Komento `sudo ufw status` vahvisti palomuurin tilaksi **active**.

---

### 3. Käytettävyyden parantaminen

* **07:50:** Asensin VirtualBox Guest Additions -ajurit.

```bash
sudo bash VBoxLinuxAdditions.run
```

* **08:05:** Asetin jaetun leikepöydän tilaan **Bidirectional**.

* **08:13:** Uudelleenkäynnistyksen jälkeen havainto:

* Resoluutio skaalautuu dynaamisesti

* Kopiointi Windowsin ja Linuxin välillä toimii

* Terminaalissa liittäminen tapahtuu yhdistelmällä Ctrl + Shift + V

* **08:16:** Otin Snapshotin, jotta järjestelmä voidaan palauttaa toimivaan tilaan.

---

## k) Vapaaehtoinen bonus: Suosikkiohjelma Fastfetch

Valitsin Fastfetchin, koska se tarjoaa nopean ja visuaalisen tavan varmistaa järjestelmän tila.

### Asennus

```bash
sudo apt-get install -y fastfetch
```

### Käyttö

Ajoin komennon:

```bash
fastfetch
```

**Havainto:**

Ohjelma tulosti Debianin ASCII-logon ja vahvisti järjestelmän tiedot:

* Debian 13 (Trixie)
* Kernel 6.12
* 5 CPU-ydintä
* 8 GB RAM

![Live keyboard layout](https://github.com/user-attachments/assets/4e5ee7b1-9f50-4700-8bca-e11702d5c505)

---

## 5. Lopputulos

Tehtävä suoritettiin onnistuneesti. Virtuaalikone on päivitetty, suojattu palomuurilla ja sen käytettävyys on optimoitu ajureilla. Järjestelmä on valmis Linux-palvelinkurssin jatkotehtäviin.

---

## Lähteet

**Lähteet ja työkalut:**

* Karvinen, Tero 2006: *Raportin kirjoittaminen*, https://terokarvinen.com/2006/raportin-kirjoittaminen-4/  
* Karvinen, Tero 2021: *Install Debian on Virtualbox*, https://terokarvinen.com/2021/install-debian-on-virtualbox/  
* Karvinen, Tero: *Linux Palvelimet*, https://terokarvinen.com/linux-palvelimet/  
* Raportin rakenteen jäsentelyssä ja kielenhuollossa on käytetty apuna Gemini-tekoälyä.yä.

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

<img width="1395" height="852" alt="image" src="https://github.com/user-attachments/assets/fff68e21-42f9-4774-a738-4877960a4bb8" />
<img width="1395" height="885" alt="image" src="https://github.com/user-attachments/assets/ac9086b4-d4ce-4461-b840-e7613ef90447" />

* **07:12:** Aloitin varsinaisen asennuksen Calamares-ohjelmalla.

**Valinnat:**

* Sijainti: Helsinki

* Näppäimistö: Finnish

* Osiointi: Erase disk (60 GB)

<img width="1029" height="663" alt="image" src="https://github.com/user-attachments/assets/3fc9e867-1ff3-4777-89f5-8b60f7ffbdfc" />


* **07:30:** Asennus valmistui. Poistin asennusmedian ja kirjauduin sisään tunnuksella `tuomas`.

* **07:35:** Järjestelmän päivitys ja tietoturva.

<img width="1143" height="480" alt="kuva4" src="https://github.com/user-attachments/assets/7a1927e4-ca0d-4731-8c77-7cf54cd49437" />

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
<img width="812" height="579" alt="kuva5" src="https://github.com/user-attachments/assets/4e5ee7b1-9f50-4700-8bca-e11702d5c505" />

---

## 5. Lopputulos

Tehtävä suoritettiin onnistuneesti. Virtuaalikone on päivitetty, suojattu palomuurilla ja sen käytettävyys on optimoitu ajureilla. Järjestelmä on valmis Linux-palvelinkurssin jatkotehtäviin.

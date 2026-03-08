# Kotitehtävä h2: Komentaja Pingviini

* **Tekijä:** Tuomas Leinonen
* **Päivämäärä:** 25.01.2026
* **Kurssi:** [Linux palvelimet 2026](https://terokarvinen.com/linux-palvelimet/)

---

## Ympäristö
**Isäntäkone (Host):**
* Windows 11 Pro
* Intel i9-10900K CPU
* 64 GB RAM
* NVIDIA RTX 4080 SUPER

**Virtuaalikone (Guest):**
* Debian 13 (64-bit)
* 8192 MB RAM
* 5 CPU-ydintä
* 60 GB VDI-levy

**Aika:** Raportointi aloitettu 25.01.2026, 19:40

---

## x) Lue ja tiivistä
*Lähde: [Karvinen 2020: Command line basics revisited](https://terokarvinen.com/2020/command-line-basics-revisited/)*

* **Navigointi ja tab-täydennys:** Tab-näppäin on komentorivin tärkein työkalu; se säästää kirjoittamiselta ja estää kirjoitusvirheitä täydentämällä polut ja komennot automaattisesti.
* **Tiedostojen käsittely:** Peruskomennot `ls`, `cd`, `mkdir`, `mv`, `cp` ja `rm` ovat ydinosaamista. Huomionarvoista on, että `rm`-komennolla poistettaessa ei ole roskakoria – poisto on lopullinen.
* **FHS (Filesystem Hierarchy Standard):** Linuxissa tiedostot sijoitetaan standardin mukaisesti: `/etc` sisältää asetukset, `/home` käyttäjien tiedostot ja `/var/log` järjestelmän lokit.
* **Hallinta (Sudo):** "Pienimmän oikeuden periaate" (Minimum privilege principle) tarkoittaa, että järjestelmää hallitaan peruskäyttäjänä ja `sudo`-komentoa käytetään vain, kun se on välttämätöntä.

**Oma kysymys/huomio:**
Tekstissä mainitaan `/etc` ja `/var/log` kriittisinä paikkoina tiedon etsimiseen. Mutta entä kun siirrytään pilvipalveluihin ja Dockeriin? Jääkö tässä kuvattu tiedostojen ja hakemistojen manuaalinen selaaminen oikeasti vähemmälle, jos lokit luetaan suoraan järjestelmävirroista (stdout) eikä fyysisistä tiedostoista? Onko FHS-hierarkia enää koodarille niin relevantti, jos infra on täysin kontitettu?

---

## a) Micro
*Tehtävä: Asenna micro-editori.*

**20:40** – Aloitin asennuksen. Päivitin ensin pakettilistat varmistaakseni uusimmat versiot, kuten ohjeissa suositellaan.

```bash
sudo apt-get update
sudo apt-get install -y micro
```

**Tulos:** Micro asentui ongelmitta ja on nyt käytettävissä komennolla `micro`.

![micro](https://github.com/user-attachments/assets/d0d84e40-53ea-4359-84ed-c73cace32a66)


---

## b) Apt
*Tehtävä: Asenna kolme itsellesi uutta komentoriviohjelmaa kerralla ja kokeile niitä.*

**21:00** – Asensin kolme työkalua yhdellä komennolla: `btop`, `ncdu` ja `httpie`. Karvisen ohjeen mukaan useita ohjelmia voi asentaa samalla kertaa listaamalla ne asennuskomennon perään.

```bash
sudo apt-get install -y btop ncdu httpie
```

### btop
Käynnistin ohjelman komennolla btop. Ohjelma näyttää prosessorien kuorman, muistin käytön ja verkkoliikenteen erittäin selkeässä TUI-rajapinnassa (Text User Interface).

![btop käyttöliittymä](https://github.com/user-attachments/assets/e1724995-83d4-4869-8133-f30d768322dd)

### ncdu
Kokeilin levynkäytön analysointia kotihakemistossani komennolla `ncdu`. Se on huomattavasti nopeampi ja selkeämpi tapa nähdä levyn käyttö kuin perinteinen `du -sh`.

![ncdu käynnistys](https://github.com/user-attachments/assets/a0fcfc40-9f58-4bb3-b74b-d1e4cfaeae28)

### httpie
Testasin ohjelmaa tekemällä GET-pyynnön julkiseen API:in komennolla `http https://api.github.com`. Ohjelma värittää JSON-tulosteen automaattisesti, mikä helpottaa koodin lukemista huomattavasti.

![ncdu hakemistorakenne](https://github.com/user-attachments/assets/751e6c6a-b91d-40a4-9f1f-7219e5ee6456)

![httpie JSON-tuloste](https://github.com/user-attachments/assets/359978e3-fa8a-418c-9353-a75bdd877a0a)

---

## c) FHS (Filesystem Hierarchy Standard)
*Tehtävä: Esittele kriittiset hakemistot ja anna niistä käytännön esimerkit.*

**00:14** – Palasin tehtävän pariin ja jatkoin hakemistorakenteen tutkimista terminaalissa. Linux-järjestelmissä hakemistorakenne on vakioitu FHS-standardilla.

### Tärkeät hakemistot ja esimerkit:

**`/` (Root)** – Koko järjestelmän juuri.
```bash
ls -F /
```

**`/home`** – Käyttäjien kotihakemistojen sijainti.
```bash
ls /home
```

**`~` (Käyttäjän kotihakemisto)** – Paikka käyttäjän omalle datalle ja asetuksille.
```bash
ls -a ~
```

![Kotihakemiston sisältö](https://github.com/user-attachments/assets/2fc98e2f-0d2c-4aa9-9f43-2cc733b04f42)

**`/etc`** – Järjestelmän laajuiset asetukset tekstimuodossa.
```bash
cat /etc/hostname
```

**`/media`** – Siirrettävät laitteet.
```bash
ls /media
```

**`/var/log`** – Järjestelmän lokitiedostot.
```bash
ls /var/log
sudo journalctl
```

![Järjestelmän lokitiedostot](https://github.com/user-attachments/assets/cf8e0e7d-7a10-481c-8a6b-c46a8093e4cf)

---

## d) The Friendly M
*Tehtävä: Näytä 2–3 kuvaavaa esimerkkiä grep-komennon käytöstä.*

**00:51** – Aloitin grep-harjoitukset. Käytin apuna `man grep` -ohjetta ymmärtääkseni eri vipujen (flags) vaikutuksen.

### Esimerkki 1: Sanan etsiminen tiedostosta

Etsin oman käyttäjänimeni `/etc/passwd`-tiedostosta nähdäkseni käyttäjäni UID- ja GID-tiedot.

```bash
grep "tuomas" /etc/passwd
```

**Havainto:** Komento tulostaa vain sen rivin, jolta haettu sana löytyy.

### Esimerkki 2: Hakutuloksen suodattaminen (Pipe + Grep)

Käytin grep-komentoa suodattamaan journalctl-lokista vain ne rivit, joissa mainitaan sana "kernel".

```bash
sudo journalctl -n 100 | grep "kernel"
```

**Havainto:** Putken (`|`) avulla grep toimii hyvänä suodattimena. 

### Esimerkki 3: Kirjainkoosta piittaamaton haku ja rivinumerot

Etsin sanaa "linux" tiedostosta `/etc/os-release` käyttämällä `-i` (ignore case) ja `-n` (line number) vipuja.

```bash
grep -in "linux" /etc/os-release
```

**Havainto:** `-i`-vipu on hyödyllinen, jos ei ole varma kirjoitusasusta, ja `-n` kertoo tarkalleen, millä rivillä osuma on.

![grep-esimerkkejä terminaalissa](https://github.com/user-attachments/assets/5e8bc792-4c33-49d0-ac8f-440225ad3ba3)

## e) Pipe
*Tehtävä: Näytä esimerkki putkista (pipes, "|").*

**01:00** – Testasin putkien käyttöä.

### Esimerkki: Usean komennon ketjutus

Putkia voi käyttää myös useita peräkkäin. Etsin `/etc`-hakemistosta kaikki tiedostot, joiden nimessä on "conf", ja poimin niistä viisi viimeistä.

```bash
ls /etc | grep "conf" | tail -n 5

```

**Havainto:** Ensimmäinen putki suodattaa listan ja toinen rajoittaa näytettävien rivien määrän.

![Pipe-komennon ketjutus](https://github.com/user-attachments/assets/e132f170-14de-439e-b5b2-c7ef628f07f7)

---

## f) Rauta
*Tehtävä: Listaa testaamasi koneen rauta ja analysoi listaus.*

**01:10** – Asensin `lshw`-työkalun (list hardware) ja ajoin sen suositelluilla vivuilla. `-short` tekee listauksesta helppolukuisen puun ja `-sanitize` poistaa yksityiset tiedot, kuten sarjanumerot.

```bash
sudo apt-get install -y lshw
sudo lshw -short -sanitize
```

### Analyysi:

**System & Bus:** Kone tunnistuu suoraan VirtualBox-ympäristöksi, mikä on odotettua.

**Memory:** Keskusmuistia on varattu 8 GiB (8GiB System memory), mikä vastaa asettamaani ympäristökuvausta.

**Processor:** Listaus paljastaa isäntäkoneen tarkan prosessorimallin: Intel(R) Core(TM) i9-10900K CPU @ 3.70GHz.

**Network:** Verkkokorttina toimii VirtualBoxin emuloitu 82540EM Gigabit Ethernet Controller.

**Storage (Disk):** Virtuaalinen kiintolevy tunnistuu nimellä 64GB VBOX HARDDISK.

![lshw-listaus laitteistosta](https://github.com/user-attachments/assets/1b8556ab-0d50-438a-a4cb-2efbf99965f9)

---

## Lähteet ja työkalut

* Karvinen, T. 2026. Linux Palvelimet 2026 alkukevät. https://terokarvinen.com/linux-palvelimet/
* Karvinen, Tero 2020: [Command line basics revisited](https://terokarvinen.com/2020/command-line-basics-revisited/)
* Raportin rakenteen jäsentelyssä ja tekstin muotoilussa on hyödynnetty Gemini-tekoälyä.

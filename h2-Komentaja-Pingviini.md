# Kotitehtävä h2: Komentaja Pingviini

* **Tekijä:** Tuomas Leinonen
* **Päivämäärä:** 2026-01-25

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

---
* **Aika:** Raportointi aloitettu 25.01.2026, 19:40

---

## x) Lue ja tiivistä
*Lähde: [Karvinen 2020: Command line basics revisited](https://terokarvinen.com/2020/command-line-basics-revisited/)*

* **Navigointi ja tab-täydennys:** Tab-näppäin on komentorivin tärkein työkalu. Se nopeuttaa työskentelyä ja estää kirjoitusvirheitä täydentämällä polut ja komennot automaattisesti.
* **Tiedostojen käsittely:** Peruskomennot, kuten `ls`, `cd`, `mkdir`, `mv`, `cp` ja `rm`, muodostavat ydinosaamisen. Erityisen tärkeää on muistaa, että `rm`-komennolla poistettaessa ei ole roskakoria, vaan poisto on lopullinen.
* **FHS (Filesystem Hierarchy Standard):** Tiedostot sijoitetaan Linuxissa vakioituihin paikkoihin: `/etc` sisältää järjestelmän asetukset, `/home` käyttäjien omat tiedostot ja `/var/log` järjestelmän lokit.
* **Hallinta (Sudo):** "Pienimmän oikeuden periaate" (Minimum privilege principle) tarkoittaa, että järjestelmää hallitaan peruskäyttäjänä ja `sudo`-komentoa käytetään rajoitetusti vain korkeita oikeuksia vaativiin toimenpiteisiin.

**Oma kysymys/huomio:**
Tekstissä mainitaan `/etc` ja `/var/log` kriittisinä paikkoina tiedon etsimiseen. Mutta entä kun siirrytään pilvipalveluihin ja Dockeriin? Jääkö tässä kuvattu tiedostojen ja hakemistojen manuaalinen selaaminen oikeasti vähemmälle, jos lokit luetaankin suoraan järjestelmävirroista (stdout) eikä fyysisistä tiedostoista? Onko FHS-hierarkia enää koodarille niin relevantti, jos infra on täysin kontitettu?

---

## a) Micro
*Tehtävä: Asenna micro-editori.*

**20:40** – Aloitin asennuksen. Päivitin ensin pakettilistat varmistaakseni uusimmat versiot, kuten ohjeissa suositellaan.

```bash
sudo apt-get update
sudo apt-get install -y micro

---

## b) Apt. Asenna kolme itsellesi uutta komentoriviohjelmaa.

21:00 - sudo apt-get install -y btop ncdu httpie

### btop
Käynnistin ohjelman komennolla `btop`.  
Ohjelma näyttää prosessorien kuorman, muistin käytön ja verkkoliikenteen erittäin selkeässä TUI-rajapinnassa.

![Live keyboard layout](https://github.com/user-attachments/assets/6b4373f8-e09c-4887-bfc6-8c0f189109f5)

### ncdu
Kokeilin levynkäytön analysointia kotihakemistossani komennolla `ncdu`.  
Se on huomattavasti nopeampi ja selkeämpi kuin perinteinen `du -sh`.

![Live keyboard layout](https://github.com/user-attachments/assets/29c6407d-7e30-403a-8953-f4bd8ee034dc)

![Live keyboard layout](https://github.com/user-attachments/assets/038507f1-d6b9-40e6-bcaa-f31ce2ea2045)

### httpie
Testasin ohjelmaa tekemällä GET-pyynnön julkiseen API:in komennolla  
`http https://api.github.com`.  
Ohjelma värittää JSON-tulosteen automaattisesti, mikä helpottaa lukemista.

![Live keyboard layout](https://github.com/user-attachments/assets/f6a69c9a-dd78-49b3-bd66-49ec5882b69d)

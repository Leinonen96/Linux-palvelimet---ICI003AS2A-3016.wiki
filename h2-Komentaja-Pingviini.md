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

Markdown
## b) Apt
*Tehtävä: Asenna kolme itsellesi uutta komentoriviohjelmaa kerralla ja kokeile niitä.*

**21:00** – Asensin kolme työkalua yhdellä komennolla: `btop`, `ncdu` ja `httpie`. Karvisen ohjeen mukaan useita ohjelmia voi asentaa samalla kertaa listaamalla ne asennuskomennon perään.

```bash
sudo apt-get install -y btop ncdu httpie
btop
Käynnistin ohjelman komennolla btop. Ohjelma näyttää prosessorien kuorman, muistin käytön ja verkkoliikenteen erittäin selkeässä TUI-rajapinnassa (Text User Interface).

<img width="1574" height="998" alt="kuva2" src="https://github.com/user-attachments/assets/e1724995-83d4-4869-8133-f30d768322dd" />

ncdu
Kokeilin levynkäytön analysointia kotihakemistossani komennolla ncdu. Se on huomattavasti nopeampi ja selkeämpi tapa nähdä levyn käyttö kuin perinteinen du -sh.

<img width="1555" height="964" alt="kuva3" src="https://github.com/user-attachments/assets/a0fcfc40-9f58-4bb3-b74b-d1e4cfaeae28" />

<img width="1570" height="646" alt="kuva4" src="https://github.com/user-attachments/assets/751e6c6a-b91d-40a4-9f1f-7219e5ee6456" />

httpie
Testasin ohjelmaa tekemällä GET-pyynnön julkiseen API:in komennolla http https://api.github.com. Ohjelma värittää JSON-tulosteen automaattisesti, mikä helpottaa koodin lukemista huomattavasti.

<img width="1569" height="732" alt="kuva5" src="https://github.com/user-attachments/assets/359978e3-fa8a-418c-9353-a75bdd877a0a" />
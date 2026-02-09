# h4: Maailma kuulee

**Tekijä:** Tuomas Leinonen  
**Päivämäärä:** 09.02.2026  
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

**Aika:** Raportointi aloitettu 08.02.2026, 23:30

---

## x) Lue ja tiivistä

**Susanna Lehto 2022: Teoriasta käytäntöön pilvipalvelimen avulla (h4)**

- **Pilvipalvelin:** DigitalOcean tarjoaa virtuaalipalvelimia (droplets). Valitse Debian, datakeskus läheltä (esim. Amsterdam), ja määrittele palvelimen koko. GitHub Education -paketilla saa krediittejä ilmaiseksi.
- **Palomuuri:** Asenna ufw ja tee reikä SSH:lle (`sudo ufw allow 22/tcp`) ennen palomuurin käyttöönottoa, muuten lukitsee ulos palvelimelta.
- **Käyttäjä ja root:** Luo uusi käyttäjä, lisää sudo-ryhmään, testaa että toimii. Lukitse root-tili (`sudo usermod --lock root`).
- **Apache:** Asenna Apache (`sudo apt-get install apache2`), avaa portti 80 palomuurissa. Testaa selaimella että palvelin vastaa.
- **Päivitykset:** Aja `sudo apt-get update`, `upgrade` ja `dist-upgrade` tietoturvapäivitysten asentamiseksi.

**Karvinen 2017: First Steps on a New Virtual Private Server**

- Käytä aina vahvoja salasanoja, ei poikkeuksia
- Tee palomuuri-reikä SSH:lle ennen palomuurin aktivointia (`sudo ufw allow 22/tcp` → `sudo ufw enable`)
- Luo henkilökohtainen sudo-käyttäjä, testaa se ennen root-tilin sulkemista
- Lukitse root (`sudo usermod --lock root`) ja estä root SSH-kirjautuminen (`PermitRootLogin no` tiedostossa `/etc/ssh/sshd_config`)
- Päivitä paketit heti tietoturvan vuoksi (`apt-get update` ja `upgrade`)
- Kun asennat julkisen palvelimen (esim. Apache), muista avata portti palomuurissa

---

## a) Pilvipalvelimen vuokraus ja asennus

**23:30** – Aloitin pilvipalvelimen hankkimisen DigitalOceanista GitHub Education -paketin kautta. Kirjauduin sisään ja klikkasin vihreää "Create Droplet" -nappia.

Valitsin käyttöjärjestelmäksi **Debian 13 x64**, koska se on tuttu edellisiltä viikoilta ja toimii hyvin palvelinkäytössä. Sijainniksi valitsin **Amsterdam (AMS3)**, se on lähimpänä Suomea tarjolla olevista vaihtoehdoista, mikä tarkoittaa pienempää viivettä.

<img width="1276" height="1797" alt="DigitalOcean region ja image valinta" src="https://github.com/user-attachments/assets/8f8f5c00-6399-4b38-a353-6c5260eeca01" />

Palvelintyypiksi valitsin **Basic (Shared CPU)** ja paketin, jossa on 1 GB RAM, 25 GB SSD ja 1000 GB siirtodataa kuukaudessa. Hinta on 6 dollaria kuussa, mikä on ihan järkevä harjoituskäyttöön.

**23:55** – Autentikointimenetelmäksi valitsin SSH-avaimen salasanan sijaan, koska se on turvallisempi. Windowsilla pitää ensin luoda avainpari. Avasin Command Promptin ja ajoin:

```cmd
ssh-keygen
```

Windows loi automaattisesti ed25519-tyyppisen avaimen kansioon `C:\Users\Tuomas\.ssh\`.
```cmd
notepad .ssh\id_ed25519.pub
```

Kopioin avaimen sisällön ja liitin sen DigitalOceanin "SSH Keys" -kohtaan. Annoin palvelimelle nimeksi `tuomas-debian-server`.

<img width="1279" height="1278" alt="SSH key ja hostname" src="https://github.com/user-attachments/assets/2e05805f-ccc5-40a4-ac06-033a09006056" />

**00:05** – Klikkasin "Create Droplet" ja odottelin hetken. Palvelin luotiin noin minuutissa ja sain IP-osoitteen **64.227.70.95**.

<img width="1309" height="383" alt="Luotu droplet" src="https://github.com/user-attachments/assets/2605c862-0a3a-473f-9aaa-abcc5e1b563a" />

Kokeilin heti yhteyttä terminaalista:

```bash
ssh root@64.227.70.95
```

<img width="991" height="309" alt="Ensimmäinen SSH-yhteys" src="https://github.com/user-attachments/assets/164dcac6-2582-4013-9a0d-d9200a6317ff" />

SSH kysyi luotetaanko palvelimen sormenjälkeen, vastasin `yes`. Yhteys muodostui onnistuneesti ja näin Debianin tervetuloviestin. Palvelin on pystyssä!

---

## b) Alkutoimet

### Uuden käyttäjän luonti

**00:20** – Nyt kun olen sisällä palvelimella root-käyttäjänä, ensimmäinen asia on päivittää pakettiluettelo:

```bash
apt-get update
```

Päivitys sujui nopeasti. Seuraavaksi loin itselleni oman käyttäjätunnuksen, koska root-tunnuksen jatkuva käyttö on huono tapa tietoturvan kannalta:

<img width="980" height="827" alt="apt-get update ja adduser" src="https://github.com/user-attachments/assets/09c2727e-0661-4294-b82c-3cf0c4839ccb" />

```bash
adduser tuomas
```

Annoin käyttäjälle vahvan salasanan ja asetin nimeksi "Tuomas Leinonen". Muut kentät jätin tyhjiksi painamalla Enteriä.

**00:30** – Lisäsin uuden käyttäjän sudo-ryhmään, jotta voin tehdä ylläpitotoimia myös omalla tunnuksellani:

```bash
adduser tuomas sudo
```

Kirjauduin ulos `exit`-komennolla ja testasin toimiiko uusi tunnus:

```bash
ssh tuomas@64.227.70.95
```

Sain virheen `Permission denied (publickey)`. Koska SSH-avain on asennettu vain root-käyttäjälle, enkä ole vielä kopioinut sitä tuomas-käyttäjälle.

### SSH-avaimen kopiointi

**00:40** – Koska en päässyt kirjautumaan tuomas-käyttäjällä, pitää SSH-avain kopioida root-käyttäjältä tuomas-käyttäjän kotihakemistoon.

Kirjauduin takaisin root-käyttäjänä:

```bash
ssh root@64.227.70.95
```

Kopioin koko `.ssh`-hakemiston root-käyttäjältä tuomas-käyttäjälle ja vaihdoin omistajuuden:

```bash
cp -r /root/.ssh /home/tuomas/
chown -R tuomas:tuomas /home/tuomas/.ssh
```

`-R` (recursive) -lippu vaihtaa omistajuuden myös kaikille hakemiston sisällä oleville tiedostoille.

Kirjauduin ulos ja kokeilin uudestaan:

```bash
exit
ssh tuomas@64.227.70.95
```

<img width="989" height="489" alt="SSH-avaimen kopiointi ja testaus" src="https://github.com/user-attachments/assets/04291f39-6f34-4ac6-be76-4acd7e6a5f96" />

Nyt yhteys toimii! Pääsin sisään tuomas-käyttäjänä ilman salasanaa, vain SSH-avaimen avulla.

### Palomuurin asennus

**00:55** – Seuraavaksi vuorossa on palomuurin asennus. Asensin palomuuriohjelman ufw:

```bash
sudo apt-get install ufw
```

Asennus sujui nopeasti. Ennen kuin kytken palomuurin päälle, on **kriittisen tärkeää** tehdä reikä SSH-porttiin. Jos en tee tätä, lukitsen itseni ulos palvelimelta:

```bash
sudo ufw allow 22/tcp
sudo ufw enable
```

Järjestelmä varoitti, että komento saattaa häiritä olemassa olevia SSH-yhteyksiä. Vastasin `y` (yes), koska tein reiän jo ensin. Palomuuri on nyt aktiivinen.

<img width="1041" height="799" alt="Palomuurin asennus ja käyttöönotto" src="https://github.com/user-attachments/assets/fada78e8-2d78-43fd-81de-81abe9979fdd" />

Palomuuri on aktiivinen ja portti 22/tcp on auki molemmille protokollaversioille (IPv4 ja IPv6).

### Järjestelmän päivitys

**01:10** – Tein järjestelmäpäivityksen, jotta kaikki tietoturvapäivitykset tulevat asennetuksi:

```bash
sudo apt-get update
sudo apt-get dist-upgrade -y
```

### Root-tilin sulkeminen

**01:25** – Lukitsin root-käyttäjän kokonaan pois käytöstä tietoturvan parantamiseksi:

```bash
sudo usermod --lock root
```

Tämän jälkeen root-tunnuksella ei voi enää kirjautua lainkaan, vaikka joku tietäisi salasanan. Kaikki ylläpitotehtävät tehdään jatkossa tuomas-käyttäjällä sudo-oikeuksilla.

### SSH-konfiguraation tiukentaminen

**01:35** – Vaikka lukitsin root-tilin, SSH-avain mahdollistaisi silti root-kirjautumisen. Estääkseni tämän kokonaan, muokkasin SSH-palvelimen konfiguraatiota:

```bash
sudo nano /etc/ssh/sshd_config
```

Avasin tiedoston nanolla ja etsin rivin `#PermitRootLogin prohibit-password`. Muutin sen muotoon `PermitRootLogin no` (poistin risuaidan ja vaihdoin arvon). Tämä estää root-kirjautumisen kokonaan SSH:n kautta, vaikka oikea avain olisi käytössä.

<img width="289" height="211" alt="SSH konfiguraatio - PermitRootLogin no" src="https://github.com/user-attachments/assets/16e094e3-2610-4a1a-9ba9-0059c1a69f11" />

Tallensin muutokset `Ctrl+O` ja suljin nanon `Ctrl+X`. Jotta muutos tulee voimaan, käynnistin SSH-palvelun uudelleen:

```bash
sudo systemctl restart ssh
```

Yhteys pysyi päällä, hyvä merkki! Nyt root-kirjautuminen on estetty kahdella tavalla: tilin lukitus ja SSH-kielto.

**01:43** – Käynnistin palvelimen vielä uudelleen, jotta uusi kernel tulee käyttöön:

```bash
sudo systemctl reboot
```

Yhteys katkesi, kuten pitikin. Odotin hetken ja kirjauduin takaisin sisään. Palvelin käynnistyi onnistuneesti ja alkutoimet on tehty!

---

## c) Weppipalvelin

**01:50** – Palvelin käynnistyi uudelleen ja kirjauduin takaisin sisään. Seuraavaksi asennan Apache-web-palvelimen, jotta saan palvelimelle julkiset kotisivut näkyviin. Asensin Apachen komennolla:

```bash
sudo apt-get install apache2 -y
```

`-y` -lippu hyväksyy asennuksen automaattisesti ilman vahvistuskysymystä. Asennus latasi useita paketteja ja sujui muutamassa sekunnissa.

<img width="981" height="162" alt="Apache2 asennus" src="https://github.com/user-attachments/assets/90977f18-14b5-4074-af3d-5efbe84c85df" />

Jotta Apache olisi saavutettavissa Internetistä, palomuuri tarvitsee reiän HTTP-liikenteelle (portti 80):

```bash
sudo ufw allow 80/tcp
```

Palomuuri vahvisti "Rule added" sekä IPv4- että IPv6-versioille.

**02:00** – Testasin toimiiko palvelin vaihtamalla oletussivun omaksi:

```bash
echo "Moi Tämä on uusi etusivu." | sudo tee /var/www/html/index.html
```

Komento korvaa Apachen testisivun (`/var/www/html/index.html`) omalla tekstillä. `tee`-komento kirjoittaa sisällön tiedostoon sudo-oikeuksilla.

<img width="909" height="173" alt="Portin avaus ja etusivun korvaus" src="https://github.com/user-attachments/assets/413b2aa7-c522-4a30-b39e-0f806d65be77" />

Kokeilin selaimella puhelimellani osoitetta `http://64.227.70.95`, sivu avautui! Tosin ääkköset näkyivät väärin ("TÃ¤mÃ¤"), mikä johtuu puuttuvasta merkistökoodauksesta. Palvelin on kuitenkin pystyssä ja vastaa julkisesti Internetistä.

![Etusivu selaimessa](https://github.com/user-attachments/assets/1d242ce3-6885-4bf1-be0e-1ed267033f57)

---

## d) Name Based Virtual Host (vapaaehtoinen)

**02:10** – Halusin tehdä vielä Name Based Virtual Host -konfiguraation, jotta voin muokata kotisivujani normaalina käyttäjänä ilman sudoa. Loin ensin hakemiston ja tiedoston:

```bash
mkdir -p /home/tuomas/public_html
nano /home/tuomas/public_html/index.html
```

Kirjoitin yksinkertaisen HTML-sivun nanolla. Tallensin tiedoston `Ctrl+O` ja suljin `Ctrl+X`.

Seuraavaksi tein Virtual Host -konfiguraation:

```bash
sudo nano /etc/apache2/sites-available/tuomas.conf
```

Konfiguraatiossa määritin:
- `<VirtualHost *:80>` - kuuntelee porttia 80
- `DocumentRoot /home/tuomas/public_html` - sivujen sijainti
- `<Directory>` -lohko antaa Apachelle luvan lukea kotihakemistosta

<img width="511" height="224" alt="Virtual Host konfiguraatio" src="https://github.com/user-attachments/assets/ddc2d2e7-fc8a-4316-9ad5-311ade0c6d2f" />

Otin oletussivuston pois käytöstä ja uuden tuomas-sivuston käyttöön:

```bash
sudo a2dissite 000-default.conf
sudo a2ensite tuomas.conf
sudo systemctl restart apache2
```

<img width="777" height="248" alt="Sivuston aktivointi" src="https://github.com/user-attachments/assets/ec38b962-213b-46c3-9efa-0215b675dfea" />

**02:25** – Kokeilin selaimella, mutta sain virheen "Forbidden". Apache ei päässyt lukemaan kotihakemistoani, koska kotihakemistolla ja public_html:llä ei ollut execute-oikeuksia:

<img width="524" height="166" alt="Forbidden-virhe" src="https://github.com/user-attachments/assets/a1034fa5-bcd7-4132-be55-fe74579394e9" />

Korjasin asian antamalla execute-oikeudet:

```bash
chmod +x /home/tuomas
chmod +x /home/tuomas/public_html
```

Nyt sivu toimi! Selaimessa näkyi "Tervetuloa Tuomaksen Virtual Host -sivulle!" Se näkyy suoraan osoitteessa `http://64.227.70.95` nimestä riippumatta. Nyt voin muokata kotisivujani normaalina käyttäjänä ilman sudoa ja tiedostot ovat omassa kotihakemistossani.

![Virtual Host toimii](https://github.com/user-attachments/assets/0b4fe39e-f49f-4ee6-bc22-347b863f5b5b)

---

## Lähteet

- Lehto, S. 2022. [Teoriasta käytäntöön pilvipalvelimen avulla (h4)](https://susannalehto.fi/2022/teoriasta-kaytantoon-pilvipalvelimen-avulla-h4/)
- Karvinen, T. 2017. [First Steps on a New Virtual Private Server – an Example on DigitalOcean and Ubuntu 16.04 LTS](https://terokarvinen.com/2017/first-steps-on-a-new-virtual-private-server-an-example-on-digitalocean/)
- Tekstin jäsentelyssä on hyödynnetty Claude Sonnet tekoälyä

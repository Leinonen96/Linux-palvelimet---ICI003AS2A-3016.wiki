# h6 Salataampa

## Tiedot
- **Tekijä:** Tuomas Leinonen
- **Kurssi:** Linux palvelimet 2026
- **Aloitettu:** 01.03.2026 klo 17:30
- **Päättynyt:** 01.03.2026 klo 20:30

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

### x) Lue ja tiivistä
*Tiivistelmäksi riittää muutama ranskalainen viiva per artikkeli.*


#### Let's Encrypt 2024: How It Works

- **Automaattinen toiminta:** Let's Encrypt käyttää ACME-protokollaa (Automated Certificate Management Environment, automaattinen sertifikaattien hallintajärjestelmä), jonka ansiosta HTTPS-palvelimen (suojattu web-yhteys) käyttöönotto ja sertifikaattien hankinta tapahtuu täysin automaattisesti ilman manuaalisia vaiheita.
- **Domain-validointi:** Prosessissa varmistetaan, että sertifikaattia hakeva henkilö todella hallitsee kyseistä verkkotunnusta. Asiakasohjelma vastaa Let's Encryptin antamaan haasteeseen esimerkiksi luomalla tietyn tiedoston palvelimelle tai muokkaamalla DNS-asetuksia (Domain Name System, internetsivujen nimipalvelujärjestelmä).
- **Sertifikaattien elinkaari:** Asiakasohjelma voi pyytää uusia sertifikaatteja, uusia vanhat tai peruuttaa niitä käyttämällä valtuutettua avainparia, joka todistaa käyttöoikeuden.
- **Julkinen kirjanpito:** Kaikki myönnetyt sertifikaatit tallennetaan Certificate Transparency eli CT-lokeihin (julkinen sertifikaattirekisteri), mikä tekee toiminnasta läpinäkyvää ja parantaa turvallisuuden valvontaa.

#### Apache HTTP Server Version 2.4: SSL/TLS Strong Encryption: How-To

- **Peruskäyttöönotto:** SSL/TLS-salaus (Secure Sockets Layer / Transport Layer Security, verkkoliikenteen salaustekniikat) vaatii mod_ssl-moduulin lataamisen, HTTPS-portin 443 kuuntelun sekä VirtualHost-määrittelyn, jossa aktivoidaan SSL ja määritellään sertifikaattitiedostojen polut.
- **Salauksen vahvuus:** SSLCipherSuite-direktiivillä voidaan säätää salausmenetelmien tasoa. Suositeltavaa on sallia vain vahvat algoritmit (esim. HIGH:!aNULL:!MD5), mikä voidaan tehdä joko koko palvelimelle tai hakemistokohtaisesti.
- **OCSP Stapling:** Tämä tekniikka tehostaa sertifikaatin voimassaolon tarkistusta. OCSP (Online Certificate Status Protocol) on tapa tarkistaa onko sertifikaatti yhä voimassa. Palvelin hakee itse OCSP-vastaukset ja lähettää ne asiakkaalle, mikä nopeuttaa yhteyttä ja suojaa käyttäjän yksityisyyttä.
- **Pääsynhallinta:** Apache tukee monipuolista pääsynvalvontaa SSL-yhteyksissä. Voidaan esimerkiksi vaatia asiakassertifikaatteja (SSLVerifyClient require) tai pakottaa HTTPS-yhteys tietyille sivualueille.


### a) Let's
*Hanki ja asenna palvelimellesi ilmainen TLS-sertifikaatti Let's Encryptilta. Osoita, että se toimii.*

#### Esivalmistelut

**17:45** Ennen TLS-sertifikaatin (Transport Layer Security, verkkoliikenteen salaussertifikaatti) hakemista valmistelin palvelimen vastaamaan Let's Encryptin haasteisiin:

**Palomuurin avaus:** Avasin portit 80 (HTTP, tavallinen suojaamaton web-liikenne) ja 443 (HTTPS, salattu web-liikenne), jotta Let's Encryptin ACME-palvelin saa yhteyden ja sivusto toimii salattuna.

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

**Apache-konfiguraation päivitys:** Muokkasin tiedostoa `/etc/apache2/sites-available/tuomas.conf` ja lisäsin `ServerName` sekä `ServerAlias` -direktiivit, jotta Apache osaa vastata oikeilla verkkotunnuksilla.

![Apache ServerName ja ServerAlias konfiguraatio]()
<!-- Image 6: Apache config showing ServerName tuomasleinonen.store and ServerAlias lines -->

#### TLS-sertifikaatin hankinta

**18:00** Asensin Certbot-työkalun ja sen Apache-liitännäisen, joka automatisoi sertifikaatin haun ja asennuksen ACME-protokollan avulla:

```bash
sudo apt-get update
sudo apt-get install certbot python3-certbot-apache
```

Suoritin sertifikaatin hankinnan kaikille kolmelle domainille yhdellä komennolla. Valitsin asennuksen yhteydessä sähköpostitiedotukset ja hyväksyin HTTPS-uudelleenohjauksen (Redirect), joka pakottaa kaiken liikenteen suojattuun yhteyteen.

```bash
sudo certbot --apache -d tuomasleinonen.store -d linux.tuomasleinonen.store -d testi.tuomasleinonen.store
```

![Certbot TLS-sertifikaatin hankinta]()
<!-- Image 7: Terminal showing certbot execution, email entry, and "Congratulations!" message -->

#### Osoitus toimivuudesta

**18:20** Sertifikaatin asennus onnistui ("Congratulations!"). Toimivuus on todennettu seuraavasti:

- **HTTPS-yhteys:** Sivusto latautuu nyt osoitteessa https://tuomasleinonen.store.
- **Turvallisuusindikaattori:** Selaimen osoitepalkissa näkyy "https" ja suojausindikaattori (maapallokuvake), joka vahvistaa yhteyden olevan salattu.
- **Sertifikaatin tiedot:** Certbot tallensi sertifikaatit polkuun `/etc/letsencrypt/live/tuomasleinonen.store/`. Sertifikaatti on voimassa 90 päivää (30.5.2026 asti), ja Certbot on asettanut automaattisen uusimisen taustalle.

![Sivusto HTTPS-yhteydellä selaimessa]()
<!-- Image 5: Browser showing https://tuomasleinonen.store with lock icon -->


### b) A-rating (Päivitetty: A+)
*Testaa oma sivusi TLS jollain yleisellä laadunvarmistustyökalulla, esim. SSLLabs.*

**18:30** Testasin palvelimen https://tuomasleinonen.store suojauksen tason Qualys SSL Labs -palvelulla (ilmainen verkkopalvelu TLS-turvallisuuden testaamiseen).

#### Ensimmäinen testi: Arvosana A

**18:35** Alkuperäinen testi antoi sivustolleni arvosanan **A**. Testissä kävi ilmi seuraavaa:

- **Protokollat:** TLS 1.2 ja TLS 1.3 ovat käytössä, vanhat turvattomat protokollat (SSL/TLS 1.0/1.1) on poistettu.
- **Forward Secrecy:** Käytössä. Tämä tarkoittaa että yksittäiset istunnot pysyvät suojattuina, vaikka palvelimen pääavain paljastuisi myöhemmin.
- **Vahvat salausalgoritmit:** Käytössä modernit cipher suites (salausmenetelmät) kuten TLS_AES_256_GCM_SHA384.

![SSL Labs A-arvosana](uploaded file image_b0277e.png)

#### Parannustyö: HSTS-käyttöönotto

**18:45** Päätin parantaa turvallisuutta maksimitasolle ottamalla käyttöön HSTS-suojauksen (HTTP Strict Transport Security, pakollinen HTTPS-käyttö). HSTS pakottaa selaimen käyttämään aina suojattua HTTPS-yhteyttä sivustoon, mikä estää mahdolliset välimiesyökkäykset joissa hyökkääjä yrittää ohjata liikenteen suojaamattoman yhteyden kautta.

**Toteutus:**

Aktivoin Apachen `headers`-moduulin:

```bash
sudo a2enmod headers
```

Lisäsin HSTS-headerin SSL-konfiguraatiotiedostoon `/etc/apache2/sites-available/tuomas-le-ssl.conf`:

```apache
Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
```

**HSTS-parametrien selitys:**
- `max-age=63072000`: HSTS on voimassa 2 vuotta (sekunteina)
- `includeSubDomains`: Suojaus kattaa kaikki alidomainit
- `preload`: Sivusto voidaan lisätä selainten HSTS-preload-listalle

Käynnistin Apachen uudelleen muutosten voimaansaattamiseksi:

```bash
sudo systemctl restart apache2
```

![HSTS header konfiguraatiotiedostossa]()

![HSTS-konfigurointi terminaalissa]()

#### Lopputulos: Arvosana A+

**19:15** Uusi testi vahvisti turvallisuuden parantuneen maksimitasolle. SSL Labs antoi nyt arvosanan **A+**.

![SSL Labs A+ -arvosana HSTS:n kanssa](uploaded file image_afa75e.png)

**Keskeiset havainnot:**

- **HSTS:** Käytössä pitkällä kestolla, joka oli edellytys A+ -arvosanalle.
- **TLS 1.3:** Täysi tuki nykyaikaisimmalle salausprotokollalle.
- **EC 256 bits sertifikaatti:** Moderni elliptisen käyrän sertifikaatti (Elliptic Curve), joka on kevyempi mutta yhtä turvallinen kuin perinteiset RSA-sertifikaatit (Rivest-Shamir-Adleman, vanhempi salausmenetelmä).


### c) Vapaaehtoinen: Weppilomake ja liikenteen sieppaus
*Tee weppilomake, jossa on käyttäjätunnus ja salasana. Käytä salaamatonta http-yhteyttä. Sieppaa liikennettä. Mitä havaitset? Mitä vaikutuksia tällä on tietoturvaan?*

**19:30** Halusin nähdä käytännössä, miksi aiemmissa kohdissa tehty TLS-salaus on niin tärkeä. Testasin siis tahallisesti turvattoman yhteyden.

#### 1. Testiympäristön valmistelu

**19:35** Loin palvelimelle yksinkertaisen HTML-lomakkeen (`login.html` polkuun `~/public_html/`), joka sisältää tekstikentän käyttäjätunnukselle ja salasanakentän. Lomake on otsikoltaan "Kirjaudu sisään (VAARA: Suojaamaton)" varoittaen suojaamattomuudesta. Koska palvelimellani on käytössä HSTS, selain pakottaa HTTPS-yhteyden domain-nimeä käytettäessä. Testasin sieppausta siksi suoraan palvelimen IP-osoitteen (64.227.70.95, palvelimen numeerinen verkko-osoite) kautta, jolloin liikenne kulkee suojaamattomana HTTP-portissa 80.

#### 2. Liikenteen sieppaus (ngrep)

**19:40** Käytin liikenteen seuraamiseen `ngrep`-työkalua. Ensin asensin sen palvelimelle:

```bash
sudo apt-get update && sudo apt-get install -y ngrep
```

Tämän jälkeen käynnistin liikenteen kuuntelun. Komento kuuntelee kaikkea porttiin 80 saapuvaa liikennettä ja näyttää sen ihmisluettavassa muodossa:

```bash
sudo ngrep -d any -W byline port 80
```

Työkalu alkoi kuunnella kaikilla verkkorajapinnoilla (`interface: any`) ja suodattaa HTTP-liikennettä (`filter: ( port 80 )`).

#### 3. Tiedon lähettäminen

**19:50** Kun `ngrep` oli käynnissä palvelimella ja kuunteli liikennettä, siirryin isäntäkoneeni (Windows 11) komentoriville. Simuloin kirjautumisen lähettämällä POST-pyynnön (HTTP-protokollan tapa lähettää lomakedata) palvelimen IP-osoitteeseen. Pyyntö sisälsi käyttäjätunnuksen `tuomas` ja salasanan `SalainenSalasana123`:

```bash
curl -d "username=tuomas&password=SalainenSalasana123" http://64.227.70.95/login.html
```

![Tietojen lähettäminen curl-komennolla IP-osoitteeseen](uploaded file image_af4244.png)

#### 4. Havainnot

Heti kun lähetin tiedot, ne ilmestyivät palvelimen päätteelle ngrep-tulosteeseen täysin selväkielisinä.

![ngrep-sieppaus, jossa näkyy käyttäjätunnus ja salasana selväkielisenä](uploaded file image_af4261.png)

**Mitä näkyy sieppauksessa:**

- **POST-pyyntö:** Pyyntö kohteeseen `/login.html`, joka sisältää lomakkeen tiedot.
- **Host-header:** Näkyy kohdepalvelimen IP-osoite `64.227.70.95`.
- **User-Agent:** Paljastaa että liikenne tulee curl-työkalusta (`curl/8.13.0`). Tästä näkee myös käytettävän selaimen tai työkalun.
- **Payload:** Viestin rungossa näkyy täysin selväkielisenä `username=tuomas&password=SalainenSalasana123`. Salasana on siis luettavissa sellaisenaan.
- **Palvelimen vastaus:** `HTTP/1.1 200 OK` sekä koko lomakkeen HTML-koodi, mukaan lukien otsikko "Kirjaudu sisään (VAARA: Suojaamaton)".

#### 5. Vaikutukset tietoturvaan

Tämä oli todella pelottava oivallus. Ilman salausta tilanne on vakava:

- **Salakuuntelu:** Kuka tahansa verkkoliikenteen välissä oleva taho voi lukea käyttäjän salasanat. Esimerkiksi julkisen Wi-Fin ylläpitäjä, internet-operaattori tai hyökkääjä samassa lähiverkossa näkee kaiken. Käyttäjä ei huomaa mitään.

- **Identiteettivarkaus:** Koska salasana siirtyy kuin avoin postikortti, hyökkääjä voi varastaa sen ja kirjautua käyttäjän nimissä palveluun.

- **HSTS ja HTTPS ovat välttämättömiä:** Tämä koe osoitti selkeästi, miksi kohdissa a) ja b) tehty työ oli tärkeää. HTTPS-yhteydellä ngrep-tulosteessa näkyisi vain salattua sotkua, josta salasanaa ei voisi erottaa.

#### 6. Varmistus: HSTS estää ongelman

**20:15** Halusin varmistaa, että kohdan b) aikana käyttöönottamani HSTS todella suojaa käyttäjiä. Testasin palvelimen vastauksen curl-komennolla:

```bash
curl -I https://tuomasleinonen.store
```

![curl -I -testi näyttää HSTS-otsikon]()

Testi vahvistaa, että palvelin lähettää oikean HSTS-otsikon (`Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`). Yhdistettynä TLS 1.3 -salaukseen tämä estää kohdassa c) havaitun tietojen sieppauksen kahdella tavalla:

1. **Salaus tekee tiedoista luettamatonta:** Vaikka joku kuuntelisi liikennettä, hän näkisi vain satunnaista dataa. Salasanaa ei voi lukea.

2. **HSTS varmistaa salatun yhteyden:** Selain ei koskaan edes yritä suojaamatonta HTTP-yhteyttä, joten "postikortti-tilannetta" ei pääse syntymään. Kaikki liikenne kulkee pakotetusti HTTPS:n kautta.

Näiden suojausten ansiosta palvelimeni täyttää nykyaikaiset tietoturvavaatimukset ja sai SSL Labsin A+ -arvosanan.
<img width="1064" height="845" alt="certbotInstall" src="https://github.com/user-attachments/assets/a23cad86-44ee-480d-9baf-f927f2ff252d" />
<img width="685" height="365" alt="serverName%Alias" src="https://github.com/user-attachments/assets/3084bdc2-04ea-485a-b30f-762d62fe0d07" />
<img width="665" height="160" alt="httpS_Secure" src="https://github.com/user-attachments/assets/ef173c0b-11d2-4d26-9b34-f6fdec227a5a" />
<img width="1090" height="1834" alt="Qualys_SSL_Report" src="https://github.com/user-attachments/assets/bd9e9270-ae06-4a5d-bdfd-a49dd22dec11" />
<img width="890" height="100" alt="StrictHeader" src="https://github.com/user-attachments/assets/9744531f-819e-4701-9d0f-0a99537e78f8" />
<img width="1092" height="688" alt="A+" src="https://github.com/user-attachments/assets/e22341a1-7142-4321-bc3e-5ccdc065b03e" />
<img width="1066" height="233" alt="headerCode" src="https://github.com/user-attachments/assets/cfc3c8ec-a2c2-4bfc-b131-856c44d7596d" />
<img width="604" height="212" alt="suojaamatonHTML" src="https://github.com/user-attachments/assets/8b8b478f-d9bd-4c2d-a1ba-943e3afe427a" />
<img width="880" height="889" alt="ngrep" src="https://github.com/user-attachments/assets/e998e24b-aa04-4f51-8a31-fade2003e08b" />
<img width="1000" height="669" alt="install_ngrep" src="https://github.com/user-attachments/assets/8691c979-60d5-40b1-8eef-293ac9b08ef8" />
<img width="658" height="215" alt="curlToMySecureSite" src="https://github.com/user-attachments/assets/488f1a0c-8eab-4060-b8b2-c9f54e1fa59d" />

# h3: Hello Web Server

**Tekijä:** Tuomas Leinonen  
**Päivämäärä:** 02.02.2026  
**Kurssi:** Linux palvelimet 2026

## Ympäristö

### Isäntäkone (Host)
- Windows 11 Pro
- Intel i9-10900K CPU
- 64 GB RAM
- NVIDIA RTX 4080 SUPER

### Virtuaalikone (Guest)
- Debian 13 (64-bit)
- 8192 MB RAM
- 5 CPU-ydintä
- 60 GB VDI-levy

**Aika:** Raportointi aloitettu 02.02.2026, 02:30

---

## x) Lue ja tiivistä

**Apache HTTP Server dokumentaatio:**

- **IP vs. Nimi:** IP-pohjaisessa isännöinnissä jokainen sivusto vaatii oman IP-osoitteen. Nimipohjaisessa isännöinnissä useat sivustot jakavat yhden IP:n, ja palvelin päättelee oikean sivuston selaimen lähettämän Host-otsikon perusteella.

- **Valintajärjestys:** Palvelin etsii ensin parhaan IP-osuman. Jos useampi virtuaalipalvelin täsmää samaan IP:hen ja porttiin, Apache vertaa pyynnön nimeä ServerName- ja ServerAlias-asetuksiin.

- **Oletussivusto:** Jos pyyntö ei vastaa mitään määritettyä nimeä, Apache tarjoilee konfiguraatiossa ensimmäisenä listatun virtuaalipalvelimen sisällön.

---

## a) Testaa, että weppipalvelimesi vastaa localhost-osoitteesta

*Asenna Apache-weppipalvelin, jos se ei ole jo asennettuna.*

**02:51** – Tarkistin aluksi Apachen asennuksen tilan ja yritin asennusta varmuuden vuoksi.

```bash
sudo apt-get update
sudo apt-get install -y apache2
```

**Havainto:** Järjestelmä ilmoitti, että Apache on jo asennettuna ja uusimmassa versiossa (`apache2 is already the newest version (2.4.66-1~deb13u1)`).

Tarkistin palvelun tilan systemctl-komennolla:

```bash
systemctl status apache2
```

**Havainto:** Palvelu on ollut aktiivinen ja käynnissä jo viisi päivää (`Active: active (running) since Tue 2026-01-27`).

Lopuksi testasin palvelimen vastauksen curl-työkalulla:

```bash
curl -I localhost
```

**Tulos:** Palvelin vastasi `HTTP/1.1 200 OK`. Eli weppipalvelin on pystyssä ja kuuntelee pyyntöjä oikein.

<img width="892" height="744" alt="image" src="https://github.com/user-attachments/assets/b704d9b9-f54a-4fcc-9f6b-90936ef49825" />

---

## b) Etsi lokista rivit, jotka syntyvät, kun lataat omalta palvelimeltasi yhden sivun

*Analysoi rivit (eli selitä yksityiskohtaisesti jokainen kohta ja numero, etsi tarvittaessa lähteitä).*

**03:05** - `access.log` sisälsi vain vanhoja merkintöjä tammikuulta. Huomasin `sudo ls`-komennolla, että hakemistossa oli myös tiedosto `other_vhosts_access.log`.

Löysin lopulta oikean, tuoreen lokirivin komennolla:

```bash
sudo tail -n 1 /var/log/apache2/other_vhosts_access.log
```
<img width="1130" height="195" alt="image-1" src="https://github.com/user-attachments/assets/4066506d-2b0f-4008-ab93-56fb6227b600" />

### Lokirivin analyysi

```
tuomas.example.com:80 ::1 - - [02/Feb/2026:03:09:42 +0200] "GET / HTTP/1.1" 200 293 "-" "curl/8.14.1"
```

| Kenttä | Arvo | Selitys |
|--------|------|---------|
| Virtuaalipalvelin | `tuomas.example.com:80` | Kertoo, mihin nimenomaiseen virtuaalipalvelimeen pyyntö kohdistui. Tämä kenttä näkyy vain other_vhosts-lokeissa. |
| Asiakkaan IP | `::1` | Pyynnön tekijän osoite. `::1` on IPv6-versio osoitteesta 127.0.0.1 (localhost). |
| Identd & User | `- -` | RFC 1413 -tunniste ja HTTP-käyttäjänimi. Nykyään lähes aina tyhjiä (viiva). |
| Aikaleima | `[02/Feb/2026:03:09:42 +0200]` | Milloin pyyntö vastaanotettiin. `+0200` on aikavyöhyke (EET). |
| HTTP-pyyntö | `"GET / HTTP/1.1"` | Käytetty metodi (GET), polku (/ eli etusivu) ja protokollaversio (HTTP/1.1). |
| Statuskoodi | `200` | Onnistuminen. Palvelin löysi resurssin ja pystyi palvelemaan sen. |
| Koko | `293` | Palvelimen lähettämän datan määrä tavuina. |
| Referer | `"-"` | Sivusto, jolta tälle sivulle tultiin. Viiva tarkoittaa suoraa pyyntöä (kuten curl). |
| User-Agent | `"curl/8.14.1"` | Kertoo millä ohjelmalla sivu ladattiin. |

Lokin analysointi osoitti, että vaikka palvelin vastaa osoitteessa localhost, Apache tunnistaa pyynnön kuuluvan virtuaalipalvelimelle tuomas.example.com, jonka olin tehnyt viimme luennolla, kun säätelin omiani ja kirjaa sen siksi erilliseen lokiin. Statuskoodi 200 vahvistaa, että yhteys toimii ja palvelin löytää DocumentRoot-hakemistoon määritellyn tiedoston.

---

## c) Etusivu uusiksi

*Tee uusi name based virtual host. Sivun tulee näkyä suoraan palvelimen etusivulla http://localhost/. Sivua pitää pystyä muokkaamaan normaalina käyttäjänä, ilman sudoa. Tee uusi, laita vanhat pois päältä. Uusi sivu on hattu.example.com, ja tämän pitää näkyä: asetustiedoston nimessä, asetustiedoston ServerName-muuttujassa sekä etusivun sisällössä (esim title, h1 tai p).*

**03:25** – Aloitin uuden virtuaalipalvelimen pystytyksen. Tavoitteena on, että uusi sivu kaappaa localhost-osoitteen hallinnan.

### 1. Luodaan hakemisto ja etusivu

```bash
mkdir -p ~/publicsites/hattu.example.com
micro ~/publicsites/hattu.example.com/index.html
```

Loin HTML-sivun, jossa "hattu.example.com" näkyy sekä `<title>`-elementissä että sivun `<h1>`-otsikossa tehtävänannon mukaisesti.

<img width="604" height="207" alt="image-4" src="https://github.com/user-attachments/assets/0a5857be-1054-42c2-9a74-5eaf624b48b6" />

### 2. Luodaan Apache-konfiguraatio

Palvelin vaatii `.conf`-tiedoston, jossa määritellään palvelimen nimi ja tiedostojen sijainti.

**Konfiguraation keskeiset kohdat:**

- **ServerName:** Määrittää virtuaalipalvelimen ensisijaisen nimen.
- **ServerAlias:** Sallii palvelimen vastaavan myös localhost-pyyntöihin.
- **DocumentRoot:** Osoittaa hakemistoon, jossa sivuston tiedostot sijaitsevat.
- **Directory:** Antaa Apachelle luvan lukea kotihakemistossa sijaitsevia tiedostoja.
- **ErrorLog:** Määrittää tiedoston, johon Apache tallentaa vain tähän nimenomaiseen virtuaalipalvelimeen liittyvät virheilmoitukset.
- **CustomLog:** Määrittää tiedoston, johon tallentuvat kaikki onnistuneet pyynnöt eli kuka kävi ja mitä latas.

```bash
sudo micro /etc/apache2/sites-available/hattu.example.com.conf
```

Konfiguraatiotiedoston nimi on `hattu.example.com.conf` ja sen ServerName-direktiivi on asetettu arvoon `hattu.example.com`.

<img width="719" height="284" alt="image-5" src="https://github.com/user-attachments/assets/59d4c1a7-eef6-4fb2-be1f-7da04a76bcc7" />

### 3. Aktivoidaan uusi sivusto

Sammutin aiemmat konfiguraatiot ja otin uuden hattu-sivuston käyttöön:

```bash
sudo a2dissite 000-default.conf
sudo a2dissite tuomas.conf
sudo a2ensite hattu.example.com.conf
sudo systemctl reload apache2
```

Testaus:

```bash
curl localhost
```

<img width="1141" height="804" alt="image-7" src="https://github.com/user-attachments/assets/142f08c3-57b8-47ae-b625-bcc2aca1ae33" />

### 4. Merkistökoodauksen korjaus

**03:55** - Huomasin selaimessa, että ääkköset eivät näkyneet oikein puuttuvan merkistökoodauksen vuoksi.

Tein korjaukset HTML-koodiin lisäämällä UTF-8 merkistöasetuksen, jotta sivu on validia HTML5-koodia:

```bash
micro ~/publicsites/hattu.example.com/index.html
```

<img width="571" height="253" alt="image-8" src="https://github.com/user-attachments/assets/b5f4b334-68a5-4100-a613-fe6c65ef255d" />

**Tulos:** Sivu näkyy nyt oikein merkistökoodauksen kanssa.

<img width="832" height="319" alt="image-9" src="https://github.com/user-attachments/assets/2c71da53-0de4-4079-8a3b-dd71d889d3ed" />

---

## e) Tee validi HTML5 sivu

Tein validin HTML5-sivun jo edellisessä kohdassa, kun korjasin merkistökoodauksen.

---

## f) Anna esimerkit 'curl -I' ja 'curl' -komennoista

*Selitä 'curl -I' muutamasta näyttämästä response header, mitä ne tarkoittavat.*

**04:27** - Käytin curl-komentoa (Client URL) testatakseni palvelimen toimintaa suoraan komentoriviltä. Se näyttää raakadatan ilman selaimen tekemiä automaattisia tulkintoja.

### curl - Hae koko sisältö

Komento hakee ja tulostaa tiedoston koko sisällön:

```bash
curl localhost
```

### curl -I - Hae vain headerit

`-I` pyytää palvelimelta vain vastauksen headers ilman itse sisältöä:

```bash
curl -I localhost
```

### Response Header -analyysi

Analysoin vastauksesta seuraavat keskeiset rivit:

- **HTTP/1.1 200 OK:** Statusrivi, joka kertoo protokollan (HTTP 1.1) ja tilakoodin. 200 OK tarkoittaa, että pyyntö onnistui ja palvelin tarjoili pyydetyn resurssin.

- **Server: Apache/2.4.66 (Debian):** Kertoo käytetyn verkkopalvelinohjelmiston ja käyttöjärjestelmän version.

- **Last-Modified: Mon, 02 Feb 2026 01:57:23 GMT:** Kertoo tarkan ajan, jolloin palvelimella olevaa tiedostoa on viimeksi muokattu.

- **Content-Length: 237:** Ilmoittaa lähetettävän sisällön koon tavuina.

- **Content-Type: text/html:** Kertoo selaimelle tai asiakasohjelmalle, että kyseessä on HTML-dokumentti.

<img width="674" height="457" alt="image-10" src="https://github.com/user-attachments/assets/100ec150-e36b-4a3c-af0d-6fc4151d6e32" />



---

## Lähteet

- Karvinen, T. 2026. Linux Palvelimet 2026 alkukevät. https://terokarvinen.com/linux-palvelimet/
- Apache HTTP Server. [Name-based Virtual Host Support](https://httpd.apache.org/docs/2.4/vhosts/name-based.html)
- Karvinen, T. 2018. [Name Based Virtual Hosts on Apache – Multiple Websites to Single IP Address](https://terokarvinen.com/2018/04/10/name-based-virtual-hosts-on-apache-multiple-websites-to-single-ip-address/)
- Apache HTTP Server. [Log Files](https://httpd.apache.org/docs/2.4/logs.html)
- Apache HTTP Server. [mod_log_config](https://httpd.apache.org/docs/2.4/mod/mod_log_config.html)
- Tekstin jäsentelyssä on hyödynnetty Claude Sonnet tekoälyä
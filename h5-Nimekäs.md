# h5 Nimekäs

## Tiedot
- **Tekijä:** Tuomas Leinonen
- **Kurssi:** Linux palvelimet 2026
- **Aloitettu:** 22.02.2026 klo 22:00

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

### a) Nimi
*Julkinen nimi osoittamaan omaan koneeseen.*

**22:17** Rekisteröin verkkotunnuksen **tuomasleinonen.store** NameCheap-palvelusta.

- Valitsin `.store`-päätteen koska se oli halvin vaihtoehto (1.18€ yhteensä)
- Palveluntarjoaja: NameCheap

Lisäsin A-tietueen osoittamaan DigitalOcean-palvelimeni IP-osoitteeseen (64.227.70.95). Testasin selaimella että domain toimii.

![tuomasleinonen.store selaimessa](https://github.com/user-attachments/assets/94f54a8f-ac94-4d64-9fb1-b9acb89f14be)

### b) Alidomain
*Kaksi uutta alidomainia omaan koneeseen.*

**22:34** Aloitin alidomainien määrityksen ja loin kaksi alidomainia.

| Type | Host | Value | TTL |
|------|------|-------|-----|
| A Record | @ | 64.227.70.95 | Automatic |
| A Record | linux | 64.227.70.95 | Automatic |
| CNAME Record | testi | tuomasleinonen.store. | Automatic |

![NameCheap DNS-asetukset](https://github.com/user-attachments/assets/62f8c8de-b6d7-4453-bab3-3dd9f359def7)

**Tulkinta:**

- **A Record (@)** Päädomain tuomasleinonen.store osoittaa suoraan palvelimen IP-osoitteeseen.
- **A Record (linux)** Alidomain linux.tuomasleinonen.store osoittaa samaan IP-osoitteeseen.
- **CNAME Record (testi)** Alidomain testi.tuomasleinonen.store toimii aliaksena päädomainille. Jos IP-osoite muuttuu, riittää päivittää vain päädomainin A-tietue.

Testasin molemmat alidomainit selaimella ja ne avaavat saman sivun kuin päädomain.

![linux.tuomasleinonen.store selaimessa](https://github.com/user-attachments/assets/cccac976-5693-4d85-8b05-1a18ede8211f)

![testi.tuomasleinonen.store selaimessa](https://github.com/user-attachments/assets/b82ffc35-a56e-4860-a981-1564383a2b87)


### c) DNS-tietojen tutkiminen
*host ja dig -komentojen käyttö.*

**23:12** Kun yritin ajaa `dig`-komentoa huomasin ettei sitä ollut asennettu Debianin minimiasennuksessa. Asensin dnsutils-paketin:

```bash
sudo apt-get update
sudo apt-get install -y dnsutils
```

![host ja dig command not found](https://github.com/user-attachments/assets/57cf15b6-2ccf-42b5-b36a-1c3177a0180a)

Perehdyin työkalujen toimintaan konsultoimalla niiden ohjekirjoja (`man host` ja `man dig`).

- **host** Man-sivun mukaan työkalu on tarkoitettu yksinkertaiseksi käyttöliittymäksi DNS-hakuihin. `host` on optimoitu ihmisluettavuuteen kun taas `dig` on tarkoitettu tarkempaan vianetsintään.
- **dig** Ohjekirja selitti tarkasti `dig`-tulosteen eri osiot. Man-sivun mukaan `ra` (Recursion Available) tarkoittaa että nimipalvelin tuki rekursiivisia hakuja. `dig` näyttää oletuksena QUESTION, ANSWER, AUTHORITY ja ADDITIONAL -sektiot jotka muodostavat täydellisen DNS-vastauksen.

Tutkin DNS-tietoja kahdella eri työkalulla. `host`-komento antaa pelkistetyn vastauksen ja `dig`-komento näyttää koko nimipalvelimen lähettämän teknisen vastauksen.

#### 1. Oma domain: tuomasleinonen.store

**23:41** Ajoin komennot omalle domainilleni ja sen alidomaineille. Vertasin tuloksia NameCheap-hallintapaneelissa tekemiini asetuksiin.

**Komennot:**
```bash
host tuomasleinonen.store
dig tuomasleinonen.store
host linux.tuomasleinonen.store
dig linux.tuomasleinonen.store
host testi.tuomasleinonen.store
dig testi.tuomasleinonen.store
```

![host ja dig tuomasleinonen.store](https://github.com/user-attachments/assets/b2e3dd64-adb4-41b0-90ef-a9caa66b1a11)

![host ja dig linux.tuomasleinonen.store](https://github.com/user-attachments/assets/f1e4e1a4-5430-493e-bada-857626de12a0)

![host ja dig testi.tuomasleinonen.store](https://github.com/user-attachments/assets/1e5c852f-3c3d-4d36-9865-6c50ba78c40f)

**Analyysi:**

- **Päädomain ja linux-alidomain** Molemmat antoivat vastauksena suoran A-tietueen ja IP-osoitteen 64.227.70.95. Tämä vastaa hallintapaneelin asetuksia.
- **testi-alidomain (CNAME)** `host`-komento ilmoitti nimen olevan alias (`is an alias for tuomasleinonen.store`). `dig`-vastauksen ANSWER SECTION sisälsi kaksi riviä. Ensin CNAME-tietueen ja sitten sen osoittaman A-tietueen. Tämä vahvistaa että CNAME toimii nimipohjaisena aliaksena.
- **Haastavat kentät (dig)** `dig`-vastauksessa näkyi Header-osio. Flagit `qr rd ra` kertoivat kyselyn onnistuneen ja palvelimen tukeneen rekursiota. Authority-kenttä oli 0 koska vastaus tuli rekursiiviselta välityspalvelimelta eikä suoraan nimen omalta nimipalvelimelta.

#### 2. Pienempi organisaatio: linux.fi

**00:05** Tutkin linux.fi-sivustoa nähdäkseni miltä tyypillisen yhteisön tai pienyrityksen DNS-rakenne näyttää.

**Komennot:**
```bash
host linux.fi
dig linux.fi
```

![host ja dig linux.fi](https://github.com/user-attachments/assets/bdfaf184-a88c-42a8-a9bf-bf2e9f4eb054)

**Analyysi:**

- **TTL (Time To Live)** `dig`-vastaus antoi TTL-arvoksi 14400 eli 4 tuntia. Korkea TTL kertoo että osoitetiedot muuttuvat harvoin.
- **MX-tietue** `host`-komento paljasti että sähköpostit ohjataan mail.mpoli.fi-palvelimelle.
- **Yksinkertaisuus** Toisin kuin suuret palvelut, linux.fi antoi vain yhden IPv4-osoitteen (188.165.142.92).

#### 3. Suuri palvelu: google.com

**00:30** Google käyttää DNS-järjestelmää globaaliin kuormantasaukseen. Tämä näkyy selvästi tuloksissa.

**Komennot:**
```bash
host google.com
dig google.com
```

![host ja dig google.com](https://github.com/user-attachments/assets/48b82fdb-f6f9-4a77-b0a7-de034c73e2a7)

**Analyysi:**

- **TTL-vertailu** Googlen TTL oli kyselyhetkellä vain 183 sekuntia. Lyhyt TTL mahdollistaa liikennejärjestelyjen muuttamisen lähes reaaliajassa.
- **Kuormantasaus** Peräkkäiset kyselyt antoivat eri IP-osoitteita kuten 172.217.23.238 ja 172.217.168.238. Tämä todistaa Round Robin DNS:n käytön eli että nimipalvelin palauttaa useita IP-osoitteita vuorotellen. Kun käyttäjä tekee DNS-kyselyn, palvelin antaa yhden osoitteen listasta. Seuraavalla kyselyllä voi tulla eri osoite. Liikenne jakautuu useille palvelimille ja kuormaa voidaan tasata automaattisesti.
- **IPv6** Googlella on käytössään AAAA-tietue eli IPv6. Tämä näkyi `host`-komennon tulosteessa.


---

## Lähteet

- Karvinen, T. 2026. Linux Palvelimet 2026 alkukevät. https://terokarvinen.com/linux-palvelimet/
- NameCheap. [How to connect a domain to a server or hosting](https://www.namecheap.com/support/knowledgebase/article.aspx/9837/46/how-to-connect-a-domain-to-a-server-or-hosting/)
- NameCheap. [How to register a domain name](https://www.namecheap.com/support/knowledgebase/article.aspx/10072/35/how-to-register-a-domain-name/)
- PhoenixNAP. [Linux dig Command Examples](https://phoenixnap.com/kb/linux-dig-command-examples)
- DNSimple. [Differences between A and CNAME records](https://support.dnsimple.com/articles/differences-a-cname-records/)
- Wikipedia. [Round-robin DNS](https://en.wikipedia.org/wiki/Round-robin_DNS)
- Tekstin jäsentelyssä on hyödynnetty Claude tekoälyä

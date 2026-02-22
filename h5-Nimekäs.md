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

![tuomasleinonen.store selaimessa](KUVA_DOMAIN_PLACEHOLDER)

### b) Alidomain
*Kaksi uutta alidomainia omaan koneeseen.*

**22:34** Aloitin alidomainien määrityksen ja loin kaksi alidomainia.

| Type | Host | Value | TTL |
|------|------|-------|-----|
| A Record | @ | 64.227.70.95 | Automatic |
| A Record | linux | 64.227.70.95 | Automatic |
| CNAME Record | testi | tuomasleinonen.store. | Automatic |

![NameCheap DNS-asetukset](KUVA1_PLACEHOLDER)

**Tulkinta:**

- **A Record (@)** Päädomain tuomasleinonen.store osoittaa suoraan palvelimen IP-osoitteeseen.
- **A Record (linux)** Alidomain linux.tuomasleinonen.store osoittaa samaan IP-osoitteeseen.
- **CNAME Record (testi)** Alidomain testi.tuomasleinonen.store toimii aliaksena päädomainille. Jos IP-osoite muuttuu, riittää päivittää vain päädomainin A-tietue.

Testasin molemmat alidomainit selaimella ja ne avaavat saman sivun kuin päädomain.

![linux.tuomasleinonen.store selaimessa](KUVA_LINUX_SUBDOMAIN_PLACEHOLDER)

![testi.tuomasleinonen.store selaimessa](KUVA_TESTI_SUBDOMAIN_PLACEHOLDER)

### c) DNS-tietojen tutkiminen
*host ja dig -komentojen käyttö.*

**23:12** Kun yritin ajaa `dig`-komentoa huomasin ettei sitä ollut asennettu Debianin minimiasennuksessa. Asensin dnsutils-paketin:

```bash
sudo apt-get update
sudo apt-get install -y dnsutils
```

![host ja dig command not found](KUVA2_PLACEHOLDER)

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

![host ja dig tuomasleinonen.store](KUVA3_PLACEHOLDER)

![host ja dig linux.tuomasleinonen.store](KUVA4_PLACEHOLDER)

![host ja dig testi.tuomasleinonen.store](KUVA5_PLACEHOLDER)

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

![host ja dig linux.fi](KUVA6_PLACEHOLDER)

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

![host ja dig google.com](KUVA7_PLACEHOLDER)

**Analyysi:**

- **TTL-vertailu** Googlen TTL oli kyselyhetkellä vain 183 sekuntia. Lyhyt TTL mahdollistaa liikennejärjestelyjen muuttamisen lähes reaaliajassa.
- **Kuormantasaus** Peräkkäiset kyselyt antoivat eri IP-osoitteita kuten 172.217.23.238 ja 172.217.168.238. Tämä todistaa Round Robin DNS:n käytön.
- **IPv6** Googlella on käytössään AAAA-tietue eli IPv6. Tämä näkyi `host`-komennon tulosteessa.


---

## Lähteet

- NameCheap. [How to connect a domain to a server or hosting](https://www.namecheap.com/support/knowledgebase/article.aspx/9837/46/how-to-connect-a-domain-to-a-server-or-hosting/)
- NameCheap. [How to register a domain name](https://www.namecheap.com/support/knowledgebase/article.aspx/10072/35/how-to-register-a-domain-name/)
- PhoenixNAP. [Linux dig Command Examples](https://phoenixnap.com/kb/linux-dig-command-examples)
- DNSimple. [Differences between A and CNAME records](https://support.dnsimple.com/articles/differences-a-cname-records/)
- Tekstin jäsentelyssä on hyödynnetty Claude tekoälyä

<img width="662" height="155" alt="image9" src="https://github.com/user-attachments/assets/94f54a8f-ac94-4d64-9fb1-b9acb89f14be" />
<img width="1097" height="328" alt="image2" src="https://github.com/user-attachments/assets/62f8c8de-b6d7-4453-bab3-3dd9f359def7" />
<img width="731" height="227" alt="image3" src="https://github.com/user-attachments/assets/57cf15b6-2ccf-42b5-b36a-1c3177a0180a" />
<img width="661" height="168" alt="image10" src="https://github.com/user-attachments/assets/cccac976-5693-4d85-8b05-1a18ede8211f" />
<img width="660" height="156" alt="image11" src="https://github.com/user-attachments/assets/b82ffc35-a56e-4860-a981-1564383a2b87" />
<img width="731" height="227" alt="image3" src="https://github.com/user-attachments/assets/848c4d0b-d4a3-41fb-ab78-e95291f2ea69" />
<img width="690" height="513" alt="image4" src="https://github.com/user-attachments/assets/7ae7ab89-542a-47ff-84d7-8ba643158e5a" />
<img width="641" height="430" alt="image5" src="https://github.com/user-attachments/assets/214e70ef-1bb1-44e4-9b89-d92a8cdb2e5c" />
<img width="715" height="556" alt="image6" src="https://github.com/user-attachments/assets/996de44e-6a89-4b49-b54c-434a752dfecf" />
<img width="635" height="443" alt="image7" src="https://github.com/user-attachments/assets/462f93ac-10f0-4298-92f6-a4f58f4feb58" />
<img width="627" height="482" alt="image8" src="https://github.com/user-attachments/assets/8b4303df-3ea8-464b-b9ed-a125ef029661" />

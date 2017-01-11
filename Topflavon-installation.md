_Ez a dokumentum a Topflavon alkalmazás kiszolgálójának adminisztrációját írja le._

## DNS konfiguráció

### NS Rekordok

| Név | Prioritás | TTL | Típus | Adat |	
| :-- | :-- | :-- | :-- | :-- |		
| topflavon.net | 0 | 86400 | NS | ns1.box.topflavon.net | 
| topflavon.net | 0 | 86400 | NS | ns2.box.topflavon.net | 

A Rekordok

| Név | Prioritás | TTL | Típus | Adat |	
| :-- | :-- | :-- | :-- | :-- |		
| www.topflavon.net | 0 | 3600 | A | 185.51.67.30 | 
| box.topflavon.net | 0 | 3600 | A | 185.51.67.30 | 
| topflavon.net | 0 | 3600 | A | 185.51.67.30 | 

### MX Rekordok

| Név | Prioritás | TTL | Típus | Adat |	
| :-- | :-- | :-- | :-- | :-- |		
| topflavon.net | 10 | 3600 | MX | box.topflavon.net. | 
| box.topflavon.net | 10 | 3600	MX | box.topflavon.net. | 
| www.topflavon.net | 10 | 3600	MX | box.topflavon.net. | 

### TXT Rekordok

| Név | Prioritás | TTL | Típus | Adat |	
| :-- | :-- | :-- | :-- | :-- |	
| topflavon.net | 0 | 3600 | TXT | v=spf1 mx -all | 
| _dmarc.topflavon.net | 0 | 3600 | TXT | v=DMARC1; p=quarantine | 
| mail._domainkey.topflavon.net | 0 | 3600 | TXT | v=DKIM1; k=rsa; s=email; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA7H3JFL9YTBEt66wPGaes/UhdBywLMdczL33mktGV+0tyzPEuphv+BoigGM1DLIfsa1UF4YSkb5S/Ejt8NaY8zyFBRPlvyGdrSwbNwIO+wMB4BKzInTpUbPFoAgjFqZ2Fs4CnBilE5zBi36JodfQtz+3bgVmH1/PRQp58BKxJe0ZAmAmjnzPWFm61 | 
| box.topflavon.net | 0 | 3600 | TXT | v=spf1 mx -all | 
| _dmarc.box.topflavon.net | 0 | 3600 | TXT | v=DMARC1; p=quarantine | 
| mail._domainkey.box.topflavon.net | 0 | 3600 | TXT | v=DKIM1; k=rsa; s=email;p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA7H3JFL9YTBEt66wPGaes/UhdBywLMdczL33mktGV+0tyzPEuphv+BoigGM1DLIfsa1UF4YSkb5S/Ejt8NaY8zyFBRPlvyGdrSwbNwIO+wMB4BKzInTpUbPFoAgjFqZ2Fs4CnBilE5zBi36JodfQtz+3bgVmH1/PRQp58BKxJe0ZAmAmjnzPWFm61 | 
| ns1.box.topflavon.net | 0 | 3600 | TXT | v=spf1 -all
| _dmarc.ns1.box.topflavon.net | 0 | 3600 | TXT | v=DMARC1; p=reject
| ns2.box.topflavon.net | 0 | 3600 | TXT | v=spf1 -all | 
| _dmarc.ns2.box.topflavon.net 0 | 3600 | TXT | v=DMARC1; p=reject | 
| www.topflavon.net | 0 | 3600 | TXT | v=spf1 -all | 
| _dmarc.www.topflavon.net | 0 | 3600 | TXT | v=DMARC1; p=reject | 
| www.topflavon.net | 0 | 3600 | TXT | v=spf1 -all | 
| _dmarc.www.topflavon.net | 0 | 3600 | TXT | v=DMARC1; p=reject | 

### SRV Rekordok

| Név | Prioritás | TTL | Típus | Adat |	
| :-- | :-- | :-- | :-- | :-- |
| _caldavs._tcp.topflavon.net | 0 | 3600 | SRV | 0 443 box.topflavon.net. |
| _carddavs._tcp.topflavon.net | 0 | 3600 | SRV | 0 443 box.topflavon.net. | 

### PTR Rekordok

| Név | Prioritás | TTL | Típus | Adat |
| :-- | :-- | :-- | :-- | :-- |
| **<Reverse DNS cím>**.in-addr.arpa | 0 | 3600 | PTR | box.topflavon.net. |

## Email server

A rendszer az emailezéshez a [mailinabox v0.21b](https://mailinabox.email/) önálló email szervert használja.

Telepítési instrukciók a termék releváns oldalán: https://mailinabox.email/guide.html

## Adatbázis szerver

A rendszer adatait egy PostgreSQL 9.4 adatbázis szerveren tárolja.

## Alkalmazásszerver

A rendszer Wildfly 10.0.1.Final alkalmazásszervert használja.

## Webszerver

A mailinabox által telepített Nginx 1.0.6 felelős a rendszer minden aldoménjének kiszolgálásáért.


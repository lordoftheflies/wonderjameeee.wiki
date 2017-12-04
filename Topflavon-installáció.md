_Ez a dokumentum a Topflavon alkalmazás kiszolgálójának installációját írja le._

## DNS konfiguráció

[A rendszerhez jelenleg a DoclerNet Hosting DNS szolgáltatását használja a működéshez, a konfiguráció Jung Krisztina felhasználói fiókjából érhető el.](https://www.doclernet.hu/clientarea/services/dns/2409/&act=dns_manage&domain_id=1373)

### SOA Record

| Név | Prioritás | TTL | Típus | Adat |	
| :-- | :-- | :-- | :-- | :-- |		
| topflavon.net | 0 | 3600 | SOA | ns1.box.topflavon.net **Hostmaster domén** (2016071444; Serial 10800; Update 3600; Retry 1814400; Expire 7200 Minimum TTL) |

### NS Rekordok

| Név | Prioritás | TTL | Típus | Adat |	
| :-- | :-- | :-- | :-- | :-- |		
| topflavon.net | 0 | 86400 | NS | ns1.box.topflavon.net | 
| topflavon.net | 0 | 86400 | NS | ns2.box.topflavon.net | 

A Rekordok

| Név | Prioritás | TTL | Típus | Adat |	
| :-- | :-- | :-- | :-- | :-- |		
| www.topflavon.net | 0 | 3600 | A | **Kiszolgáló publikus IP címe** | 
| box.topflavon.net | 0 | 3600 | A | **Kiszolgáló publikus IP címe** | 
| topflavon.net | 0 | 3600 | A | **Kiszolgáló publikus IP címe** | 

### MX Rekordok

| Név | Prioritás | TTL | Típus | Adat |	
| :-- | :-- | :-- | :-- | :-- |		
| topflavon.net | 10 | 3600 | MX | box.topflavon.net. | 
| box.topflavon.net | 10 | 3600 | MX | box.topflavon.net. | 
| www.topflavon.net | 10 | 3600 | MX | box.topflavon.net. | 

### TXT Rekordok

| Név | Prioritás | TTL | Típus | Adat |	
| :-- | :-- | :-- | :-- | :-- |	
| topflavon.net | 0 | 3600 | TXT | v=spf1 mx -all | 
| _dmarc.topflavon.net | 0 | 3600 | TXT | v=DMARC1; p=quarantine | 
| mail._domainkey.topflavon.net | 0 | 3600 | TXT | v=DKIM1; k=rsa; s=email; p=**DNSSec kulcs** | 
| box.topflavon.net | 0 | 3600 | TXT | v=spf1 mx -all | 
| _dmarc.box.topflavon.net | 0 | 3600 | TXT | v=DMARC1; p=quarantine | 
| mail._domainkey.box.topflavon.net | 0 | 3600 | TXT | v=DKIM1; k=rsa; s=email;p=**DNSSec kulcs** | 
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
| **Reverse DNS címének első 3 octetje fordított sorrendben**.in-addr.arpa | 0 | 3600 | PTR | box.topflavon.net. |

## Operációs rendszer

A Topflavon szerver működtetéséhez Linux alapú operációs rendszerre van szükség.

A rendszer és ezen leírás Ubuntu 14.04 LTS Server kiadáshoz készült.

## Email server

A rendszer az emailezéshez a [mailinabox v0.21b](https://mailinabox.email/) önálló email szervert használja.
Telepítési instrukciók a termék releváns oldalán: https://mailinabox.email/guide.html

### Tanúsítványok

A rendszer a [NetLock Kft.](https://www.netlock.hu/) által megadott tanúsítványokat használja.

A tanúsíványokat a szerver /home/user-data/ssl/ könyvtárba kell másolni.[A tanúsítványok itt találhatóak.](https://github.com/lordoftheflies/wonderjam/tree/master/certificate)

## Adatbázis szerver

A rendszer adatait egy PostgreSQL 9.4 adatbázis szerveren tárolja, melyet lokálisan az 5432 TCP portra kell konfigurálni, és engedélyezni a TCP kapcsolatok figyelését minden kéréshez.

Ehhez a szerver kövezkező fájljait kell felülírni:
* /etc/postgresql/9.4/main/pg_hba.conf kell felülírni [ezen fájllal](https://github.com/lordoftheflies/wonderjam/blob/master/configuration/pg_hba.conf)
* /etc/postgresql/9.4/main/postgresql.conf kell felülírni [ezen fájllal](https://github.com/lordoftheflies/wonderjam/blob/master/configuration/postgresql.conf)

A rendszer működéséhez az létre kell hozni egy a PostgreSQL szerveren egy szerepkört, és egy adatbázist, melynek a szerepkör a tulajdonosa.
* Szerepkör neve: topflavon
* Szerepkör jelszó: qwe123
* Adatbázis neve: topflavon

## Alkalmazásszerver

A rendszer [Wildfly alkalmazásszerver 10.0.1.Final](http://wildfly.org/) verzióját használja.

Az alkalmazásszerver telepítését [ezen leírás](http://developer-should-know.com/post/134394533957/how-to-install-wildfly-on-ubuntu) alapján célszerű végezni.

A szerver konfigurálásához a Wildfly telepítés könyvtára alatt ./standalone/configuration/standalone.xml fájl felül kell írni [ezen fájllal](https://github.com/lordoftheflies/wonderjam/blob/master/configuration/standalone.xml).

## Webszerver

A mailinabox által telepített Nginx 1.0.6 felelős a rendszer minden aldoménjének kiszolgálásáért.
A mailinabox Nginx konfigurációs fájlja a /etc/nginx/conf.d/local.conf útvonalon található, ezt kell felülírni [ezen](https://github.com/lordoftheflies/wonderjam/blob/master/configuration/local.conf) konfigurációs fájllal.

# Alkalmazás telepítése

Az alkalmazás telepítéséhez 
* a telepített Wildfly Administration Console-ján telepíteni kell a 2.0.3-as kiadását a Topflavon kiszolgálónak, amely [innen tölthető le].
* a webszerverre telepíteni kell a Topflavon weboldalt, mely [innen tölthető le](https://github.com/lordoftheflies/wonderjam/releases/download/v2.0.3/wonderjam-app-2.0.3.zip). A telepítéshez a letöltött tömörített fájlt ki kell csomagolni a szerver /home/user-data/www/www.topflavon.net/ könyvtárába, user-data tulajdonossal.
* Az adatbázis inicializációs adatait az adatbázisba kell importálni. Az adatok SQL szkriptje [itt található](https://github.com/lordoftheflies/wonderjam/blob/master/topflavon-2016-11-08.sql).
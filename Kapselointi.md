# Kapselointi
Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiitoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan, osoitteet IP-protokollaan. Usein puhutaan protokolla pinoista (protocol stack). Internet-liikenne perustuu TCP/IP-protokollapinoon- Pinossa on useita eri protokollia, jotka hoitavat vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata niitä sisäkkäisinä kapseleina (encapsule).

![TCPIPPino](https://github.com/user-attachments/assets/8ea321a2-d191-40ab-942f-0539799f97ed)

Edellisessä kuvassa näkyy TCP/IP-protokollapinon rakenne. Ylin kerros on ns. sovelluskerros, jossa toimivat palvelinohjelmistojen protokollat, kuten web:n **http** (HyperText Transfer Protocol) ja **https** (Secure HyperText Transfer Protocol). Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaan muuten kuin palomuurisääntöjen yhteydessä.

Kuljetuskerroksella toimii kaksi protokollaa: **TCP (Transmission Control Protocol)** ja **UDP (User Datagram Protocol)**. Niiden tehtävänä on pilkkoa asiakkaan ja palvelimen välinen datavirta järkevän kokoisiin tiedonsiirtoyksiköihin (protocol data unit) eli ns. paketteihin (packet). Kuljetuskerroksen tiedoista tärkein on porttinumero (port number), joka kertoo pakettia lähettävän ja vastaanottavan ohjelman.

TCP on tarkoitettu suurempien ja luotettavuutta vaativien datasiirto-operaatioiden suorittamiseen. UDP taas on suunniteltu lyhyiden viestin lähettämiseen.

Internet-kerros huolehtii reitityksestä IP-osoitteiden verkko-osan perusteella. **ICMP (Internet Control Message Protocol)** mahdollistaa verkon aktiivilaitteiden ja tarvittaessa tietokoneiden asetusten muuttamisen tai muutoksista ilmoittamisen. **PING-sovellus (Packet Internet Gropher) käyttää ICMP-protokollaa. **IGMP (Internet Group Management Protocol)** mahdollistaa ryhmäosoitteiden ylläpidon (D-luokan osoitteet). **GRE (Generic Routing Encapsulation) mahdollistaa erilaisten VPN-ratkaisujen (Virtual Private Network) toiminnan.

Kuljetuskerroksen porttinumero ja IP-osoite muodostavat yhdessä ns. **soketin (socket)**, joka yksilöi asiakkaan ja palvelimen välisen yhteyden.

Liityntäkerroksen Ethernet-protokolla tarjoaa fyysiset MAC-osoitteet lähiverkkokäyttöön ja sen avulla varmistetaan, että vastaanotetut datapaketit ovat ehjiä.

![Kapselointih](https://github.com/user-attachments/assets/6a0bcaf6-4d14-4151-a087-b8964c915dee)

Kuvassa näkyy kapseloinnin pariaate. Ethernet-kehys kuljettaa sisällään IP-pakettia, jonka sisällä on TCP-paketti, jonka sisällä taas sovelluksen protokolla, esim http tai https. Jokainen kerros lisää dataan omat **otsakkeensa (header)** TCP porttinumeron, IP IP-osoitteen ja verkkokortti MAC-osoitteen. Terminä kapselointi tarkoitta sitä, että verkkokortti tutkii vain MAC-osoitteita, eikä ota kantaa IP-osoitteeseen tai porttinumeroihin. Tietokoneen tai aktiivilaitteen reititys tutkii vain IP-osoitteita jne.

## Porttinumerot ja socketit
Soketti (Socket) tarkoittaa sananmukaisesti pistotulppaa. Töpselissä on kaksi nastaa. Samoin tietoliikenneyhteys muodostuu kahden tiedon IP-osoitten ja porttinumeron perusteella. Palvelinsovelluksilla on aina tietty kiinteä porttinumero. Esim. Web-sovellusten http:n porttinumero on 80, SQL Serverin 1433. Asiakasohjelma, kuten selain käyttää dynaamisia porttinumeroita, eli jotain vapaata numeroa, joka ei ole käytössä. Kun selain muodostaa yhteyden web-palvelimeen sen IP-osoitten ja TCP-porttinumeron `80` perusteella. Samalla se ilmoittaa oman IP-osoitteensa IP-datagrammissa ja sen portin numeron, johon haluaa ladatun sivun TCP-segmentin lähettäjän porttinumeron avulla.

Porttinumeroita voi tarkistella komennolla 'netstat'. Se kertoo, mitä soketteja on käytössä. Palvelimen portit eli ns. kuuntelevat portit voi selvittää komennolla 'netstat -a'

``` shell
  TCP    0.0.0.0:49726          a253-02:0              LISTENING
  TCP    0.0.0.0:49750          a253-02:0              LISTENING
  TCP    127.0.0.1:49720        a253-02:49721          ESTABLISHED
  TCP    127.0.0.1:49721        a253-02:49720          ESTABLISHED
  TCP    127.0.0.1:55888        a253-02:0              LISTENING
  TCP    127.0.0.1:56026        a253-02:56027          ESTABLISHED
  TCP    127.0.0.1:56027        a253-02:56026          ESTABLISHED
  TCP    127.0.0.1:56028        a253-02:56029          ESTABLISHED
  TCP    127.0.0.1:56029        a253-02:56028          ESTABLISHED
  TCP    172.19.96.1:139        a253-02:0              LISTENING
  TCP    192.168.253.102:139    a253-02:0              LISTENING
  TCP    192.168.253.102:7680   A251-12:52680          TIME_WAIT
  TCP    192.168.253.102:7680   A253-05:61829          ESTABLISHED
  TCP    192.168.253.102:7680   A253-10:50281          TIME_WAIT
  TCP    192.168.253.102:7680   A253-10:50286          TIME_WAIT
  TCP    192.168.253.102:7680   A253-10:50290          TIME_WAIT
  TCP    192.168.253.102:55722  20.199.120.151:https   ESTABLISHED
  TCP    192.168.253.102:55871  10.66.0.162:microsoft-ds  ESTABLISHED
  TCP    192.168.253.102:55897  stara-sccm:10123       ESTABLISHED
  TCP    192.168.253.102:55936  a2-22-244-227:https    CLOSE_WAIT
  TCP    192.168.253.102:55937  a2-22-244-241:https    CLOSE_WAIT
```

Jos tilana on 'ESTABLISHED' koneesta on aktiivinen yhteys toiseen koneeseen. 'TIME_WAIT'-tila kertoo, että yhteyttä ollaan lopettamassa, mutta odotetaan vielä mahdollisesti puuttuvia paketteja. 'CLOSE_WAIT'-tilassa on yhteyden aloittaja ilmoittanu katkaisevansa yhteyden, mutta odottaa toisen pään ilmoittavan myös yheyden katkaisemisesta. 'LISTENING' kertoo, että koneessa on palvelinsovellus, joka käyttää porttia ja ottaa vastaan yheyksiä ulkopuolelta.

![soketti](https://github.com/user-attachments/assets/8be16cd1-e2ee-4ac2-b96a-1a3da82218f4)

Työaseman täytyy tietää palvelimen IP-osoite ja palvelinohjelman käyttämä kuljetusprotokolla (TCP tai UDP) ja porttinumero. Ensimmäisen viestin yhteydessä palvelin saa tietää, mihin porttiin ja IP-osoitteeseen työasemalle vastataan (return socket). Työaseman porttinumerot ovat **dynaamisia**, joka tarkoittaa sitä, että portiksi valitaan jokin yli 1024 oleva portti, joka ei ole muussa käytössä sillä hetkellä. Käytännössä numerot ovat windows-koneissa yli 10 000. Soketit esitetään usein muodossa _IP-osoite_':'_porttinumero_.

# Osoitteenkääntöpalvelu
Edellisessä kuvassa työasemat käyttävät intranet-osoitteita, joista ei voi todellisuudessa käydä suoraan internet-liikennettä. Työaseman IP-osoite pitää vaihtaa julkiseksi IP-osoitteeksi ennen reititystä internettiin. IPv4-toteutuksissa tämä tehdään yleensä reitittimen asennetun NAT-palvelimen (Network Address Translation) avulla. Alkuperäinen NAT toimii siten, että organisaatiolla on esim. 100kpl julkisia IP-osoitteita, jotka annetaan koneille silloin, kun ne liikennöivät internettiin. Nykyisin kuitenkin käytetään NAPT-palvelua (Network Address and Port Translation), joissa kaikki sisäverkon koneet käyttävät internet-liikenteessä reitittimen julkista IP-osoitetta ja muutettua porttinumeroa. Tästä saatetaan käyttää myös lyhennettä PAT (Port Address Translation). Arkikielessä termi on yleensä pelkkä NAT.

![NATi](https://github.com/user-attachments/assets/d68c1794-1309-4e0e-9fdd-c9c04322cdc5)

Kuvassa NAPT-palvelu luo uudet soketit paluupaketteja varten. Niissä vastaanottajana on Reitin-NAPT-palvelimen julkinen IP-osoite ja jokainen yhteys saa uuden porttinumeron, esim 10 000 eteenpäin. Yhteyksien ylläpito perustuu yksinkertaiseen taulukkoon:

| Alkuperäinen Lähettäjä | Alkuperäinen Vastaanottaja | Muutettu Lähettäjä (dynaaminen) | Muutettu Vastaanottaja |
|---|---|---|---|
192.168.253.102 : 32101 | 135.181.140.230 : 447 | 83.138.183.2 : 10001 | 135.181.140.230 : 447
192.168.253.150 : 12553 | 135.181.140.230 : 447 | 83.138.183.2 : 10002 | 135.181.140.230 : 447

Taulukossa ei todellisuudessa muuteta vastaanottajan sokettia. Protokolla mahdollistaa kuitenkin myös sen muuttamisen, jolloin lähettäjän IP-osoite ja portit voidaan piilottaa käyttäjiltä. Tätä ominaisuutta ei juurikaan nykyaikana enää käytetä. Tämä on esimerkki ns. dynaamisesta osoitteen käännöstä, jolla mahdollistetaan asiakkaiden (työasemien) käyttäminen yksittyisitä (intranet) osoitteista. Tarvittaessa voidaan myös tehdä ns. staattinen osoitteenkääntö, jossa palvelin on sisäverkossa ja käyttää intranet-osoitetta. Staattisesta osoitteenkäännöstä käytetään myös termiä port forwarding.

| Alkuperäinen Lähettäjä | Alkuperäinen Vastaanottaja | Muutettu Lähettäjä | Muutettu Vastaanottaja (staattinen) |
|---|---|---|---|
0.0.0.0 : 0 | 83.138.183.2 : 80 | 0.0.0.0 : 0 | 192.168.253.10 : 8080 
0.0.0.0 : 0 | 83.138.183.2 : 447 | 0.0.0.0 : 0 | 192.168.253.10 : 447 

Edellisessä esimerkissä sisäverkon koneeseen '192.168.253.10' on asennettu web-palvelin, joka käyttää http-porttina TCP-porttia '8080' ja https-porttina vakioporttia '447'. Merkintä '0.0.0.0' tarkoittaa mitä tahansa IP-osoitetta. Samoin portti '0' tarkoittaa mitä tahansa porttia. Merkintä '255.255.255.255' taas tarkoittaa kaikkia IP-osoitteita. Lisäksi on hyvä muistaa, että A-luokan osoitesarja '127.0.0.0/8' on tarkoitettu tietokoneen sisäiseen käyttöön, vaikka siitä käytetään vain **loopback**-osoitetta '127.0.0.1'

> :warning: Sovellukset, jotka eivät käytä porttinumeroita eivät välttämättä toimi NAPT-järjestelmissä oikein. Esim. **PING** (Packet Internet Groper) käyttää ICMP-protokollaa, jossa ei ole kuljetuskerroksen protokollaa lainkaan. Ainoastaan IP-osoitetta voidaan käyttää. Jos NAPT-palvelimessa on vain yksi julkinen IP-osoite, vain ensimmäinen pingaaja saa vastaukset (ICMP Echo Reply)
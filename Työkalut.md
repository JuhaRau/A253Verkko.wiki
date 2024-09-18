# Verkon vianhaku
Käyttöjärjestelmä tarjoaa verkon toiminnan selvittämiseen ja vianhakuun on valmiit perustyökalut. Ne ovat pääosin komentopohjaisia.

| Ohjelmia | Käyttötarkoitus |
|---|---|
PING (Packet Internet Groper) | Lähettää yhteyden testauspaketin kohdejärjestelmälle
NSLOOKUP | Lähettää kyselyitä DNS-palvelimille
NETSTAT | Selvittää yhteyksien tilan ja kuuntelussa olevat palvelinportit
IPCONFIG (Windows) IFCONFIG (Linux) | Koneen IP-asetukset ja MAC-osoitteet
TRACERT | Reitityksen selvittämiseen oman ja kohdejärjestelmän välillä
ROUTE | Oman koneen reititystaulun tutkiminen ja muokkaus
ARP | IP-MAC-osoiteparien selvittäminen

## PING
Työkalua käytetään testipakettien lähettämiseen. Kun yhteyttä halutaan testata, ohjelma lähettää ICMP Echo Request -viestinä testipaketin vastaanottajalle. Vastaanottaja lähettää (jos haluaa) paketin takaisin ICMP Echo Reply -viestinä. Komennolla voi selvittää nopeasti toimivatko IP-verkon peruspalvelut.

'ping www.raseko.fi' selvittää saadaanko DNS-palvelusta tieto koneen IP-osoitteesta. Jos saadaan IP-osoite, DNS-palvelin toimii. Tarvittaessa selvitetään, onko IP-osoite oikein käyttämällä NSLOOKUP-komentoa.
'ping 10.66.0.2' selvittää muodostuuko yheys tiettyyn IP-osoitteeseen. Pääsääntönä palomuureissa on se, että palvelimet vastaaavat ICMP Echo -viesteihin ja työasemat eivät.

'ping /?' näyttää komennon syntaksin ja käytettävissä olevat parametrit.

```
C:\Windows\System32>ping /?

Usage: ping [-t] [-a] [-n count] [-l size] [-f] [-i TTL] [-v TOS]
            [-r count] [-s count] [[-j host-list] | [-k host-list]]
            [-w timeout] [-R] [-S srcaddr] [-c compartment] [-p]
            [-4] [-6] target_name

Options:
    -t             Ping the specified host until stopped.
                   To see statistics and continue - type Control-Break;
                   To stop - type Control-C.
    -a             Resolve addresses to hostnames.
    -n count       Number of echo requests to send.
    -l size        Send buffer size.
    -f             Set Don't Fragment flag in packet (IPv4-only).
    -i TTL         Time To Live.
    -v TOS         Type Of Service (IPv4-only. This setting has been deprecated
                   and has no effect on the type of service field in the IP
                   Header).
    -r count       Record route for count hops (IPv4-only).
    -s count       Timestamp for count hops (IPv4-only).
    -j host-list   Loose source route along host-list (IPv4-only).
    -k host-list   Strict source route along host-list (IPv4-only).
    -w timeout     Timeout in milliseconds to wait for each reply.
    -R             Use routing header to test reverse route also (IPv6-only).
                   Per RFC 5095 the use of this routing header has been
                   deprecated. Some systems may drop echo requests if
                   this header is used.
    -S srcaddr     Source address to use.
    -c compartment Routing compartment identifier.
    -p             Ping a Hyper-V Network Virtualization provider address.
    -4             Force using IPv4.
    -6             Force using IPv6.
```

Hakasulut '[ ]' tarkoittavat valinnaista (optional) parametria.

## NSLOOKUP
Työkalu on tarkoitettu nimenselvitysongelmien hakemiseen. Komennolla on suora ja interaktiivinen tila.
'nslookup www.raseko.fi' selvittää oletusnimipalvelimelta, mitä IP-osoitetta kohdejärjestelmä käyttää.
'nslookup' käynnistää interaktiivisen tilan, jossa voi kysyä useamman koneen tietoja tai hakea muita kuin osoitetietueita DNS-palvelimelta. Interaktiivisesta tilasta poistutaan 'exit'-komennolla

Komennon ohjeet saa näkyville interaktiivisessa tilassa komennolla 'help'. Ohje näyttää seuraavalta:

```
C:\Windows\System32>nslookup /?
Usage:
   nslookup [-opt ...]             # interactive mode using default server
   nslookup [-opt ...] - server    # interactive mode using 'server'
   nslookup [-opt ...] host        # just look up 'host' using default server
   nslookup [-opt ...] host server # just look up 'host' using 'server'

C:\Windows\System32>nslookup
Default Server:  DC1.starasoft.intra
Address:  10.66.0.2

> help
Commands:   (identifiers are shown in uppercase, [] means optional)
NAME            - print info about the host/domain NAME using default server
NAME1 NAME2     - as above, but use NAME2 as server
help or ?       - print info on common commands
set OPTION      - set an option
    all                 - print options, current server and host
    [no]debug           - print debugging information
    [no]d2              - print exhaustive debugging information
    [no]defname         - append domain name to each query
    [no]recurse         - ask for recursive answer to query
    [no]search          - use domain search list
    [no]vc              - always use a virtual circuit
    domain=NAME         - set default domain name to NAME
    srchlist=N1[/N2/.../N6] - set domain to N1 and search list to N1,N2, etc.
    root=NAME           - set root server to NAME
    retry=X             - set number of retries to X
    timeout=X           - set initial time-out interval to X seconds
    type=X              - set query type (ex. A,AAAA,A+AAAA,ANY,CNAME,MX,NS,PTR,SOA,SRV)
    querytype=X         - same as type
    class=X             - set query class (ex. IN (Internet), ANY)
    [no]msxfr           - use MS fast zone transfer
    ixfrver=X           - current version to use in IXFR transfer request
server NAME     - set default server to NAME, using current default server
lserver NAME    - set default server to NAME, using initial server
root            - set current default server to the root
ls [opt] DOMAIN [> FILE] - list addresses in DOMAIN (optional: output to FILE)
    -a          -  list canonical names and aliases
    -d          -  list all records
    -t TYPE     -  list records of the given RFC record type (ex. A,CNAME,MX,NS,PTR etc.)
view FILE           - sort an 'ls' output file and view it with pg
exit            - exit the program
```

'nslookup www.raseko.fi 8.8.8.8' komennolla kysytään rasekon web-palvelimen tietoja Googlen DNS-palvelimelta '8.8.8.8'.

![DNSForward](https://github.com/user-attachments/assets/47236e06-175e-4988-b7a5-50538134d4c6)

Koneen asetuksissa on määritelty käytettävissä olevat DNS-palvelimet. Yleensä ne ovat AD-integroidut oman sisäverkon DNS-palvelimet. Niiden tehtävänä on vastata oman organisaation koneita koskeviin kyselyihin. Jos kysytään ulkopuolisten (internetissä olevien) koneiden osoitteita, kysely ohjataan oman operaattorin DNS-palvelimille. Niiden välimuistista tieto löytyy suurella todennäköisyydellä. Jos tietoa ei saada, kysytään osoitetta juuritason palvelimilta.

## NETSTAT
Komennolla selvitetään, mitä yhteyksiä (soketteja) on käytössä. '-a'-parametria käyttämällä nähdään myös palvelinsovellusten yhteyksiä vastaanottavien (kuuntelevien) porttien numerot. Komennon ohje näyttää seuraavalta

```
C:\Windows\System32>netstat /?

Displays protocol statistics and current TCP/IP network connections.

NETSTAT [-a] [-b] [-e] [-f] [-i] [-n] [-o] [-p proto] [-r] [-s] [-t] [-x] [-y] [interval]

  -a            Displays all connections and listening ports.
  -b            Displays the executable involved in creating each connection or
                listening port. In some cases well-known executables host
                multiple independent components, and in these cases the
                sequence of components involved in creating the connection
                or listening port is displayed. In this case the executable
                name is in [] at the bottom, on top is the component it called,
                and so forth until TCP/IP was reached. Note that this option
                can be time-consuming and will fail unless you have sufficient
                permissions.
  -e            Displays Ethernet statistics. This may be combined with the -s
                option.
  -f            Displays Fully Qualified Domain Names (FQDN) for foreign
                addresses.
  -i            Displays the time spent by a TCP connection in its current state.
  -n            Displays addresses and port numbers in numerical form.
  -o            Displays the owning process ID associated with each connection.
  -p proto      Shows connections for the protocol specified by proto; proto
                may be any of: TCP, UDP, TCPv6, or UDPv6.  If used with the -s
                option to display per-protocol statistics, proto may be any of:
                IP, IPv6, ICMP, ICMPv6, TCP, TCPv6, UDP, or UDPv6.
  -q            Displays all connections, listening ports, and bound
                nonlistening TCP ports. Bound nonlistening ports may or may not
                be associated with an active connection.
  -r            Displays the routing table.
  -s            Displays per-protocol statistics.  By default, statistics are
                shown for IP, IPv6, ICMP, ICMPv6, TCP, TCPv6, UDP, and UDPv6;
                the -p option may be used to specify a subset of the default.
  -t            Displays the current connection offload state.
  -x            Displays NetworkDirect connections, listeners, and shared
                endpoints.
  -y            Displays the TCP connection template for all connections.
                Cannot be combined with the other options.
  interval      Redisplays selected statistics, pausing interval seconds
                between each display.  Press CTRL+C to stop redisplaying
                statistics.  If omitted, netstat will print the current
                configuration information once.
```

## IPCONFIG
Näyttää koneen käytössä olevat asetukset. Jos ne on saatu DHCP-palvelimelta, ne voidaan vaihtaa pääkäyttäjätilassa (run as administrator).

'ipconfig /all' näyttää kaikkien verkkokorttien asetukset, myös virtuaalikorttien. 'ipconfig /release poistaa DHCP-palvelimelta saadut asetukset käytöstä. 'ipconfig /renew' pyytää palvelimelta uudet asetukset.

## TRACERT
Selvittää kahden koneen välillä olevat reitittimet:

```
C:\Windows\System32>tracert www.raseko.fi

Tracing route to fi-rantala.seravo.com [135.181.140.230]
over a maximum of 30 hops:

  1    <1 ms    <1 ms    <1 ms  192.168.253.1
  2    <1 ms    <1 ms    <1 ms  192.168.66.1
  3     2 ms     1 ms     1 ms  62-183-143-129.co.dnainternet.fi [62.183.143.129]
  4     2 ms     2 ms     2 ms  inet-sr2x.o.dnaip.fi [62.78.106.251]
  5     4 ms     4 ms     4 ms  dna.ficix1.ficix.fi [193.110.226.20]
  6     5 ms     5 ms     5 ms  hetzner.ficix1.ficix.fi [193.110.226.44]
  7     5 ms     5 ms     5 ms  core31.hel1.hetzner.com [213.239.224.38]
  8    17 ms    10 ms     8 ms  hel1-dc3-ex9k1.hetzner.com [213.239.224.126]
  9     *        *        *     Request timed out.
```

Kuvasta nähdään, että ensimmäinen reititin on koneen oletusyhdyskäytävä (default gateway) '192.168.253.1', josta liikenne menee edelleen Rasekon sisäverkon reitittimelle '192.168.66.1'. Seuraava IP-osoite on julkinen ja laitteella on myös nimi, joka kertoo sen kuuluvan DNA:lle. **FICIX** (Finnish Commercial Internet Exchange) on suomalaisten internetoperaattoreiden omistama yritys, joka huolehtii operaattoriverkkojen välisestä reitityksestä.

## ROUTE
Komennon avulla hallitaan Windows-koneen reititystä. Nykyinen reititystaulu saadaan näkyviin komennolla 'route print'.

```
C:\Windows\System32>route print
===========================================================================
Interface List
 15...84 a9 3e 8c 24 89 ......Hyper-V Virtual Ethernet Adapter #2
  1...........................Software Loopback Interface 1
 19...00 15 5d 23 0d 00 ......Hyper-V Virtual Ethernet Adapter
===========================================================================

IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
          0.0.0.0          0.0.0.0    192.168.253.1  192.168.253.102     25
        127.0.0.0        255.0.0.0         On-link         127.0.0.1    331
        127.0.0.1  255.255.255.255         On-link         127.0.0.1    331
  127.255.255.255  255.255.255.255         On-link         127.0.0.1    331
     172.26.176.0    255.255.240.0         On-link      172.26.176.1   5256
     172.26.176.1  255.255.255.255         On-link      172.26.176.1   5256
   172.26.191.255  255.255.255.255         On-link      172.26.176.1   5256
    192.168.253.0    255.255.255.0         On-link   192.168.253.102    281
  192.168.253.102  255.255.255.255         On-link   192.168.253.102    281
  192.168.253.255  255.255.255.255         On-link   192.168.253.102    281
        224.0.0.0        240.0.0.0         On-link         127.0.0.1    331
        224.0.0.0        240.0.0.0         On-link   192.168.253.102    281
        224.0.0.0        240.0.0.0         On-link      172.26.176.1   5256
  255.255.255.255  255.255.255.255         On-link         127.0.0.1    331
  255.255.255.255  255.255.255.255         On-link   192.168.253.102    281
  255.255.255.255  255.255.255.255         On-link      172.26.176.1   5256
===========================================================================
Persistent Routes:
  None

IPv6 Route Table
===========================================================================
Active Routes:
 If Metric Network Destination      Gateway
  1    331 ::1/128                  On-link
 15    281 fe80::/64                On-link
 19   5256 fe80::/64                On-link
 19   5256 fe80::1d9f:ca08:fcd1:a772/128
                                    On-link
 15    281 fe80::cbb1:3e3a:2266:50c9/128
                                    On-link
  1    331 ff00::/8                 On-link
 15    281 ff00::/8                 On-link
 19   5256 ff00::/8                 On-link
===========================================================================
Persistent Routes:
  None
```

Verkko ja maski '0.0.0.0' tarkoittaa mitä tahansa verkkoa tai maskia, jota ei ole erikseen mainittu reititystaulussa. Sitä käytetään oletusreitin määrittelyyn. Oletusreitti johtaa aina lähimpään reitittimeen eli oletusyhdyskäytävään (default gateway) Gateway-sarakkeessa on sen IP-osoite '192.168.253.1'. Interface-sarakkeessa on sen verkkokortin IP-osoite, josta on yhteys ko.reitittimeen. Metric-sarake kertoo yhteyden suhteellisen nopeuden. '127.0.0.1'-osoitetta kone käyttää keskustellessaan itsensä kanssa. 'On-link'-merkintä tarkoittaa, ettei yhteyden muodostamiseen tarvita reititintä.
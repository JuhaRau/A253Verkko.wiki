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
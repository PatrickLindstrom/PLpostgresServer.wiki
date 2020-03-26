# Peruskäyttöjärjestelmän asennus
Käyttöjärjestelmänä on Debian 10.3. Asennus tehtiin suomeksi, jolloin saatiin maa-asetukset tietokantakäyttöön sopiviksi.

| Asetus | Arvo |
|---|---|
| Host name | postgres |
| Network | firma.intra |
| Super User | root |
| Super User password | Q2werty |
| User Full Name | Patrick Lindström |
| User Name | patricklindstrom |
| User Password | Q2werty |
| Desktop Enviroment | KDE Plasma, Gnome, Mate |

## VMWare Tools
VMWare Tools -asennus ei onnistu 10.2 versioon puuttuvien kirjastojen takia. Tästä syystä asennettiin Open VM Tools.

```
apt-get update
apt-get install open-vm-tools
```
# EDB PostgreSQL
Koneeseen asennettiin PostgreSQL versio 11 jakelun virallisesta repositoriosta.
```
apt-get update
apt-get install postgresql-11
```
Asentaaksesi pgAdmin 4, sinun on otettava käyttöön PostgreSQL Global Development Group (PGDG) APT -repositorio.

```
su -i
apt-get install curl ca-certificates gnupg
curl https://www.postresql.org/media/keys/ACCC4CF8.asc | apt-key add -

```
Luo arkistotiedosto nimeltä /etc/apt/sources.list.d/pgdg.list ja lisää seuraava rivi tiedostoon.

```

su -i
nano /etc/apt/sources.list.d/pdgd.list
deb http://apt-postgresql.org/pub/repos/apt/ buster-pgdg main

```
Päivitä nyt APT-pakettivälimuisti (pakollinen) ja asenna pgAdmin 4-paketti seuraavasti.
Pgadmin4-apache2-paketti on WSGI-sovellus.

```
su -i
apt-get update
apt-get install pgadmin4 pgadmin4-apache2

```

## Asennushakemistot ja asetushakemistot

Tietokantapalvelimen asennushakemisto on `/usr/share/postgresql/11/`

Asetusten hakemisto on taas `/etc/postgresql/11/main/`

Yhteydet paikalliseen lähiverkkoon on sallitty lisäämällä `pg_hba.conf` -tiedostoon seuraavat rivit:

```

# Allow local area network connections to all databases
host    all     all    192.168.222.0/24     md5

```

Palvelimen varsinainen verkkokortti otetaan käyttöön `postgresql.conf` -tiedostossa. Jakelun versiossa ainoastaan loopback-osoite on käytössä. Tiedostoon lisätään rivi, jolla palvelin saadaan kuuntelemaan kaikkia verkkokortteja.

```
listen_addresses = '*'

```

## Pääkäyttäjän määrittely

Asennus ei luo pääkäyttäjälle `postgres` salasanaa. Se määritellään seuraavasti: 

```

su
su - postgres
psql -c "alter use postgres with password 'Q2werty'"

```

## Webmin-palvelun asennus

[Täältä löydät Webmin -palvelun](http://www.webmin.com/deb.html)

Lisää /etc/apt/-hakemiston `sources.list` -tiedostoon:

```
deb https://download.webmin.com/download/repository sarge contrib

```
Seuraavaksi haetaan sertifikaatti-avain:

```

cd /root
wget https://download.webmin.com/jcameron-key.asc
apt-key add jcameron-key.asc

```

Webmin asennetaan komennoilla:

```

apt-get install apt-transport-https
apt-get update
apt-get install webmin

```

Webmin:in asennuksessa ei ole muuta huomioitavaa kuin käytettävä TCP-portti joka on `10000`. Liikenne tapahtuu HTTPS-protokollalla.

## PostGIS-paikkatietolaajennus

Paikkatietokyselyjen ja funktioiden käyttö edellyttää PostGIS-laajennuksen asentamisen.

```
su -i
apt-get update
apt-get install postgis postgresql-11-postgis-2.5

```









# Peruskäyttöjärjestelmän asennus
Käyttöjärjestelmänä on Debian 10.2. Asennus tehtiin suomeksi, jolloin saatiin maa-asetukset tietokantakäyttöön sopiviksi.

| Asetus | Arvo |
|---|---|
| Host name | postgres |
| Network | firma.intra |
| Super User | root |
| Super User password | Q2werty |
| User Full Name | Patrick Lindström |
| User Name | patricklindstrom |
| User Password | Q2werty |
| Desktop Enviroment | KDE Plasma |

## VMware Tools
VMWare Tools -asennus ei onnistu 10.2 versioon puuttuvien kirjastojen takia. Tästä syystä asennettiin Open VM Tools.

```
apt-get update
apt-get install open-vm-tools
```
# EDB PostgreSQL

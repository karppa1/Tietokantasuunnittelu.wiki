# Vaatimusmäärittely

## Kuljetusseuranta/rahtikirjanpito
## <Työryhmän numero ja jäsenet>
### Versio 0.101 (10.3.2016)
________________________________________

## 1. Johdanto
Ohjelmisto tehdään Jyväskylän Logistiikkakeskukselle ja sen on tarkoitus toimia rahtikirjanpito- sekä kuljetustenseurantajärjestelmänä. Tavoitteena on hallita ja hakea tietoa siitä, kuinka paljon ja minkälaista materiaalia Logistiikkakeskukseen päivittäin saapuu. Sovelluksen pitää pystyä tuottamaan erillaisia raportteja mm. kuljetusten määristä, materiaaleista, ajankohdista sekä poikkeuksista ja häiriöistä kuormien purkutilanteissa. 

## 2. Yleiskuvaus
Järjestelmä sijoitetaan Logistiikkakeskuksen verkkolevylle. Toteutustyökalusuositus: MySql, käyttöliittymä: Microsoft Access 2013. Käyttäjät: Vastaanottaja, (kuljettaja), purkaja, työnjohtaja, päällikkö ja varastotyöntekijä, joilla kaikilla on eritasoiset käyttöoikeudet. 
Kuljetuksissa on mukana myös ns. erikoisrahteja (esim. PV ja ITL), joiden purkaminen vaatii työnjohdon valvonnan ja tapahtuman kuittaamisen purkajan lisäksi. 

## 3. Toiminnot
### Pakollisia toimintoja ovat: 
1.	Rahtitietojen (päivämäärä, saapumisaika, varaumat, materiaali, -määrä, -tyyppi -> yksikkö esim. kollia, litraa) lisäys. 
2.	Kuljettajan tietojen (nimi, kuljetusfirma, lähtöaika, allekirjoitus) lisäys. 
3.	Raportti rahdeista (esim. kuljetusfirma, materiaali, -määrä, -tyyppi, purkuaika, varaumat) lajiteltuna päivämäärän ja kellonajan mukaan. 

### Tärkeitä toimintoja ovat: 
1.	Kuorman purkutietojen (purkualue, purkaja, purkuaika, purkajan kuittaus, syy purkuajan ylitykseen) hallinta. 

### Toimintoja joita on hyvä olla: 
1.	Rahdin sisällön (rahtikirjan numero/ID, materiaalin toimittaja) hallinta. 

## 4. Muut ominaisuudet
// -- vaiheessa...
Suorituskyky: vasteajat perus-PC:llä (Windows 7, jossa 4GB RAM ja 3 GHz:n prosessori n. 10000 rivin tietomäärällä) alle 1 sekunti. Käytettävyys: Järjestelmää on pystyttävä käyttämään häiriöttömästi ja yhtäaikaisesti 5-10 verkkoon liitetyllä tietokoneella. Arvosana asteikolla 1-3 pitää olla vähintään 3 (testaajana toimeksiantaja). 

Tervetuloa opetusTukiAutomaatio repositoryn wikiin!
Tässä kokeillaan, miten tätä voi käyttää kehityksen apuna. Tavallisesti tiedon vaihtoon käytetään yrityksissä työkalua nimeltä Confluence. Wiki-työkalut voi toimia Confluence-työkalun korvikkeena, koska ne toimivat samaan tapaan. Confluencessa on enemmän automaatiota.
Tässä listataan vaatimukset ja tehtävät ennenkuin niistä tehdään kanban-boardille issue-komponentteja. 

Toinen työn tuki jota tutkitaan on Githubin discussions. Nämä molemmat työkalut, wiki ja discussions ovat repositoryyn sidoksissa. Oletettavasti ne ovat hyödyllisiä työkaluja työn teon tukeen. 

* [vaatimukset](https://github.com/DigiRatkaisunToteutus/opetusTukiAutomaatio/wiki/vaatimuspuu) puurakenteena
* [Tehtävälista](tehtävälista), alustava. 
* [Testilinkki](testi) 
* [Prosessikaavioita](./prosessit/indeksi)

# Työskentelyohjeita
Päivittyy sitä mukaa kun opitaan uutta

## riittävän kommitin määritelmä
* Hyväksyttyyn prosessi-askeleen toteutukseen vaaditaan yksi merkittävä kommitti. 
* Jos kommitissa seuraavat kolme tiedostoa se on merkittävä: 
    * dokumentointi: Lisää työnkulkutason dokumenttiin toteuttamasi askel (avainsana) purettuna aliaskeliksi mermaid flowchart-kaaviona. Samaan dokumenttiin tekstikuvausta askelista. 
    * Toteutus: robotti (askel työnkulkurobotti-tiedostoon + resurssitiedosto jossa aliaskeleet). 
* kommittien toimintaa pitää demonstroida, eli ajaa se onnistuneesti
    * Teette "sprint preview"-nauhoitteen. 

## Tiimi-branchin kanssa työskentely
Tiimin jäsenillä on tietenkin oma paikallinen repo ja siinä tiimin oma branch johon tiimin jäsen tekee muutoksia. 
Kun muutos on valmis se viedään tiimin haaraan muiden tiimin jäsenien käyttöä varten. 
[chatgpt-generoidut-ohjeet tiimin branchin käyttöön](TeamBranchInstructions.md)

# Asennusohjeita ja ongelman selvitystä
[Robot framework täydentäviä asennusohjeita](RobotFramework)

# Resources hakemiston käytön pohdinta
[ChatGPT:n generoima](resources-hakemisto) ohje miten resources hakemistoa voisi käyttää automaattisesti. 
käytämme suhteellista hakemistoviittausta robot-tiedostojen sisällä: Option 1 tuossa ylläolevassa linkissä. 
# 2_2 Opintojaksojen arviointi ja tuki
* Vapaamuotoisien [tehtävälistojen](../../tehtävälista.md#tehtävien-ajantasainen-formatiivinen-arviointi) perusteella rakennetaan työnkulkukaavioita vuokaaviomuodossa. Tarpeen mukaan tehdään sitä tukeva tekstidokumentti. 
* Ehdotan ryhmille seuraavaa työskentelytapaa: 
1. aloita askeleen tekeminen. 
2. Kun olet jonkin aikaa tehnyt, mieti pitäisikö askel purkaa useammaksi selkeyden vuoksi. 
    * Huomaa että osa askeleesta toteutetaan resurssitiedostossa. 
3. Tee graafinen esitys muutoksista ja esitä se asiakkaan edustajalle (eli opettajale) hyväksyttäväksi 
* **HUOM: opettaja jakaa tehtävät, jokaiselle tulee eri prosessiaskel.**
* **tehtävät jaetaan lähtökohtaisesti zoom tapaamisissa**

# 2_2_0 Mene kurssisivulle
* 2_2_0_1 kirjaudu moodleen
* 2_2_0_2 Näytä kaikki kurssit
* 2_2_0_3 Etsi kurssi 
* 2_2_0_4 Klikkaa kurssin nimeä

# 2_2_1 Valmistelu, ajetaan pari kertaa alkuvaihessa.
* 2_2_1_1 Kirjaudu moodleen
* 2_2_1_2 Hae kurssin osallistujayhteenveto
* 2_2_1_3 Siirrä ladattu tiedosto käsiteltäväksi
* 2_2_1_4 aja createExcelForGrading.py ja anna parametriksi ladatun tiedoston nimi
* 2_2_1_5 poista output.xls turhat sarakkeet
* 2_2_1_6 kopioi tiedot arviointityökirjaan ryhmien tiedot-välilehdelle
* 2_2_1_7 Vie sähköpostiosoitteet välilehdille "RyhmäOsioArviointi" ja "KOONTI"
```mermaid
---
title: 2.2.1 Valmistelu
---
flowchart LR
    start@{ shape: circ, label: "Start" }
    stop@{ shape: dbl-circ, label: "Stop" }
    MKirj(2_2_1_1 <br> Kirjaudu moodleen)
    2_pr(2_2_1_2 Hae kurssin osallistujayhteenveto)
    3_pr([2.2.1.3 Siirrä <br>ladattu tiedosto])
    4_pr([2_2_1_4 aja createExcelForGrading.py]) 
    5_pr([2_2_1_5 poista output.xls turhat sarakkeet])
    6_pr([2_2_1_6 kopioi tiedot arviointityökirjaan])
    7_pr([2_2_1_7 Vie sähköpostiosoitteet välilehdille])
    start---MKirj---2_pr---3_pr---4_pr---5_pr---6_pr---7_pr---8_pr---stop

```


# 2_2_2 Quiz- Tehtävien lataaminen
* 2_2_2_1 Lataa kaikki quiz tulokset hakemistoon quizzes
* 2_2_2_2 Nimeä ne juoksevalla numerolla 1_quiz... jne
* 2_2_2_3 lataa kurssin osallistujalista
* 2_2_2_4 aja KaikkiQuizzesExceliin.py, parametriksi osallistujalista
* 2_2_2_5 Avaa allResults.xlsx
* 2_2_2_6 kopioi tiedot arvointiexelin välilehdelle "QuizReal" (huomioi kaavat)
```mermaid
---
title: 2.2.2 Quiz-tehtävien lataaminen 
---
flowchart LR
    start@{ shape: circ, label: "Start" }
    stop@{ shape: dbl-circ, label: "Stop" }
    1_pr([2_2_2_1 Lataa kaikki quiz tulokset])
    2_pr([2_2_2_2 Nimeä ne juoksevalla numerolla])
    3_pr([2_2_2_3 lataa kurssin osallistujalista])
    4_pr([2_2_2_4 aja KaikkiQuizzesExceliin.py])
    5_pr([2_2_2_5 Avaa allResults.xlsx])
    6_pr([2_2_2_6 kopioi tiedot arvointiexeliin])
    start---1_pr---2_pr---3_pr---4_pr---5_pr---6_pr---stop
```
# 2_2_2_A Quiz- Tehtävien lataaminen PAREMPI VAIHTOEHTO
* 2_2_2_1 Lataa arviointikirja
* 2_2_2_2 Avaa ladattu exceli
* 2_2_2_3 kopioi ladatusta sähköpostiosoite ja moduulitentit-sarakkeet
* 2_2_2_4 Avaa arviointiexceli
* 2_2_2_5 liitä tiedot arvointiexelin välilehdelle "QuizReal" (huomioi kaavat)
```mermaid
---
title: 2.2.2 A Quiz-tehtävien lataaminen 
---
flowchart LR
    start@{ shape: circ, label: "Start" }
    stop@{ shape: dbl-circ, label: "Stop" }
    1_pr([2_2_2_1 Lataa arviointikirja])
    2_pr([2_2_2_2 Avaa ladattu exceli])
    3_pr([2_2_2_3 kopioi ladatusta sähköpostiosoite ja moduulitentit-sarakkeet])
    4_pr([2_2_2_4 Avaa arviointiexceli])
    5_pr([2_2_2_5 liitä tiedot arvointiexelin välilehdelle QuizReal])
    start---1_pr---2_pr---3_pr---4_pr---5_pr---stop

```


# 2_2_3 Keskusteluryhmien lataaminen
* HUOM käyttäjän askelia voi joutua muuttamaan RPA:n tarpeisiin. Yritetty sitä tässä. Alkuperäinen [työnkulku](../../tehtävälista.md#alkuperäinen-keskusteluryhmä--toiminnan-nauhoite)
## askeleet
* 2_2_3_1 Listaa kaikki forum aktiviteetit
* 2_2_3_2 jos on seuraava forum, avaa se, muuten mene askeleeseen 2_2_3_10
* 2_2_3_3 avaa seuraava forum
* 2_2_3_4 from-to ruksit pois
* 2_2_3_5 muihin kenttiin ruksit
* 2_2_3_6 valitse lataus-tyypiksi json
* 2_2_3_7 Nimeä ladattu juoksevalla numerolla (esim 1_disc.json)
* 2_2_3_8 siirrä tiedosto kansioon "discussions"
* 2_2_3_9 palaa askeleeseen 2_2_3_2
* 2_2_3_10 aja discussionAnalysis.py, anna parametriksi osallistujalista (ladattu aiemmin)
* 2_2_3_11 avaa generoitu allDiscussions.xlsx
* 2_2_3_12 Kopioi kaikki tiedot arviointiexcelin välilehdelle "Discussions" 
```mermaid
---
title: 2.2.3 keskustelu-tehtävien lataaminen 
---
flowchart LR
    decis@{ shape: diamond, label: "Decision" }
    start@{ shape: circ, label: "Start" }
    stop@{ shape: dbl-circ, label: "Stop" }
    1_pr([2_2_3_1 Listaa kaikki forum aktiviteetit])
    2_pr([2_2_3_2 jos on seuraava forum])
    3_pr([2_2_3_3 avaa seuraava forum])
    4_pr([2_2_3_4 from-to ruksit pois])
    5_pr([2_2_3_5 muihin kenttiin ruksit])
    6_pr([2_2_3_6 valitse lataus-tyypiksi json])
    7_pr([2_2_3_7 Nimeä ladattu tiedosto<br> juoksevalla numerolla])
    8_pr([2_2_3_8 siirrä tiedosto kansioon 'discussions'])
    9_pr([2_2_3_9 palaa askeleeseen 2_2_3_2])
    10_pr([2_2_3_10 aja discussionAnalysis.py])
    11_pr([2_2_3_11 avaa generoitu allDiscussions.xlsx])    
    12_pr([2_2_3_12 Kopioi tiedot arviointiexcelin])

    decis --listalla tavaraa --> Discus
    Discus --seuraava-->2_pr
        start--->1_pr-->2_pr
        2_pr-->decis
        decis-- lista loppu -->  Loppu --> stop

    subgraph Discus
        direction TB
        3_pr-->4_pr-->5_pr-->6_pr-->7_pr-->8_pr-->9_pr
    end

    subgraph Loppu
        direction TB
        10_pr --> 11_pr --> 12_pr

    end

```

# 2_2_4 Lataa muut tehtävät
* 2_2_4_1 lataa ajankäyttösuunnitelmat
* 2_2_4_2 lataa miellekartat
* 2_2_4_3 lataa projektinauhoitteet
* 2_2_4_4 kopioi juureen ja aja handle_all_task_zips.py 
```mermaid
---
title: 2.2.4 Lataa muut tehtävät
---
flowchart LR
    start@{ shape: circ, label: "Start" }
    stop@{ shape: dbl-circ, label: "Stop" }
    1_pr([2_2_4_1 lataa ajankäyttösuunnitelmat])
    2_pr([2_2_4_2 lataa miellekartat])
    3_pr([2_2_4_3 lataa projektinauhoitteet])
    4_pr([2_2_4_4 kopioi juureen ja aja handle_all_task_zips])

    start-->1_pr-->2_pr-->3_pr-->4_pr-->stop

```
# 2_2_5 Lataa tentin tulokset
* 2_2_5_1 Etsi ja avaa tentti TENTINNIMI
* 2_2_5_2 Lataa tentin tulokset exelinä
* 2_2_5_3 Kopioi tulokset arviointiexelin välilehteen Tentti 
  

# 2_2_6 Tee arvointi
* Tätä ei voi automatisoida.
* Jokaista tehtävää kohden 
    *  Jokaista opiskelijaa kohden
        * Kirjallinen arvointi,
            * missä parannettavaa - lista
            * mikä hyvää - lista 
            * Kirjoita "hampurilaispalaute"
        * Pistearviointi 

# 2_2_6 Ryhmien muodostamisen tuki
* 2_2_6_1 etsi yhden hengen ryhmät
* 2_2_6_2 Jokaista ryhmää kohti
* 2_2_6_3 ae opiskelutahti-tavoite
* 2_2_6_4 hae arvosanatavoite
* 2_2_6_5 hae osaamisarvio
* 2_2_6_6 hae viimeisin käynti työtilassa
* 2_2_6_7 Kun kaikki haettu tee exceli

# 2_2_7 Ajastettu robotin ajo-muistutus ja ajo
Tätä ei ehkä kannata automatisoida
Tarkasta kerran päivässä kalenteri
Jos kalenterissa on jonkin automaation ajo, lähetä siitä muistutus ajo-linkin kanssa. 
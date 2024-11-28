# Tehtävät
Osaa näistä ei välttämättä voi automatisoida. 
Nämä ovat työmuistiinpanoja. **Lue 2_2_Opintojaksojen_arvointi_ja_tuki.md**. Siinä on askeleet joita aletaan toteuttaa tässä projektissa.
## toteutuksen osat ja integrointi
### Kurssivalmistelut-prosessi (2-taso)
* youtube videon valmistelu materiaaliksi 
* Esitysmateriaalin teko 
    * vapaamuotoisesta tekstistä
    * Vanhojen kurssimateriaalien paloittelu lyhyemmiksi
    * Intro ja outro-diojen automaattinen tekeminen 
        * Introon se missä ollaan menossa
        * Outroon aktivoiva kysymys pohdittavaksi

* Tenttikysymysten tekeminen
* Kurssin suunnittelua tukeva sisällysluettelo 
    * moduuli-listasta
    * Moduulilistan generointi vanhasta paloitellusta materiaalista
* kurssin kaikkien videoiden asettaminen julkisiksi/yksityisiksi kalturassa
* Kurssin tallenteiden tekeminen
    * Lyhyiden nauhotteiden tekeminen
    * Kurssin videoiden uppaaminen kansiosta kalturaan kerralla. 
    * videoiden asettaminen julkisiksi.
### Arvioinnin ja opetuksen tuki
* hampurilaispalaute tehtävästä chatgpt-avusteisesti. annetaan "hyvää" lista "parannettavaa" lista. 
#### keskustelutehtävien tarkastelun automatisointi
* Pitää saaada keskustelut helposti ja nopeasti analysoitua, jotta voi ottaa kohdistetusti osaa keskusteluun (tämä liittyy [ainakin seuraavaan vaatimukseen](./vaatimuspuu.md#on-tuettava-ja-seurattava-vuorovaikutusta-riittävällä-tasolla-automaattisesti))
##### alkuperäinen keskusteluryhmä- toiminnan "nauhoite"
* lataa keskustelut kansioon taskDiscussions
    1. oikean puolen valikko -> näytä forum aktiviteetit
    2. Jokaiselle forumille tee
        * Lataa jsonit.     
            1. more->
            2. export->
            3. from-to ruksit pois
            4. muihin ruksit
            5. valitse tyypiksi json
        * nimeä ladattu tiedosto juoksevasti 1_disc.json jne
* aja discussionAnalysis.py, anna parametriksi osallistujalista (ladattu aiemmin)
* avaa generoitu allDiscussions.xlsx
* Kopioi kaikki tiedot arviointiexcelin välilehdelle 



### git-projektitehtävän arviointi
* git repositoryjen analyysi arvointia varten
    * team branch-analyysi arviointia varten
    * main branch-analyysi arviointia varten
    * Arvioi kommittien merkittävyys
        * laske merkittävät kommitit erikseen kaikista kommiteista
        * Merkittävyyden kriteereinä. 
            * min-max-merkkimäärä, 
            * avainsanojen määrä
            * työnkulku askelien määrä, 
            * Jos kommitissa seuraavat kolme tiedostoa se on merkittävä: 
                * dokumentointi: Lisää työnkulkutason dokumenttiin toteuttamasi askel (avainsana) purettuna aliaskeliksi mermaid flowchart-kaaviona. Samaan dokumenttiin tekstikuvausta askelista. 
                * Toteutus: robotti (askel työnkulkurobotti-tiedostoon + resurssitiedosto jossa aliaskeleet). 

* project kanban historian analyysi: https://github.blog/news-insights/see-your-project-s-history-with-the-activity-view/. where is project activity view github
    * You can use Pulse to see an overview of a repository's pull request, issue, and commit activity.

### Tehtävien ajantasainen formatiivinen arviointi
* Moodlen automaatio
    * kirjaudu moodleen
    * Hae tehtävä-data moodlesta
* Excel-automaatio: puhdas exceli pohjalle tähän, undo estettu. 
    * Python skriptien tuotokset arviointitaulukkoon
* Python automaatio
    * jokainen tekemäni käsiohjeistuksen askel yksi kerralllaan
* Testidatan generointi työtä varten. 

### Kurssiarvosanan antaminen
* Arviointikirja: Arvosana-excelin download ja upload, arvosana-excelin vienti toiseen exceliin. Arvosana-exelin tuonti pois tuosta toisesta excelistä uploadausta varten. 
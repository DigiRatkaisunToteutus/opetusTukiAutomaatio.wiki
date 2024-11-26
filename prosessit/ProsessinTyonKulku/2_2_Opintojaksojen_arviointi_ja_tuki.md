# 2_2 Opintojaksojen arviointi ja tuki
Vapaamuotoisien [tehtävälistojen](../../tehtävälista.md#tehtävien-ajantasainen-formatiivinen-arviointi) perusteella rakennetaan työnkulkukaavioita vuokaaviomuodossa. Tarpeen mukaan tehdään sitä tukeva tekstidokumentti. 

```mermaid
flowchart LR
    start@{ shape: circ, label: "Start" }
    stop@{ shape: dbl-circ, label: "Stop" }
    MKirj(kirjaudu moodleen)
    HaeTehtävät(Hae tehtävät json moodlesta)
    start---MKirj---HaeTehtävät---stop

```
# Valmistelu, ajetaan pari kertaa alkuvaihessa.
* Kirjaudu moodleen 
* Hae kurssin osallistujayhteenveto
* Siirrä ladattu tiedosto suoritushakemistoon
* aja createExcelForGrading.py ja anna parametriksi ladatun tiedoston nimi
* aja createExcelForGrading.py
* poista output.xls ylimääräiset sarakkeet
* kopioi lopputulos arviointityökirjaan ryhmien tiedot-välilehdelle
* Vie sähköpostiosoitteet välilehdille "RyhmäOsioArviointi" ja "KOONTI"

# Tehtävien lataaminen
* Lataa kaikki quiz tulokset hakemistoon quizzes
* Nimeä ne juoksevalla numerolla 1_quiz... jne
* lataa kurssin osallistujalista
* aja KaikkiQuizzesExceliin.py, parametriksi osallistujalista
* Avaa allResults.xlsx
* kopioi tiedot arvointiexelin välilehdelle "QuizReal"

# Keskusteluryhmien lataaminen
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

# Lataa muut tehtävät
* lataa ajankäyttösuunnitelmat
* lataa miellekartat
* lataa projektinauhoitteet



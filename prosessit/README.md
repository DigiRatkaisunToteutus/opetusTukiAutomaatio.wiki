```mermaid
---
title: PROSESSIKARTTA V0
---
flowchart 
    id1["Kor<br>kea<br>kou<br>lu<br>lain<br>sää<br>dän<br>tö"]
    id2["Ope<br>tus-<br>mi<br>nis<br>ter<br>iön<br>ohj<br>aus"]
    id3["laa<br>dun<br>var<br>mis<br>tus<br>jär<br>jes<br>tel<br>mät"]
    id4["Am<br>mat<br>ti<br>kor<br>kea<br>kou<br>lu<br>tut<br>kin<br>not"]

subgraph Tulos
    id4
end

subgraph prosessit
    direction RL
    tuki_ylä@{ shape: trap-t, label: "Tukitoiminnot käyttötuki " }
    P_1["1 e-oppimispalvelut/LMS tuki"]
    P_2[2 Opetuksen toteutusprosessi]
    P_3[3 Opinnäytteen tekoprosessi]
    tuki_ala@{ shape: trap-b, label: "Tukitoiminnot Hallinto, kirjanpito yms" }
end
subgraph syöte
    direction TB
    id1
    id2
    id3
end
```
```mermaid
---
title: Taso 2 Toimintamalli.
---
flowchart RL
subgraph    2 OPETUKSEN TOTEUTUS
subgraph  
   pr_1("2.1 Kurssivalmistelut <br> ➕")
   pr_2("2.2 Opintojakson <br> arviointi ja tuki <br> ➕")
   pr_3("2.3 Projektitehtävän jatkuva arviointi <br> ➕")
end

subgraph   
   pr_4("2.4 Kurssiarvosanan antaminen <br> ➕")
   pr_5("2.5 Opintojaksojen kalenteri-aikataulutus <br> ➕")
   pr_6("2.6 Virallisen toteutussuunnitelman kirjaaminen <br> ➕")
end
end
```
* [2.1 Kurssivalmistelut](./ProsessinTyonKulku/2.1_kurssivalmistelut.md)
* [2.2 Opintojaksojen arviointi ja tuki](./ProsessinTyonKulku/2_2_Opintojaksojen_arviointi_ja_tuki.md)
* [2.3 Projektitehtävän jatkuva arviointi](./ProsessinTyonKulku/projektitehtävän_jatkuva_arviointi.md)
* [2.4 Kurssiarvosanan antaminen](./ProsessinTyonKulku/projektitehtävän_jatkuva_arviointi.md)
* [2.6 Virallisen toteutussuunnitelman kirjaaminen](./ProsessinTyonKulku/2_6_Virallisen_toteutussuunnitelman_kirjaaminen.md)
* [2.5 Opintojaksojen kalenteri-aikataulutus](./ProsessinTyonKulku/2_5_Opintojaksojen_kalenteri-aikataulutus%20.md)
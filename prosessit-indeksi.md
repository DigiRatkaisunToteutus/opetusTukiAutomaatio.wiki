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

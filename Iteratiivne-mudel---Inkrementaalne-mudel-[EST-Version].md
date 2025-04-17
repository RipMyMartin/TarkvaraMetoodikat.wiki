# **Iteratiivne mudel / Inkrementaalne mudel**

## **Iteratiivne mudel**

### **Definitsioon oma sõnadega**
Iteratiivne mudel on tarkvaraarendusprotsess, kus arendustööd viiakse läbi tsükliliselt, järk-järgult täiustades toote funktsioone ja omadusi. Igas tsüklis (või iteratsioonis) arendatakse süsteemi osa, millele järgneb testimine, hindamine ja täiendamine järgmises iteratsioonis. Põhimõtteks on pidev tagasiside saamine ja toote arendamise täiendamine, et saavutada lõppversioon.

### **Peamised omadused**
1. **Tsüklilisus** – Iga iteratsioon sisaldab kõiki tarkvaraarenduse etappe (nõuded, disain, arendus, testimine).
2. **Tagasiside integreerimine** – Pärast iga iteratsiooni saab arendustiim tagasisidet, mis suunab järgmisi samme.
3. **Prototüüpide täiustamine** – Esialgsed prototüübid arenevad järk-järgult, muutes neid iga tsükliga täiuslikumaks.
4. **Paindlikkus muutustes** – Iteratiivne lähenemine võimaldab kiiresti reageerida muutuvatele nõudmistele ja välistada vigu varases faasis.
5. **Kohanduvus lõppkasutaja vajadustele** – Arendatakse vastavalt sellele, mis on lõppkasutaja poolt kõige rohkem soovitud ja vajalik.

### **Iteratsiooni näide**
Näide: Oletame, et arendatakse e-kaubanduse rakendust. Esimeses iteratsioonis arendatakse välja ainult toote vaatamise funktsionaalsus. Teises iteratsioonis lisatakse ostukorv, kolmandas iteratsioonis maksemeetodid ja lõpptootes on täisfunktsionaalne platvorm, kus on võimalik lisada tooteid, vaadata neid, osta ja maksta.

### **Lisa skeem või joonis**
![Iteratiivne tsükkel](https://upload.wikimedia.org/wikipedia/commons/4/4b/Iterative_Software_Development_1.jpg)

### **Eelised**
1. **Varajane tagasiside** – Aitab vältida suuri vigu, kuna toote täiustamine toimub pidevalt.
2. **Pidev täiustamine** – Iga iteratsiooniga saab arendatud toode lähemale lõppversioonile.
3. **Madalam risk** – Kuna toode areneeb samm-sammult, on lihtsam tuvastada ja lahendada probleeme.

### **Puudused**
1. **Aja ja ressursi raiskamine** – Kui tagasiside on puudulik või mitte adekvaatne, võivad iteratsioonid minna valesse suunda ja kasutada liiga palju ressursse.
   - Näide: kui prototüübi esialgne versioon ei vasta täielikult kliendi ootustele, võib järgmine iteratsioon olla liiga kallis ja aega raiskav.
   
2. **Puuduv lõppotsus** – Kuna lõppversioon areneb pidevalt, võib olla raske määratleda lõpp-punkti, millal toode on valmis.
   - Näide: kliendid võivad alati tahta uusi funktsioone, mistõttu arendus võib muutuda lõputuks.

---

## **Inkrementaalne mudel**

### **Definitsioon oma sõnadega**
Inkrementaalne arendusmudel põhineb tarkvara arendamisel samm-sammult, kus iga etapp lisab toote juurde uusi funktsioone või täiustab olemasolevaid. Erinevalt iteratiivsest mudelist ei arendata kogu süsteemi algusest lõpuni igas tsüklis, vaid iga uus inkrement (samm) lisab väärtust juba olemasolevale süsteemile.

### **Peamised etapid**
1. **Nõuded** – Esiteks määratletakse projekti põhifunktsioonsus ja olulised nõuded.
2. **Disain** – Põhineb esialgsetel nõudmistel, kuid võimaldab järgmistel sammudel funktsionaalsuse täiendamist.
3. **Arendus** – Igas etapis arendatakse välja ainult osa süsteemi funktsionaalsusest, näiteks esimene versioon sisaldab ainult põhifunktsioone.
4. **Testimine** – Iga inkrementi testitakse iseseisvalt, et tagada kvaliteedi tase.
5. **Kohandamine** – Lõpptootet arendatakse järk-järgult, lähtudes arenduse käigus saadud tagasisidest.

### **Inkrementide näide**
Näide: Eeldame, et arendatakse uut suhtlusvõrgustiku rakendust. Esimeses inkrementis lisatakse ainult kasutajate loomine ja profiilide vaatamine. Teises inkrementis lisatakse sõnumite saatmise funktsioon. Kolmandas inkrementis, lisatakse sõbrakutse ja sõprade nimekiri. Lõpuks arendatakse välja täiustatud vestluse ja muud funktsioonid.

### **Lisa skeem või joonis**
![Inkrementaalne arendus](https://upload.wikimedia.org/wikipedia/commons/d/d2/Incremental_Development_illustration.png)

### **Eelised**
1. **Kiire algus** – Esimene versioon toimetatakse kiiresti valmis, andes võimaluse kiiresti turule tulla.
2. **Vähenenud arendusaeg** – Kuna süsteemi osad arendatakse paralleelselt, võib lõppversioon jõuda turule kiiremini.
3. **Lihtne hallata** – Väikesed muutused on kergemini hallatavad ja neid on lihtsam rakendada.

### **Puudused**
1. **Madal algusfunktsionaalsus** – Esimesed inkreendid sisaldavad sageli ainult minimaalset funktsioonsust, mis võib alguses põhjustada madalat kasutajate rahulolu.
   - Näide: esialgne rakendus ei pruugi pakkuda kõiki vajalikke funktsioone, mis võivad kasutaja jaoks olla oluline.
   
2. **Süntaksitõrkeid on raske tuvastada** – Kuna iga inkrement võib sisaldada uusi funktsioone, võib esineda vigu, mis tekivad uue funktsionaalsuse lisamisel.
   - Näide: uus funktsioon võib koguda rohkem vigu, kui arendajad ei suuda kõiki lisafunktsioone õigesti testida.

---

## **Võrdlus: Iteratiivne vs Inkrementaalne**

| **Kriteerium**                       | **Iteratiivne mudel**                      | **Inkrementaalne mudel**                     |
|--------------------------------------|------------------------------------------|--------------------------------------------|
| **Lähenemine**                       | Tsükliline, pidev täiendamine            | Järk-järguline, funktsionaalsuse lisamine   |
| **Tagasiside sagedus**               | Pidev tagasiside iga iteratsiooni lõpus  | Tagasiside saadakse iga inkrementi lõpus   |
| **Sobivus projekti tüübi järgi**     | Sobib hästi keerukatele projektidele, kus funktsioonide täpsus on tähtis | Sobib kiireks turuletoomiseks ja lihtsamate projektide jaoks |
| **Riskide juhtimine**                | Väheneb, kuna iga tsükkel pakub võimaluse riske tuvastada ja parandada | Riskid võivad olla suuremad, kuna süsteemi terviklikkus ei ole kohe nähtav |
| **Funktsionaalsuse valmimise järjekord** | Funktsioonide täiendamine iga iteratsiooniga | Funktsionaalsus on jagatud inkrementideks, iga inkrement lisab täiendavat funktsionaalsust |

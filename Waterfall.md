Waterfall
## What is Waterfall Methodology
Waterfall ehk tarkvaraarenduse kaskaadiline „veejooksu“ mudel on üks [projektijuhtimises](https://kokoc.com/blog/upravlenie-proektami-chto-eto) kasutatavatest metoodikatest.

Kaskadimudel põhineb arendusetappide järjestikulisel täitmisel. Sellisel juhul ei ole eelmiste etappide juurde tagasi pöördumine või etappide vahel hüppamine lubatud.

![1](https://github.com/user-attachments/assets/20fc5399-041a-44f4-9166-92bb5de338f7)

Metoodika teistes versioonides võib olla rohkem või vähem etappe. Näiteks võib esimene etapp olla tooteidee kujundamine ja alles seejärel selle suhtes nõuete sõnastamine. Ja testimisele järgneb peaaegu alati tuvastatud puuduste kõrvaldamine. Ja nii edasi, kuid kõige olulisem on see, et järgmine etapp algab alles siis, kui eelmine etapp on edukalt lõpetatud.

Veejooksu arengumudeli omadused

Erinevalt teistest metoodikatest on Waterfall'i peamine omadus see, et tal puudub igasugune paindlikkus. Agile'i või Scrumi puhul võivad etapid kulgeda paralleelselt ning peaaegu kõik muudatused ja tagasipöördumised eelmiste etappide juurde on võimalikud. Näiteks võib toote osi paigaldada ja testida juba ammu enne, kui tervikpilt hakkab välja kujunema. Tarkvara saab „timmida“ ja ümber kujundada selle käigus.

Seetõttu on disainil üks peamisi rolle kaskaadimudelis. Projekteerimisel tuleb kaaluda kõiki võimalikke stsenaariume ja kõrvaldada vead. Üks sulgemisviga võib kogu projekti rööbastelt välja viia: vahepealset [testimist] ei ole (https://kokoc.com/blog/a-b-testirovanie-chto-eto-takoe-etapy-i-instrumenty/), testitakse valmis toode.

See on nagu lennuki ehitamine: kui projekteerija ja planeerija on arvutanud rümba tugevuse valesti, siis selgub see alles katsetamise käigus, kui lennuk tõuseb õhku ja langeb õhus laiali, et seda kõige liialdatumalt väljendada.

##  Kuidas Waterfall töötab

Nõuete määratlus. Tehnilised (sisuliselt - [TORi koostamine](https://kokoc.com/blog/tz-na-razrabotku-sajta-primer) programmeerijatele), rahalised (eelarve määratlemine), ajalised (projekti elluviimise tingimused) jne. Jämedalt öeldes peaks olema selline ja selline mäng, kangelane jookseb ja tulistab vaenlasi, eelarve miljon dollarit, ajakava 24 kuud. Ainult et täpsemalt.
    Disain. Selles etapis pakitakse kõik nõuded dokumentatsiooni. Programmeerijate jaoks on see mänguloogika, kangelase disain ja muu. Projekteerimine on üks pikimaid arendusetappe kaskaadimudeli raames. Me rääkisime juba vigade maksumusest.
    Rakendamine. Tegelikult [koodi kirjutamine](https://kokoc.com/blog/yazyk-programmirovaniya) vastavalt eelmistes etappides välja töötatud dokumentatsioonile.
    Rakendamine: programmiosade ühendamine ühtseks tervikuks.
    Testimine: valmis mängu kontrollimine vigade suhtes. Õigem oleks seda etappi nimetada kasutuselevõtu etapiks: kõik avastatud vead kõrvaldatakse kas testijate või testimisosakonna programmeerijate poolt. Keegi ei saada midagi ülevaatamiseks: pidage meeles, et eelmistesse etappidesse ei ole võimalik tagasi pöörduda.
    Paigaldamine. Laiemas mõttes - toote turuleviimine ja selle paigaldamine lõppkasutajate seadmetesse (kui räägime karbiversioonist) või juurdepääs pilvele (kui räägime SaaS-mudelist).
    Tehniline tugi. Toote hooldamine töös: [uuenduste avaldamine](https://kokoc.com/blog/redizajn-sajta), veaparandused jne.
## Veepaiskumismudeli eelised ja puudused

Kõige olulisem puudus on võimetus midagi muuta, kui arendusprotsess on juba alanud. Kui klient tuleb poolel teel mõistusele ja otsustab tarkvarale [uut funktsionaalsust](https://kokoc.com/blog/update/) lisada, tuleb kõik uuesti teha. Paindlikkus on null.
    See on pikk ja kallis, kui võrrelda seda agiilsete metoodikatega.
    Üks toode - üks projekt. Arendust ei saa laiendada teisele tarkvarale. Puudub mitmekülgsus või võimalus kasutada projekti mallidena. Seega...
...pikk ja kallis. Lihtne näide: ühe majaprojektiga saab ehitada ükskõik kui palju maju. Aga siin ei saa seda teha: üks programm - üks projekt, seega on see kallim ja pikem.
    Vaja on palju töötajaid: arendajad, disainerid, [analüütikud](https://kokoc.com/blog/web/), [programmeerijad](https://kokoc.com/blog/python-razrabotchik-kto-eto/), [testijad](https://kokoc.com/blog/kto-takoj-testirovshchik/) jne.
    Kogu projekti edu kriitiline sõltuvus disaini ja dokumentatsiooni arendamise kvaliteedist.
    Testimine toimub lõpus. Kui avastatakse fataalseid vigu, tehakse kõik uuesti algusest peale.
    Arendusprotsessi liigne bürokraatlikuks muutmine. Sageli tõusevad tarkvara kvaliteedi ja kliendi rahulolu asemel esiplaanile sellised parameetrid nagu tööjõukulud, töömahukus ja muud asjad, mis ei ole toote kvaliteediga seotud.

    Improvisatsiooniks ei ole ruumi. Kui ühel täitjatest on idee toote parandamiseks, ei ole seda võimalik realiseerid
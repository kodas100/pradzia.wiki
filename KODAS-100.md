# TESTUOJAM WIKI!

# KODAS 100
Kodas 100 yra visuomeninė iniciatyva skirta pagerinti Lietuvos sveikatos apsaugos informacinę sistemą ir sukurti pagrindą kitų Lietuvos informacinių sistemų tobulinimo iniciatyvoms.
https://kodas100.lt

## Įvadas
Ši iniciatyva gimė matant kaip neefektyviai tvarkomas valstybinis IT ūkis. Išleidžiama 40 mln. eurų. Sukuriama sistema, kuri net po pusės metų po paleidimo stringa.

Pradiniame etape buvo pastebėti šie dabartinės sistemos trūkumai: interoparability - Dauguma sveikatos sistemos įstaigų neprisijungia arba turi savo sistemą, kuri neprijunta; sistemos greitis -  kuo daugiau receptų asmeniui yra išrašyta anksčiau, tuo ilgiau krauna. Dideli duomenų bazės (Oracle) palaikymo kaštai.
Projekto metu bus bandoma įsigilinti į suinteresuotų šalių poreikius, sistemos trūkumų priežastis bei pasiūlyti sistemos patobulinimus, kurie darbą su sistema padarytų spartesnį:
* "User experience" patobulinimai - net jei sistema lėta, jeigu užduočių atlikimui reikalinga mažiau žingsnių - galutinio vartotojo UX pagerėja.
* Techninės optimizacijos - pataisymai galintys atnešti didžiausią spartos prieaugį investuojant mažiausiai lėšų/laiko (neoptimalių užklausų patobulinimas, nebūtinų nuotolinių užklausų optimizavimas (pvz. atliekant tik po pareikalavimo iš vartotojo) it pan.)
* Serverinės optimizacijos - duomenų bazės, OS ir kitų komponentų konfigūracijos patobulinimai leidžiantys geriau išnaudoti turimą tech. įrangą.
* Kaštų optimizacijos - brangių/perteklinių komponentų pakeitimas atviro kodo analogais (jau minėta Oracle -> PostgreSQL migracija)
* Darbo optimizacijos - neautomatizuotų procesų palengvinimas ar automatizavimas (rodos minėta, kad gydytojai po darbo turi atlikti veiksmus su tos dienos vizitais - galbūt galima pasidomėti, kiek iš tų darbų būtų galima automatizuoti)

## Kodas 100 - Tikslas 
Atnaujinti Lietuvos sveikatos apsaugos informacinę sistemą.
Šis projektas - pavyzdys, kaip visuomenė gali prisidėti prie valstybės atviro kodo IT sistemų kūrimo.

## Roadmap
1. Sukurti svetainę, kurioje pateikiama informacija, kas per iššūkis, kokie tikslai, terminai.
2. Užtikrinti vyriausybės pagalbą, kad piliečių pagalba būtų priimta.
3. Suformuoti modernius IT sistemų kūrimo principus (Open source, GitHub, ir t.t.). Taip pat užtikrinti, jog sistemos yra nuolat tobulinamos, vystomos ir kaip įmanoma arčiau naujausių standartų (kad nebūtų tokių dalykų kaip "veikia tik su X naršykle", 10 metų vėluojama su responsivess, vartotojai ir UX pasktinėje vietoje).


## PLANAS A: IŠŠŪKIS PRIIMAMAS (darbai)

1. Išnagrinėti specifikacija.
1. Surasti kontaktus galinčius supažindinti su projekto teisiniais ir techniniais aspektais.
1. Susipažinti su technologijomis naudotomis kuriant sistemą.
1. Surinkti komandą turinčią patirties dirbti su naudojamomis ar analogiškomis technologijomis.
1. Pasiskirstyti atsakomybėmis ir darbais/sritimis (UX, kodo optimizacijos, serverio optimizacijos, kaštų optimizacijos ir t.t.) 
   * Išsiaiškinti pagrindinius naudotojų poreikius ir nusiskundimus (UX sritis)
   * Išsiaiškinti pagrindinius "karštuosius taškus" sistemose (kodo optimizavimo sritis)
   * Atlikti serverių resursų, apkrovų ir konfigūracijų auditą (serverio sritis)
   * Įvertinti Oracle ir Postgresql suderinamumą bei galimybę migruoti (kaštų sritis)
   * Pasinaudojant UX srities žmonių atradimais ir įžvalgomis įvertinti galimybę automatizuoti dalį užduočių (darbo sritis)
1. Dirbti iteracijomis (Išsigryninti smulkius tikslus, dirbti ties jų įgyvendinimu, reguliariai susitikti aptarimui - ir vėl išsigryninti sekančius smulkius tikslus).
   
## Kodas 100 Komanda
- Paulius Rimavičius - idėjos iniciatorius
- Justina Marija Jančiauskienė. Community manager (Bendruomenes vadove/koordinatore/globėja>)
- Tomas Smagurauskas - atsakingas už numatytą analitinę dalį
- Donatas Prialgauskas - projekto vadovas


## Suinteresuotos šalys
1. Jaunųjų gydytojų asociacija (JGA)
2. Sveikatos apsaugos ministerija
3. VUL SK (?)
4. Registru centro sveikatos skyrius. Skyriaus vedėja Audronė Ciesiūnienė http://bit.ly/2iLUrc6. 
5. EuroRec http://www.eurorec.org/

# Situacijos analizė

## Registrų Centro paaiškinimai
1. Sistema veikia REST api pagrindu, naudojamas FHIR(HL7)[https://en.wikipedia.org/wiki/Health_Level_7] (medicininiams duomenims skirtas) REST formatas. Problema, kad darant užklausas per REST nėra ribojamas duomenų kiekis, t.y. galima suformuoti užklausą, kuri gražina visus duomenis, nėra nustatytas joks maksimalus LIMITAS. Tokios užklausos pjauna DB. Išorinės sistemos kurios jungiasi prie API, kurių yra apie 30, tiesiog laiks nuo laiko "užmuša" DB. 
2. Sistemos gamintojas suprojektavo sistemą taip, kad gavus kažkokią užklausą į REST api, ta užklausa yra konvertuojama į SQL užklausą, t.y. nėra individualių SQL užklausų, kurias galima būtų tiuninti.
3. Yra keletas lentelių, į kurias yra "loginama" visi vartotojų veiksmai (na toks savotiškas logas į DB, kas labai smarkiai užkrauna DB), ir vartotojai daro SELECT'us iš tų lentelių, kad gautų prieigos teises. Gaunasi, kad sistema, norėdama užtikrinti, ar vartotojas gali pasiekti kažkokią informaciją, turi daryti FULL SCAN per lentelę iš 100 milijonų įrašų (O tų įrašų kiekis kaupiasi eksponentišai, po kelių mėn. gali būti ir milijardas įrašų).
4. RC viską iš esmės nori spręsti pirkdami naujus core'us, naujas licencijas ir tt.

Kiti duomenys, ką pavyko surinkti:
- Šiuo metu naudojami 3 fiziniai Oracle DB serveriai, po 6 core'us, Enterprise licencijos (standartinė kaina $50k). 3x6x50k = $900k už licencijas. Šiuo metu vyksta/vyko konkursas nupirkti naujų core'ų ir naujų Oracle DB licencijų.
- Platforma: JAVA SPRING ir kiti JAVA framework'ai, hibernate ORM.
- Galėtumėm gauti labiausiai stabdančias "Slow queries", per ministeriją (nepasižimėjau kurią).
- Concurrent user'ių būna iki kelių šimtų vienu metu.
- Kiekvieną dieną RC veikimo ataskaitą siunčia į ministeriją, pej jie pasidalintų galėtumėm gauti. Bandėm įrodyti, kad gal viešai tiesiog tą statistiką įdėtų, nesėkmingai.

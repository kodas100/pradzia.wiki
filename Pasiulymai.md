Idėjų sąrašas
Šiame dokumente galite aprašyti savo idėjas. Visi, kuriems būtų įdomu prisijungti prie tam tikros dalies, nurodykite savo vardą ir sritį kurioje galėtumėte būti naudingi. Pasirašykite po idėja tik tuo atveju, jei rimtai svarstytumėte prisidėti prie įgyvendinimo.

#1 Sukurti pilnai veikiančią IT sistemą ligoninei
Problema
Sprendimas
Komanda
#2 Padaryti visų e-sveikatos servisų monitoringą
Problema
Sprendimas
Komanda
#3 Perrašyti ESPBI IS nuo nulio
Problema
Sprendimas
Komanda
#4 Web UI skirtas šeimos gydytojo darbo vietai
Problema
Sprendimas
Variantai
Komanda
#5 Web UI skirtas registracijai pas gydytoją
Problema
Sprendimas
Komanda
#6 Paciento ligos istorijos Web UI
Problema
Sprendimas
Komanda
#7 Pagalbinė automatizuota priemonė diagnozei nustatyti
Problema
Sprendimas
Komanda
#8 Naršyklės priedas UI taisymui
Problema
Sprendimas
Tikslas
#9 Pilnai sutvarkyti pasirinktą “user story”
Problema
Sprendimas
Komanda


#1 Sukurti pilnai veikiančią IT sistemą ligoninei
Problema
Ligoninėse įdiegta daug skirtingų IT sistemų. Dalis jų nebepalaikomos, todėl bet kokios integracijos su centrinėmis duomenų stotimis ar kitomis bendromis IT sistemomis tampa neįmanoma užduotimi. Be to, už mokesčių mokėtojų pinigus sukuria daug skirtingų sistemų, kurioms prižiūrėti reikia atskirų biudžetų. Švaistomi pinigai.
Sprendimas
Pasirinkti vieną konkrečią ligoninę ir sukurti pilnai veikiančią, integruotą ir standartizuotą (bent core) IT sistemą ir ją įdiegti. Taip bus galima įrodyti, jog pasitelkiant atvirą kodą, bendruomenę galima sukurti veikiantį IT produktą, įdiegti jį valstybinėje įstaigoje ir užtikrinti ilgalaikį jos palaikymą.
Komanda
Donatas Prialgauskas
Mantas Zimnickas, Python, Ansible, PostgreSQL
Aleksandr Golubovskij, Node.js, php, js, vagrant, ansible, sql, nosql
#2 Padaryti visų e-sveikatos servisų monitoringą
Problema
Nėra viešai prieinamo realaus laiko visų servisų monitoringo. Atskiros sistemos dalys daro monitoringą, tačiau stebį tik savo paslaugas.
Sprendimas
Padaryti monitoringo priemonę, kuri stebėtų ar servisai gyvi, kiek laiko trunka užklausos, būtų laiko juosta kurioje būtų fiksuojama kiek laiko servisai buvo nepasiekiami.

Tech variantai:
ELK
Komanda
Mantas Zimnickas, Python, Ansible
Aleksandr Golubovskij
#3 Perrašyti ESPBI IS nuo nulio
Problema
ESPBI IS pastatyta ant Oracle duomenų bazės, Oracle licencijos kainuoja didelius pinigus, kiekvienais metais. Tai reiškia, kad tokiai sistemai palaikyti nuolat reikės pinigų dėl vendor lock-in. Be to, sistema yra uždaro kodo, turinti fiksuotą garantinį laikotarpį, todėl neaišku, kas bus, kai baigsis garantija. Be to, esamas įgyvendinimas nėra labai optimalus. Abejonių kelianti asmens duomenų apsaugos realizacija.
Sprendimas
Kadangi su ESPBI IS yra padaryta daug integracijų, tai neišvengiamai reikia HL7 FHIR protokolo. Be to, norint pakeisti esamą ESPBI IS, reikėtų suderinamumo ir su esamu įgyvendinimu, kad pereinamuoju laikotarpiu, integracijos galėtų pasirinkti per kurią centrinę saugyklą vykdo mainus.

Gal būt nėra būtina įgyvendinti absoliučiai visą HL7 protokolą, tik dalis, kurios naudojamos.

Visa tai turėtų būti daroma naudojant atviro kodo duomenų bazę, kad nereikėtų kiekvienais metais mokėti už licencijas.

Visa tai turėtų būti įgyvendinta skiriant ypatingą dėmesį asmens duomenų apsaugai ir suderinamumui su GDPR.
Komanda
Mantas Zimnickas, Python, Ansible
Aidis Stukas, Python programuotojas

#4 Web UI skirtas šeimos gydytojo darbo vietai
Problema
Yra daug įvairių HISų (Health IS) naudojamų gydymo įstaigose. Kai kurios iš jų veikia gerai ir turi gerą integraciją su ESPBI IS, tačiau jos dažniausiai naudojamos didelėse gydymo įstaigose, brangiai kainuoja ir yra per didelės mažoms šeimos klinikoms. Kitos HIS sistemos yra prastai palaikomos, su pasibaigusia priežiūros garantija, neturinčios arba turinčios prastą integraciją su ESPBI IS.
Sprendimas
Sukurti Web UI skirtą šeimos gydytojams, įgyvendinant esmines funkcijas, kurių reikia šeimos gydytojams. UI turėtų būti greitas ir pritaikytas pagal šeimos gydytojų darbo specifiką, kad naudotis būtų ypač paprasta ir tai veiktų greičiau nei popieriniai variantai.

Sistema turėtų turėti gerą ir greitą integraciją su ESPBI IS.

Sistemos diegimas turėtų būti labai paprastas ir automatizuotas, kad prireikus tą pačią sistemą būtų galima įdiegti kitoms įstaigoms. Ypač mažoms įstaigos turėtų būti pasiūlyta hosted paslauga.
Variantai
Lygiai tą patį galima įgyvendinti ir kitoms darbo vietoms:
Stomatologai
Tyrimų laborantai
?
Komanda
Mantas Zimnickas, Python, Ansible, PostgreSQL
#5 Web UI skirtas registracijai pas gydytoją
Problema
Nėra patogios priemonės registravimuisi pas gydytoją bet kurioje gydymo įstaigoje.
Sprendimas
Patogus Web UI skirtas registracija pas gydytoją ar norint užsirašyti tyrimams ar kokiai nors procedūrai. Toks įrankis galėtų automatiškai atlikti paiešką artimiausių gydymo įstaigų pagal geografinę vietovę, kurioje yra laisvi gydytojai kurie specializuojasi tam tikroje srityje. Galėtų būti galimybė reitinguoti gydytojus, pagal pacientų atsiliepimus.

Užsirašius pas gydytoją, būtų siunčiamas priminimas, apie užsirašymą. Galėtų būti pateikta informacija kaip patekti pas gydytoją, kuriame aukšte, korpuse yra kabinetas ir pan.
Komanda
Mantas Zimnickas, Python, Ansible, PostgreSQL
#6 Paciento ligos istorijos Web UI
Problema
Nėra patogios priemonės pacientui susipažinti su savo ligos istorija ir su gydymo ar tyrimų rezultatais, gydytojo išvadomis ir pan.
Sprendimas
Web UI, kuris leistų peržiūrėti paciento ligos istoriją, gydymo ar tyrimų rezultatus, gydytojo išvadas. Turėtų būti galimybė pasiteirauti gydytojo dėl išvadų ar tyrimo rezultatų, jei kažkas neaišku.
Komanda


#7 Pagalbinė automatizuota priemonė diagnozei nustatyti
https://github.com/Kodas100/Pagalbine-automatizuota-priemone-diagnozei-nustatyti
Problema
Tais atvejais, kai susirgimas nėra rimtas ir reikia paprasčiausios konsultacijos, registravimasis vizitui ir vykimas pas gydytoją gali atimti daug laiko. Todėl dažnai pacientai gali nuspręsti nesikreipti pas gydytoją iš vis.
Sprendimas
Prieš registruojantis pas gydytoją, kai susirgimas nėra rimtas, gali užtekti konsultacijos su gydytoju nuotoliniu būdu. Taip būtų sutaupytas gydytojo ir paciento laikas. Jei gydytojas nuspręstų, kad reikia kokių nors tyrimų, galėtų pacientą siųsti atlikti tyrimų ir tada pateikti galutinę išvadą gavęs tyrimo rezultatus.

Sistema galėtų automatiškai apsimokyti pagal pateiktus klausimus ir atsakymus ir pasiekus aukštą tikslumą, tam tikromis situacijomis galėtų konsultuoti pacientą automatiškai, be gydytojo įsikišimo.
Komanda
Mantas Zimnickas, Python programuotojas
Aidis Stukas, Python programuotojas
Aleksandr Golubovskij

#8 Naršyklės priedas UI taisymui
Problema
Esamų sistemų UI ir onboarding sistemos nėra patogios gydytojams suvesti informaciją ir nesant esminės informacijos sistema negali funkcionuoti
Sprendimas
Išsirinkti vieną daugiausiai naudojamą HIS, kuris yra prieinamas per naršyklę. Naršyklės priedas turėtų pagerinti UI funkcionalumą. Taip pat pateikti onboarding sistemą.
Tikslas
Sumažinti paciento vizito duomenų įvedimą šeimos gydytojui vienoje sistemoje daugiau nei 10%.
Pros: 
Neturėtų būti reikalingas valstybinis palaikymas
Galima naudoti agile iteracinį metodą
Cons:
Priklausoma nuo esamos sistemos greičio
Gali reikėti intensyvaus palaikymo norint, kad sistema nelūžtų (galima ją išjungti jei nepalaikomas esamas puslapis)
Procsas:
Šeimos gydytojų stebėjimas
Reikia bent savaitę praleisti sėdint už bent 10 gydytojų ir detalizuoti procesus, kuriuos jie jau dabar vykdo.
HIS pasirinkimas.
Reikia atrinkti  HIS, kuris gydytojams - vartotojams prieinamas per naršyklę įdiegtas daugelio gydymo institucijų, kurių bent dauguma yra prijungta prie centrinės sistemos ir yra gydymo institucija ar gydytojų grupė, kuri sutiktu įsipareigoti testuoti.
Saugumo įvertinimas.
Ar legaliai gydytojai  gali įdiegti priedus į savo naršykles
Ar nėra teisinių kliūčių koreguoti HIS
Neoptimalių procesų taisymas
Neoptimalių procesų indentifikvimas.
Galimų sprendimų pasiūlymas ir aptarimas kartu su gydytojais ir inžinieriais
Sprendimų įgyvendimas
Sprendimų testavimas
Sprendimų koregavimas
Sprendimų efektyvumo tikslo įvardijimas ir testavimo ir koregavimo ciklas iki to tikslo pasiekimas (cikle turi būti įvertinimas)
Resursų poreikis:
2-3 mid lygio JavaScript progamuotojų intensyvus laiko poreikiu
1-2 dizaineris/ UX specialistas intensyviu laiko poreikiu
1 teisininkas/ reguliavimo sistemų žinovas minimaliu laiko poreikiu (kas svaitę į agile susitikimus)
2-5 nespecializuoti darbuotojai intensyviu laiko poreikiu ribotą trukmę (gydytojų stebėjimui ir procesų surašymui)
Darbo vietos
#9 Pilnai sutvarkyti pasirinktą “user story”
Problema
eSveikata yra tik bendrinis pavadinimas apimantis daug skirtingų sistemų. RC teigimų jų dalis veikia “pakankamai” stabiliai. Nepaisant to, galutinis vartotojas bendra sistema naudotis, t.y. atlikti konkretų veiksmą, negali. Kur yra trikdžiai, kurios visos “dėlionės” dalys užstringa niekas nežino ir patikrinti negali.
Sprendimas
Pasirinkti konkretų scenarijų ir užtikrinti, jog jis veiktų visuomet stabiliai, be trikdžių. Tam reikia analizės ir pakeitimų ne vienoje sistemoje, bet tie paketimai turėtų būti pakankamai maži ir nesudėtingi.

Temos:
Kaip pacientas, noriu įsigyti receptinį vaistą (e. recepto išrašymas, jo panaudojimas iškart po vizito pas gydytoją bet kurioje vaistinėje)
Kaip pacientas, noriu matyti visą savo ligos istoriją vienoje vietoje
Kaip pacientas, noriu suteikti leidimą matyti visą mano ligos istoriją bet kuriam gydytojui
....
Komanda
…


#10 Padaryti wrapperį dabartiniam ESPBI API
Problema
Dabartinis ESPBI API yra labai sudėtingas, sunku su juo integruotis. Kaip pats RC sako, dėl blogo jo naudojimo laužiama jų sistemą ir t.t.
Sprendimas
Sukurti wrapperį ESPBI servisams (galėtų būti pvz.: SOAP tipo)(tik ne soap)(pridursiu, kad dabartiniai espbi servisai ištikrųjų yra RPC tipo, tai nežinau kiek čia daug pasirinkimo yra), kuris turėtų aiškiai apibrėžtas operacijas, kurias ištikrųjų yra galima daryti su ESPBI web servisais. Esveikatą integruojančios įstaigos kreiptųsi į wrapperį naudojantį paprastus protokolus, o wrapperis tas užklausas išverstų į sudėtingas ESPBI naudojamas užklausas. Implementacija, kaip wrapperis kviestų ESPBI web servisus galėtų būti padaryta “tinkamai”, tai yra kad kiek galima mažiau laužtų RC serverius ar naudotų kitus palankesnius metodus toms operacijoms atlikti. Gydymo įstaigos naudodamos šį wrapperį, galėtų lengviau integruotis su ESPBI ir tą integraciją atlikti tinkamesniu būdu.
Kritika
Mano manymu, kiekvienas Web UI turėtų turėti ESPBI wrapperį, kuris komunikuotų su ESPBI ir atiduoti duomenis tokiu pavidalu, kurio reikia frontendui. Todėl tokio atskiro projekto matyt nelabai reikia? -- Mantas Zimnickas
Wrapperis labiau liečia tą problemą, kad bet koks bendravimas tiesiogiai su ESPBI yra tikrai gana sudėtingas, tai aš siūlyčiau uždėti abstrakcijos lygmenį ant dabartinio API, kad visiem taptų lengviau juo naudotis. Kiekienam UI ar dar kam kurti wrapperį (kurio tikrai reikės norint bent kažką panašaus į normalų bendravimą su espbi turėti) nebūtų labai tikslinga ir pareikalautų gana daug resursų. -- Tomas Smagurauskas
Komanda
Tomas Smagurauskas, .NET


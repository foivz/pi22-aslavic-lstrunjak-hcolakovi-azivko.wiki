# 2. Specifikacija korisničkih/softverskih zahtjeva
## 2.1. Uvod
### 2.1.1. Svrha dokumenta
Ovaj dokument je namijenjen članovima tima ali isto tako i svakome tko ima pristup programskog kodu aplikacije i administratorska prava. U ovom dokumentu bavit ćemo se funkcionalnostima aplikacije te detaljnom opisu samih funkcionalnosti u raznim pogledima. Grafički ćemo prikazati razne dijagrame funkcionalnosti i dizajn same aplikacije kako bismo olakšali razumijevanje aplikacije na razini developera ali i korisnika.

### 2.1.2. Opseg
Problemsko rješenje softvera je smanjivanje redova i fizičke prisutnosti pri kupnji karte za autobus. Kako bi uvijek bili prvi na redu za kupnju autobusne karte i imali real-time informaciju o statusu slobodnih sjedala na neki način bi automatizirali taj proces. Puno manje vremena bi se trošilo na putovanje do prve autobusne stanice i kupnje karata te bi se eliminiralo nezadovoljstvo ukoliko nema slobodnih mjesta jer bi to već unaprijed mogli predvidjeti. Ovo rješenje nije potpuno novo ali bi nadogradilo sustav za kupnju karata u državi jer se karte trenutno prodaju na više stranica. Ovim bismo softverom centralizirali taj postupak tako da korisnik ne bi trebao tražiti dostupnost i cijenu karte na raznim stranicama već bi ova aplikacija bila rješenje za taj problem. 

### 2.1.3. Definicije i korišteni pojmovi

### 2.1.4. Reference

### 2.1.5. Struktura dokumenta
U nastavku ćemo opisati kako softver radi, detaljno opisati njegove funkcionalnosti i navesti koje smo tehnologije koristili i kako smo ih koristili u izradi konceptualnog i programskog rješenja.

## 2.2. Općeniti opis
### 2.2.1. Perspektiva proizvoda
### 2.2.2. Funkcije proizvoda
Glavne funkcije proizvoda:

**Pregled autobusnih linija** - registriranim i neregistriranim korisnicima je omogućen pregled autobusnih linija. Korisnik odabire liniju i autobus kojim želi putovati i nakon toga može kupiti kartu za putovanje.

**Dodavanje autobusnih linija** - administrator će imati opciju da dodaje, briše i ažurira linije u samoj aplikaciji. Na taj način su omogućene real-time informacije o dostupnim linijama kako korisnik ne bi odabrato liniju koja više ne postoji ili trenutno nije u funkciji.

**Kupnja i rezervacija karata** - nakon što korisnici pregledaju linije i odaberu liniju i autobus kojim želi putovati omogućena je funkcionalnost kupnje karata. Korisnik ima izbor odabira vrste karte i nekih dodatnih opcija te nakon toga vrši kupovinu same karte. 

**Pregled korisničkog profila i povijesti putovanja** - korisniku je omogućen pregled profila kako bi vidio točnost informacija ili promijenio neke. Isto tako, na korisničkom profilu se nalazi gumb koji otvara povijest putovanja. Povijest putovanja prikazuje sve karte koje je korisnik kupio odnosno svaka karta zapravo označuje putovanje. 

### 2.2.3. Karakteristike korisnika
**Admin**

Admin ima najveću ovlast od svih uloga. On spada pod vlasnika aplikacije odnosno ima sva prava koja dolaze s aplikacijom.

**Registrirani korisnik**

Registrirani korisnik je korisnik koji može pregledavati linije, kupiti kartu, sortirati linije po polazištu, odredištu i datumu, te koristiti aplikaciju kako je ona namijenjena za korisnike koji imaju kreiran račun. Za korisnika koji ima kreiran račun omogućeno je i to da pregleda svoj profil te povijest karata koje je kupovao. 

**Neregistrirani korisnik**

Neregistrirani korisnik ima najmanje prava. On može pregledavati linije kako bi imao neku informaciju o polasku i cijeni karte ali kako bi kupio kartu i koristio funkcionalnosti aplikacije mora se registrirati. Osim pregleda linija omogućeno je da ponuđene linije sortira po polazištu ili odredištu kako bi imao olakšan pronalazk željene linije.

## 2.3. Funkcionalni zahtjevi

Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01 | Login | Da bi se iskoristio maksimalni potencijal aplikacije potrebno se prijaviti (logirati). Prijaviti se mogu svi oni korisnici koji imaju kreiran račun. Prilikom prijave vrši se provjera ispravnosti podataka, te da li je korisnik uopće unio podatke. Podatke koje je potrebno unijeti su korisničko ime i lozinka. Ukoliko korisnik nije unio podatke a želi se prijaviti dobit će poruku od sustava kako mora popuniti sva polja. Nadalje, ukoliko korisnik unese podatke, no oni se ne budu podudarali sa onim u bazi podataka, korisnik će dobiti poruku od sustava kako korisničko ime ili lozinka nisu točni. I na kraju, ukoliko korisnik unese točne podatke onda je prijava uspješna i korisnik se redirektuje na početnu stranicu registriranog korisnika ili pak početnu stranicu admina u ovisnosti od uloge samog korisnika | Hasan Čolaković
F02 | Registracija u sustav | Neregistrirani korisnik je ograničen sa korištenjem funkcija aplikacije te kako bi u potpunosti mogao kupiti kartu mora se registrirati. Do registracije se dolazi na "Guest" izborniku. Podaci koje korisnik mora unijeti prilikom registracije su ime, prezime, email, korisničko ime, lozinka te broj mobitela. Ako korisnik ne unese pravilno upisane podatke dobit će povratnu obavijest te na taj način može vrlo lako ispraviti grešku i registrirati se u sustav aplikacije. Isto tako će dobiti poruku ukoliko je korisnik s istim podacima već registriran | Andrija Živko
F03 | Profil korisnika | Svaki registrirani korisnik ima svoj profil gdje može pristupiti svojim podacima i promijeniti ih. Kad se korisnik logira i nalazi se na glavnom izborniku može klikom na ikonu profila ili gumbom doći do svojeg profila. Tamo se nalazi njegova slike, kartki uvid u karte koje je kupio te njegovi podaci. Ukoliko želi promijeniti podatke može to napraviti. Ako su promijenjeni podaci u neodgovarajućem formatu aplikacija će obavijestiti korisnika te on može odustati ili ispraviti pogreške. Na profilu isto tako može vidjeti brojeve karata koje je kupio, svi ostali podaci o kartama se nalaze na povijesti karata. Uz sve to, korisnik može odabrati sliku sa računala i promijeniti je | Andrija Živko
F04 | Pregled i filtriranje rasporeda vožnje | Jedna od najvažnijih funkcionalnosti ove aplikacije jeste upravo pregled i filtriranje rasporeda vožnje/linija. Zbog iznimne važnosti ova funkcionalnosti će biti omogućena svakom korisniku aplikacije, bez obzira da li je registriran ili ne. Ova funkcionalnost omogućava korisniku da ima uvid u sve linije, koje imaju naravno različito polazište, odredište, broj slobodnih mjesta i slično. Za svaku liniju korisnik ima i opciju detaljnijeg prikaza linije gdje će imati specificirane informacije kao što su koji je autoprijevoznik zadužen za tu liniju, koliki je broj mjesta u autobusu te cijena za regularnu kartu. Ono što je važno spomenuti jeste da ova funkcionalnost omogućava da korisniku stavi do znanja koje linije nemaju trenutno više slobodnih mjesta tako što su obojene u crveno kako korisnik ne bi planirao koristiti upravo tu liniju. I na kraju, kao šlag na tortu, korisniku je omogućeno i filtriranje linija kako bi što brže pronašao određeno odredište. Funkcionalnost filtriranja linija urađena je na nekoliko različitih načina. Jedna od njih jeste uz pomoć OnKeyPress event-a, dok su druge na osnovu polazišta, odredišta ili pak datuma i vremena polaska određenog autobusa za određenu liniju | Hasan Čolaković
F05 | Kupovina karte i ispis računa | Kako bi korisnik koristio našu uslugu kupnje karte mora ručno ili filterima pronaći liniju kojom želi putovati. Tada može kupiti kartu i odabrati dodane opcije kod kupnje karte. Opcije koje su moguće su vrsta karte koja može biti regularna, studentska ili umirovljenička. Uz navedene opcije korisnik može odabrati želi li kupiti povratnu kartu ili prenositi dodatnu prtljagu. U svakom koraku korisniku je ispisana cijena karte kako bi on mogao odabrati opciju koja njemu odgovara. Ukoliko korisnik želi u ovom koraku promijeniti liniju može to naprav iti odabirom na opciju "Odaberi drugu liniju". Kupnjom karte se korisnika obavještava o uspjehu kupnje same karte te mu se prikazuje račun kojeg on može ispisati ukoliko je to potrebno. Svoju kartu tada može pronaći na svojem profilu ili na povijesti putovanja | Andrija Živko
F06 | Unos novih linija prijevoza | Unos novih linija prijevoza je funkcionalnost koju jedino imaju admini aplikacije. Kroz ovu funkcionalnost dodatno se dodaje fleksibilnost aplikaciji tako što se može upravljati i samim linijama koje su ključne za ovu aplikaciju. Prilikom kreiranja nove linije admin će imati zasebnu formu kao i nekoliko drugih olakšavajućih stvari. Npr. prilikom definiranja polazišta i odredišta linije, umjesto ručnog unošenja gradova, admin će moći uz pomoć comboBox-ova odabrati grad za polazište i odredište te na taj način ubrzati sami proces kreiranja nove linije. Osim toga, kod definiranja autoprijevoznika za tu liniju, admin neće morati brinuti o tome da li je unio dobar ID, nego će imati popis svih autoprijevoznika u tom trenutku te će se za ispravno dodjeljivanje tog autoprijevoznika njegovom ID-u pobrinuti programski kod u pozadini | Hasan Čolaković
F07 | Ograničenja | Još jedna jako važna funkcionalnost ove aplikacije jesu ograničenja koja dižu rejting aplikacije kao i zadovoljstvo korisnika. Potreba za jednom ovakvom funkcionalnošću je i više nego važna iz mnogo razloga. Sa ograničenjima mi poboljšavamo korisničko iskustvo, edukujemo korisnika o pravilima korištenja aplikacije kroz povratnu poruku te na kraju, ali ništa manje važno, sprječavamo rušenje aplikacije usljed nepravilnog korištenja iste. Naime, kao najbolji primjer možemo navesti da kada korisnik želi kupiti kartu za određenu liniju, međutim, za tu liniju su već popunjena sva slobodna mjesta, te korisnik bez obzira na to odluči pokušati kupiti kartu za liniju. Inače, dogodilo bi se rušenje aplikacije, međutim, sa ovom funkcionalnošću mi smo spriječili da se nešto takvo dogodi jer smo unaprijed predvidjeli da bi se nešto takvo moglo dogoditi. Na kraju, korisnik koji pokuša kupiti kartu za koju nema više slobodnih mjesta dobit će povratnu poruku iz koje može naučiti i samo funkcioniranje aplikacije. No, naravno, to nisu sva ograničenja koja ova aplikacija posjeduje. Ova aplikacija neće dozvoliti korisniku da se registrira sa onim korisničkim imenom koje je već u bazi podataka, admin neće moći kod ažuriranja postojećih linija slučajno ili namjerno staviti da je broj slobodnih mjesta veći od ukupnog broja mjesta u autobusu i slično | Hasan Čolaković
F08 | Povijest putovanja | Kod kupnje karte korisnik ima mogućnost uvida u sva putovanja. Ta funkcionalnost se nalazi na profilu korisnika prilikom odabira opcije "Prikaži karte". Na formi povijesti putovanja se nalaze svi detalji o kartama koje je korisnik kupio i one služe kao dokaz o kupnji karte. Svaki puta kada korisnik kupuje novu kartu, ovdje se genereira ista karta za budući pregled. | Andrija Živko

## 2.4. Nefunkcionalni zahtjevi
| Nefunkcionalni zahtjev      | Opis                               |
|-----------------------------|------------------------------------|
| Pouzdanost                  | Pouzdanost softvera odnosi se na rad bez grešaka kod korištenja aplikacije odnosno grešaka u programskom kodu. Kako bi izbjegli sve greške aplikaciju smo testirali više puta u svim slučajevima korištenja.|
| Performansa                 | Performansa aplikacije se odnosi na brzinu rada aplikacije odnosno smanjenje nekog čekanja ili učitavanja na minimum. Kako bi aplikacija radila bez ikakvog rasipanja vremena pojednostavili smo GUI i nismo koristili animacije ni neke zahtjevne komponente                                       |
| Korisničko sučelje          | Korisničko sučelje je kreirano tako da je na prvi pogled jasno i intuitivno za upotrebu, čak i bez uputa. Sučelje je modernizirano ali ne previše kako aplikacija nebi gubila na performansama. Ukoliko korisnicni imaju problema s navigacijom u aplikaciji u svakom koraku oni mogu pritisnuti tipku F1 i na taj način doći do uputa za korištenje.                                       |
| Održivost                   | Aplikacija je s lakoćom održiva te se mogu dodavati, mijenjati i brisati linije. Programski kod je čist i čitljiv te je time ostvarena laka nadogradnja u budućnosti ukoliko će to biti potrebno.                                    |


# 2.4.1. Izgled softvera
Kod izgleda aplikacije pazili smo da su neke forme izgledom već poznate od prije odnosno standardizirane po lokacijama gumbova i polja za upis nekih podataka. Tako su na primjer prijava i registracija napravljene na način da izgledaju slično kao i na drugim poznatim softverima. 


# 2.4.2. Upotrebljivost softvera


# 2.5. Skice zaslona

**Slika početnog zaslona**

![](https://i.imgur.com/ku6ljRi.png)

***

**Forma glavnog sučelja**

![](https://i.imgur.com/krYSuCA.png)

***

**Forma za kupovinu karte**

![](https://i.imgur.com/mTYE9rj.png)

***

**Forma za registraciju**

![](https://i.imgur.com/WKzkptu.png)

***

**Forma za dodavanje nove linije**

![image](https://user-images.githubusercontent.com/47536035/177331390-9da61abe-ecd3-4e39-9fc6-0785d33d4647.png)

***

**Forma profila korisnika**

![](https://i.imgur.com/rz8839i.png)

***

**Forma povijesti putovanja**

![](https://i.imgur.com/HoePXHP.png)

***

**Račun karte**

![](https://i.imgur.com/hQouOQo.png)

# 3. Dizajn softverskog sustava

## 3.1. Use-case dijagrami

**_Use-case dijagram_**

U nastavku ćemo opisati slučaj korištenja sustava od strane neregistriranog i registriranog korisnika te admina. Naime, neregistrirani korisnik može aktivirati dva slučaja korištenja, a to su pregled linija i registracija u sustav. Pregled linija je slučaj korištenja koji je proširen njihovim filtriranjem te prikazom detaljnih informacija o određenoj liniji. Naime, neregistrirani korisnik će moći filtrirati sve postojeće linije po odredištu, te imati uvid u detaljne informacije za određenu liniju kao što su cijena regularne (obične) karte, kojem autoprijevozniku je dodijeljena, koliki je broj mjesta i slično.
Korištenje sustava od strane registriranog korisnika i admina je jako slična, skoro pa identična, s tim da će admin moći raditi sve što i registrirani korisnik, te dodatno imati opciju manipuliranja linijama kao što je dodavanje nove linije, ažuriranje i brisanje postojeće linije. Svaki registrirani korisnik i admin će imati iste mogućnosti kao i neregistrirani korisnik, s jako važnim dodacima, a to su kupovina karte za određenu liniju, profil korisnika te će imati uvid u povijest svojih putovanja. Da bi korisnik mogao uspješno kupiti kartu, pregledati svoj profil i povijest putovanja, potrebna je prijava u sustav. I na kraju, kada je korisnik završio sa korištenjem sustava može aktivirati slučaj odjave korisnika.

![image](https://i.imgur.com/5DBzGg8.jpg)

## 3.2. Login
Kod funkcionalnosti login korisnik unosi korisničko ime i lozinku te nakon toga pritisne gumb prijavi se. Aplikacija vrši provjeru unešenih podataka i na temelju toga korisniku vraća povratnu informaciju ukoliko su podaci krivi ili u slučaju kada su podaci točni otvara formu glavnog izbornika. Kroz ovu formu prolazi svaki korisnik ili admin ukoliko želi ući u sustav, koristiti aplikaciju i iskoristiti njen potencijal. To je obavezni korak kao i sigurnosna provjera. Podaci koje aplikacija provjerava su zapisani u bazi podataka. 

## 3.2.1. Dijagram klasa

![](https://i.imgur.com/ePC4sGL.jpg)

## 3.2.2. Dijagram aktivnosti

![](https://i.imgur.com/cLUnIFP.jpg)

## 3.2.3. Dijagram slijeda 

![](https://i.imgur.com/BQsa1iK.jpg)

## 3.2.4. Podatkovni skup

Atribut| Tip podataka | Obavezni podatak (da/ne) 
-------| ------------ | ----------------------- |
korisnicko_ime | string | da
lozinka | string | da

Ukoliko korisnik pritisne gumb "Prijavi se" bez da je unio korisničko ime ili lozinku, tada će sustav ispisati poruku "Morate unijeti korisničko ime i lozinku". Također, ako korisnik unese potrebne podatke, međutim, pogriješi korisničko ime ili lozinku sustav će ispisati poruku "Korisničko ime ili lozinka nisu točni".

## 3.2.5. Ekrani

![](https://i.imgur.com/YaXlxz3.png)


## 3.3. Registracija u sustav
Registracija u sustav označava prijavu novog korisnika u sustav. Proces je koncipiran da korisnik unosi sve obavezne podatke računa kako bi se registrirao (ime, prezime, broj mobitela, email, korisničko ime i lozinka). Na temelju tih podataka aplikacija prvo provjerava jesi li podaci unešeni u ispravnom formatu te postoji li takav korisnik već u sustavu. Podatke o korisničkim računa s kojima provjerava vrijednosti unešene u textbox-ove vadi iz baze podataka. 

## 3.3.1. Dijagram klasa

![](https://i.imgur.com/un8eaDb.png)

## 3.3.2. Dijagram aktivnosti

![](https://i.imgur.com/qaNHYzl.png)

## 3.3.3. Dijagram slijeda

![](https://i.imgur.com/saqjDki.png)

## 3.3.4. Ekrani

**Ogranicenja kod registracije**

![](https://i.imgur.com/6Mb5zJ7.png)

## 3.3.5. Podatkovni skup

Atribut| Tip podataka | Obavezni podatak (da/ne) 
-------| ------------ | ----------------------- |
ime | string | da
prezime | string | da
email | string | da
korisnicko_ime | string | da
lozinka | string | da
broj_mobitela | string | da

## 3.4. Profil korisnika
Profil korisnika je napravljen u smislu da korisnik vidi svoje podatke i ima mogućnost mijenjanja istih. Ima sliku profila koju može mijenjati i na njemu se nalazi povijest putovanja koja je detaljnije opisana u nastavku dokumentacije. Profilu može pristupiti korisnik koji se logirao te se nalazi na glavnom izborniku kao jedna od opcija. 

## 3.4.1. Dijagram klasa

![](https://i.imgur.com/YtMGZh8.png)

## 3.4.2. Dijagram aktivnosti

![](https://i.imgur.com/ahR5SWU.png)

## 3.4.3. Dijagram slijeda 

![](https://i.imgur.com/kdYAghQ.png)

## 3.4.4. Podatkovni skup

Atribut| Tip podataka | Obavezni podatak (da/ne) 
-------| ------------ | ----------------------- |
ime | string | da
prezime | string | da
email | string | da
broj_mobitela | string | da
karta | Karta | ne (dohvaća se iz baze)

## 3.5. Pregled i filtriranje rasporeda vožnje 
Pregled i filtriranje rasporeda linija je funkcionalnost koja korisniku omogućava prije svega pregled svih autobusnih linija, ali i pretraživanje autobusnih linija i filtriranje putovanja po datumu ili odredištu. Ovu funkcionalnost smo implementirali na nekoliko različitih načina. Naime, neregistrirani korisnik ima jedino mogućnost filtriranja linija po odredištu. To je implementirano uz pomoć OnKeyPress event-a kako bi se omogućilo korisniku da što brže pretražuje željena odredišta. Sličan način implementacije prisutan je i kod admina. Razlika je u tome što admin ima mogućnost filtriranja linija još i po polazištu, odredištu i datumu (vremenu) polaska autobusa za određenu liniju. Registrirani korisnik pak može filtrirati linije na dva načina. Prvi način je po polazištu i odredištu gdje je važno da se podudara ili polazište ili odredište, dok je drugi način na osnovu datuma polaska autobusa za neku liniju. Ovu funkcionalnost smo nadogradili sa opcijom da za određenu liniju možete pogledati njen detaljan opis, tj. nešto što nije prikazano u samom DataGridView-u.   

## 3.5.1. Dijagram klasa

![](https://i.imgur.com/yr9iYEF.jpg)

## 3.5.2. Dijagram aktivnosti

![](https://i.imgur.com/BbBwkIm.jpg)

## 3.5.3. Podatkovni skup

Atribut| Tip podataka | Algoritam | Obavezni podatak (da/ne) 
-------| ------------ | --------- | -----------------------|
broj_linije | string | - | da
polaziste | string | - | da
odrediste | string | - | da
datum_i_vrijeme_polaska | string | - | da
udaljenost | int | - | da
autoprijevoznik | Autoprijevoznik | - | da
broj_mjesta | int | - | da
broj_slobodnih_mjesta | int | - | da
cijena | double | cijena = udaljenost*0.7 | ne (računa se po kilometru)


Popis linija u DataGridView-u napravljen je sa opcijom da su oni redovi, u kojima je vrijednost broja slobodnih mjesta jednak nuli, obojeni crvenom bojom. Ukoliko korisnik pritisne gumb "Prikaži detalje" bez da je odabrao liniju sustav prikazuje pogrešku "Morate odabrati liniju da biste vidjeli detalje". 

## 3.5.4. Ekrani

![](https://i.imgur.com/TH7DXYD.png)

![](https://i.imgur.com/dvmBgGY.png)

![](https://i.imgur.com/WnvUOZR.png)

## 3.6. Rezervacija i kupovina karte
Funkcionalnost kupnje karte korisniku omogučava kupnju karte kako bi korisnik mogao putovati na željenu lokaciju. Korisnik mora biti ulogiran kako bi kupio kartu, neregistrirani korisnik može samo pregledavati linije ali ne i kupiti kartu. Trebao bi odabrati rutu kojom će putovati i nakon toga izabrati liniju. Imat će mogućnost odabira vrste karte te povratne karte i/ili dodatne prtljage. Kako korisnik odabire podatke, cijena se mijenja i tako korisnik može odabrati njemu najpovoljniju opciju. Kada je korisnik zadovoljan s kartom koju je odabrao može jednim klikom potvrditi kupnju karte. Aplikacija tada obavještava korisnika o kupnji karte i ispisuje mu račun koji on može koristiti kao dokaz o kupnji iil za neke druge svrhe. Račun korisnik može isprintati ili ga spremiti, a najkorisniji dokaz o kupnji karte se nalazi na njegovom profilu spremljen kod opcije prikaz svih karata.
 
## 3.6.1. Dijagram klasa

![](https://i.imgur.com/0iyBJ9q.png)

## 3.6.2. Dijagram aktivnosti

![](https://i.imgur.com/6L5CPlw.png)

## 3.6.3. Dijagram slijeda

## 3.6.4. Podatkovni skup

Atribut| Tip podataka | Obavezni podatak (da/ne) 
-------| ------------ | ----------------------- |
polazište | string | da
odredište | string | da
udaljenost | int | da
autoprijevoznik | Autoprijevoznik | da
povratna | bool | da
prtljaga | bool | da
linija_id | int | da
korisnik_id | int | da
vrsta_karte | string | da
datum_i_vrijeme_rezervacije | DateTime | da (generira se)
cijena | int | da (računa se po formuli)


## 3.7. Unos novih linija prijevoza
Ovu funkcionalnost će imati samo administratori aplikacije. Njihove ovlasti su najveće pa će tako moći dodavati nove linije prijevoza ukoliko to bude potrebno. Ovu funkcionalnost smo implementirali tako što smo napravili dodatnu formu koju admin može otvoriti klikom na gumb "Dodaj liniju". Nakon što se forma uspješno učita, administrator mora popuniti sva polja kako bi uspješno dodao liniju. Ukoliko ne budu sva polja popunjena sustav će upozoriti admina kako mora popuniti sva polja. Ovu funkcionalnost dodatno smo poboljšali tako što smo za polazište i odredište zapravo kreirali comboBox u kojem su učitani razni gradovi kako bi se olakšao adminu pronalazak gradova. Osim toga, za opciju autoprijevoznika olakšali smo adminu posao tako što smo u comboBox učitali sve trenutne Autoprijevoznike iz baze podataka, te ćemo kroz kod onda to transformirati u id kako ne bi došlo do pogreške.

## 3.7.1. Dijagram klasa

![](https://i.imgur.com/Nirgc0M.jpg)

## 3.7.2. Dijagram aktivnosti

![](https://i.imgur.com/MXP6vZu.jpg)

## 3.7.3. Model podataka

Atribut| Tip podataka | Algoritam | Obavezni podatak (da/ne) 
-------| ------------ | --------- | -----------------------|
broj_linije | string | - | da
polaziste | string | - | da
odrediste | string | - | da
datum_i_vrijeme_polaska | string | - | da
udaljenost | int | - | da
autoprijevoznik | Autoprijevoznik | - | da
broj_mjesta | int | - | da
broj_slobodnih_mjesta | int | - | da

Nakon što admin uspješno doda liniju sustav vrati povratnu informaciju u obliku "Uspješno ste kreirali liniju na relaciji {polaziste} - {odrediste}!", te se forma za dodavanje linije automatski zatvara i popis linija osvježava.

## 3.7.4. Ekrani

![](https://i.imgur.com/HxGeNPd.png)

## 3.8. Ograničenja
Funkcionalnost ograničenja se odnosi na povratnoj informaciji korisnika u slučaju popunjenosti autobusa ili nekih drugih nedozvoljenih radnji koje bi mogle prouzrokovati pad aplikacije. Ova funkcionalnost dolazi do izražaja kod kupovine/rezervacije karte. Naime, kao što je već poznato od prije, registrirani korisnik ima mogućnost kupiti kartu za one linije koje on želi ali pod uvjetom da za tu određenu liniju postoji slobodnih mjesta. Kako bismo korisnicima aplikacije olakšali samu kupovinu karte, na DataGridView-u su sve one linije koje više nemaju slobodnih mjesta obojene u crveno kako bi korisnik imao u vidu da za tu liniju ne može trenutno kupiti kartu. Međutim, ukoliko korisnik za tu liniju svejedno pokuša kupiti kartu sustav će prikazati poruku "Ne možete kupiti kartu za ovu liniju jer nema više slobodnih mjesta". Još neka od ograničenja jesu da kada se neregistrirani korisnik želi registrirati i prilikom registracije unese ono korisničko ime koje već postoji u bazi podataka, od sustava dobija povratnu poruku koja kaže "Unešeno korisničko ime je već zauzeto", te će korisnik morati to korisničko ime promijeniti ukoliko se želi registrirati. Također, jedno od ograničenja koje admin ima jeste da prilikom ažuriranja postojeće linije ni u kojem slučaju ne može postaviti da je broj slobodnih mjesta veći od ukupnog broja mjesta u nekom autobusu za određenu liniju. 

## 3.8.1. Dijagram aktivnosti

![](https://i.imgur.com/kwAGX3w.jpg)

## 3.8.2. Ekrani

![](https://i.imgur.com/gz3Fewe.png)

![](https://i.imgur.com/5tVfIic.png)

![](https://i.imgur.com/PGptwlk.png)


## 3.9. Povijest putovanja
Kako bi korisniku dali mogućnost da vidji sva svoja putovanja odnosno sve svoje karte koje je kupio na aplikaciji izradili smo ovu funkciju. Prilikom dolaska na profil, korisnik može vidjeti sve karte odnsno brojeve karti koje je kupio, no ako želi pregledati svaku kartu detaljno, može to odraditi odabirom prikaza svih karti.

## 3.9.1. Dijagram klasa

![](https://i.imgur.com/vNZNUBQ.png)

## 3.9.2. Dijagram aktivnosti

![](https://i.imgur.com/tVe1for.png)

## 3.9.3. Dijagram slijeda 

![](https://i.imgur.com/V06umNz.png)

## 3.9.4. Podatkovni skup

UCputovanja je user control koji je napravljen da izgleda kao karta kako bi korisnik vizualno lakše prepoznao izgled svojih karata i pročitao sve informacije o pojedinoj karti.

Atribut| Tip podataka | Obavezni podatak (da/ne) 
-------| ------------ | ----------------------- |
putovanje | UCputovanja | da

## 3.10. ER model

![image](https://user-images.githubusercontent.com/47536035/177331841-bf3e1dc2-635b-4699-8427-85ae1960dcfa.png)





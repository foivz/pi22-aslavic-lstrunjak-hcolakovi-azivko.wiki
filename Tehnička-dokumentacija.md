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

### 2.2.4. Ograničenja

### 2.2.5. Pretpostavke i ovisnosti

### 2.2.6. Ostalo

## 2.3. Funkcionalni zahtjevi

Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01 | Login | Za pristupanje aplikaciji u svojstvu korisnika/admina | Hasan Čolaković
F02 | Registracija u sustav | Kako bi korisnik koristio aplikaciju potrebna je registracija. Podaci koje će biti potrebno unijeti su: Ime, Prezime, E-mail, Korisničko ime, Lozinka | Andrija Živko
F03 | Profil korisnika | Pristupanje/kreiranje profila korisnika ili admina | Andrija Živko
F04 | Pregled i filtriranje rasporeda vožnje | Informacije o rasporedu vožnje uz filtriranje po određenim karakteristikama | Hasan Čolaković
F05 | Rezervacija i kupovina karte | Odabir sjedala, rezervacija te kupovina karte za određenu liniju | Andrija Živko
F06 | Unos novih linija prijevoza | Unos novih linija koje nisu do sada postojale | Hasan Čolaković
F07 | Ograničenja | Obavijest korisniku u slučaju popunjenosti autobusa ili nekih drugih izvanrednih situacija | Hasan Čolaković
F08 | Povijest putovanja | Mogućnost pregleda prošlih putovanja | Andrija Živko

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

![image](https://user-images.githubusercontent.com/47536035/167315792-8939a4cb-0db3-4f89-82f0-be9c3cf1e0d6.png)

**Forma glavnog sučelja**

![image](https://user-images.githubusercontent.com/47536035/167315818-e01dba65-d58d-4fc9-b18a-d79c7cd79bf5.png)

**Forma za kupovinu karte**

![image](https://user-images.githubusercontent.com/47536035/167315831-fefdfc28-68d6-437d-94a0-1c8caa85997c.png)

**Forma za registraciju**

![image](https://user-images.githubusercontent.com/47536035/167315862-8171bed9-5160-4214-ac85-cb912622e115.png)

**Forma za dodavanje nove linije**

![image](https://user-images.githubusercontent.com/47536035/167315870-a280a0d5-f7c8-43eb-9dc9-aeabc1000a5f.png)

# 3. Dizajn softverskog sustava

## 3.1. Use-case dijagrami

**Use-case dijagram Admina**

![Registrirani_korisnik](https://user-images.githubusercontent.com/47536035/167301073-15ba90c0-115b-4e4f-91f5-4da37e11e81a.jpg)


**Use-case dijagram Registriranog korisnika**

![regiregi](https://user-images.githubusercontent.com/47536035/167301081-83131721-8982-4c6e-8d77-7917d60edbcd.jpg)

**Use-case dijagram Neregistriranog korisnika**

![Neregistrirani_korisnik](https://user-images.githubusercontent.com/47536035/167301091-4f9e1084-5738-4d9f-a201-c1e9d033ee4c.jpg)



## 3.2. Login
Kod funkcionalnosti login korisnik unosi korisničko ime i lozinku te nakon toga pritisne gumb prijavi se. Aplikacija vrši provjeru unešenih podataka i na temelju toga korisniku vraća povratnu informaciju ukoliko su podaci krivi ili u slučaju kada su podaci točni otvara formu glavnog izbornika. Kroz ovu formu prolazi svak korisnik ili admin ukoliko želi ući u sustav i koristiti aplikaciju, to je obavezni korak i sigurnosna provjera. Podaci koje aplikacija provjerava su zapisani u bazi podataka.

## 3.2.1. Dijagram klasa

![](https://i.imgur.com/Ndq1u4O.png)

## 3.2.2. Dijagram aktivnosti

![](https://i.ibb.co/6JVxKgF/Prijava.png)

## 3.2.3. Dijagram slijeda 

![](https://i.imgur.com/cMr0aOc.jpg)

## 3.3. Registracija u sustav
Registracija u sustav označava prijavu novog korisnika u sustav. Proces je koncipiran da korisnik unosi sve obavezne podatke računa kako bi se registrirao (ime, prezime, broj mobitela, korisničko ime i lozinka). Na temelju tih podataka aplikacija prvo provjerava jesi li podaci unešeni u ispravnom formatu te postoji li takav korisnik već u sustavu. Podatke o korisničkim računa s kojima provjerava vrijednosti unešene u textbox-ove vadi iz baze podataka. 

## 3.3.1. Dijagram klasa

![](https://i.imgur.com/OQq4v5G.png)

## 3.3.2. Dijagram aktivnosti

![](https://i.imgur.com/cYxpvAO.png)

## 3.3.3. Dijagram slijeda

![](https://i.imgur.com/iBxmDW4.jpg)
 
## 3.4. Profil korisnika
Profil korisnika je napravljen u smislu da korisnik vidi svoje podatke i ima mogućnost mijenjanja istih. Ima sliku profila koju može mijenjati i na njemu se nalazi povijest putovanja koja je detaljnije opisana u nastavku dokumentacije. Profilu može pristupiti korisnik koji se logirao te se nalazi na glavnom izborniku kao jedna od opcija. 

## 3.4.1. Dijagram klasa

![](https://i.imgur.com/7KqYPYq.png)

## 3.4.2. Dijagram aktivnosti

![](https://i.imgur.com/RtSiG0M.png)

## 3.4.3. Dijagram slijeda 

## 3.5. Pregled i filtriranje rasporeda vožnje 
Pregled i filtriranje rasporeda linija je funkcionalnost koja korisniku omogučava pretraživanje autobusnih linija i filtriranje putovanja po datumu. Način na koji je to ostvareno je taj da se na glavnom izborniku nalaze 2 tekstualna prozora u koje korisnik unosi mjesto polazišta i mjesto odredišta. Event OnKeyPress će biti omogućen kako bi korisnik mogao brzo pretraživati.

## 3.5.1. Dijagram klasa

![](https://i.imgur.com/2ii7OTF.png)

## 3.5.2. Dijagram aktivnosti

![](https://i.imgur.com/KCY2V5V.png)

## 3.5.3. Dijagram slijeda 

## 3.6. Rezervacija i kupovina karte
Funkcionalnost kupnje karte korisniku omogučava kupnju karte kako bi korisnik mogao putovati na željenu lokaciju. Korisnik mora biti ulogiran kako bi kupio kartu, neregistrirani korisnik može samo pregledavati linije ali ne i kupiti kartu. Trebao bi odabrati rutu kojom će putovati i nakon toga izabrati liniju. Imat će mogućnost odabira sjedala , povratne karte i/ili dodatne prtljage. Kada potvrdi sve unešene podatke, karta će mu se kreirati. Ta će karta biti samo za pregled kako bi korisnik mogao dobiti povratne informacije o konačnoj cijeni i donijeti odluku o kupnji karte. Ukoliko se korisnik odluči za kupnju karte morat će taj put platiti karticom.
 
## 3.6.1. Dijagram klasa

![](https://i.imgur.com/ybH2cwG.png)

## 3.6.2. Dijagram aktivnosti



## 3.6.3. Dijagram slijeda 

## 3.7. Unos novih linija prijevoza
Ovu funkcionalnost će imati samo administratori aplikacije. Njihove ovlasti su najveće pa će tako moći dodavati nove linije prijevoza ukoliko to bude potrebno. Opciju smo ograničili adminu tako da smo napravili dva različita glavna izbornika. Korisnik ima svoju ulogu i kada se on logira u aplikaciju ovisno koju ulogu ima otvorit će mu se određena forma. 
## 3.7.1. Dijagram klasa

![](https://i.imgur.com/p1JFMj9.png)

## 3.7.2. Dijagram aktivnosti

![](https://i.imgur.com/gqGxkou.png)

## 3.7.3. Dijagram slijeda 

## 3.8. Ograničenja
Funkcionalnost ograničenja se odnosi na povratnoj informaciji korisnika u slučaju popunjenosti autobusa ili promjene nekih podatka u aplikaciji koje su vezane za njega.

## 3.9. Povijest putovanja
Povijest putovanja čemo omogućiti kao funkcionalnost tako da korisnik može vidjeti sva prošla putovanja i podatke istih u slučaju potrebe za nekim od tih informacija. 
## 3.9.1. Dijagram klasa

![](https://i.imgur.com/pG4y53e.png)

## 3.9.2. Dijagram aktivnosti

![](https://i.imgur.com/UrZwrrV.png)

## 3.9.3. Dijagram slijeda 

## 3.10. ER model

![](https://i.imgur.com/8FqEY9V.png)

# 4. Podaci o testiranju

# 5. Podešavanje razvojne okoline

# 6. Uvođenje programa u rad




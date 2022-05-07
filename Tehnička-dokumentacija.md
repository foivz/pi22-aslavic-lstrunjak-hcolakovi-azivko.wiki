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

Registrirani korisnik je korisnik koji može pregledavati linije, kupiti kartu, te koristiti aplikaciju kako je ona namijenjena za korisnike koji imaju kreiran račun. 

**Neregistrirani korisnik**

Neregistrirani korisnik ima najmanje prava. On može pregledavati linije kako bi imao neku informaciju o polasku i cijeni karte ali kako bi kupio kartu i koristio funkcionalnosti aplikacije mora se registrirati. 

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

![image](https://user-images.githubusercontent.com/47536035/167263404-d0efcf50-de54-44c8-88b9-d0594138fb03.png)

**Forma glavnog sučelja**

![image](https://user-images.githubusercontent.com/47536035/167263609-53e727a7-562b-49bb-92f6-dd9978496571.png)

**Forma za kupovinu karte**

![image](https://user-images.githubusercontent.com/47536035/167267476-6888c0e9-7398-496a-bf8f-7393becf6660.png)

**Forma za registraciju**

![image](https://user-images.githubusercontent.com/47536035/167267505-6e0b0f76-c1b2-4832-ba72-fb4b5960d038.png)

**Forma za dodavanje nove linije**

![image](https://user-images.githubusercontent.com/47536035/167267529-3f306a9e-39dc-474b-aeda-18d5c6d9c6b3.png)

# 3. Dizajn softverskog sustava

## 3.1. Use-case dijagrami

**Use-case dijagram Admina**

![WhatsApp Image 2022-05-07 at 8 26 21 PM](https://user-images.githubusercontent.com/47536035/167267174-c9f17fb9-6cc0-4568-acbd-fcb285ce0a10.jpeg)

**Use-case dijagram Registriranog korisnika**

![WhatsApp Image 2022-05-07 at 7 10 03 PM](https://user-images.githubusercontent.com/47536035/167267221-216d59f7-cdef-4e0f-94b0-fc76641eae99.jpeg)

**Use-case dijagram Neregistriranog korisnika**

![WhatsApp Image 2022-05-07 at 6 43 33 PM](https://user-images.githubusercontent.com/47536035/167267229-70df7a6c-21fb-4156-8dbb-c0071836f882.jpeg)


## 3.2. Login
## 3.2.1. Dijagram klasa
## 3.2.2. Model podataka
## 3.2.3. Dijagram aktivnosti
![](https://ibb.co/YTYM5ph)
## 3.2.4. Dijagram slijeda 

## 3.3. Registracija u sustav
## 3.3.1. Dijagram klasa
## 3.3.2. Model podataka
## 3.3.3. Dijagram aktivnosti
## 3.3.4. Dijagram slijeda 

## 3.4. Profil korisnika
## 3.4.1. Dijagram klasa
## 3.4.2. Model podataka
## 3.4.3. Dijagram aktivnosti
## 3.4.4. Dijagram slijeda 

## 3.5. Pregled i filtriranje rasporeda vožnje 
## 3.5.1. Dijagram klasa
## 3.5.2. Model podataka
## 3.5.3. Dijagram aktivnosti
## 3.5.4. Dijagram slijeda 

## 3.6. Rezervacija i kupovina karte
## 3.6.1. Dijagram klasa
## 3.6.2. Model podataka
## 3.6.3. Dijagram aktivnosti
## 3.6.4. Dijagram slijeda 

## 3.7. Unos novih linija prijevoza
## 3.7.1. Dijagram klasa
## 3.7.2. Model podataka
## 3.7.3. Dijagram aktivnosti
## 3.7.4. Dijagram slijeda 

## 3.8. Ograničenja
## 3.8.1. Dijagram klasa
## 3.8.2. Model podataka
## 3.8.3. Dijagram aktivnosti
## 3.8.4. Dijagram slijeda 

## 3.9. Povijest putovanja
## 3.9.1. Dijagram klasa
## 3.9.2. Model podataka
## 3.9.3. Dijagram aktivnosti
## 3.9.4. Dijagram slijeda 

# 4. Podaci o testiranju

# 5. Podešavanje razvojne okoline

# 6. Uvođenje programa u rad




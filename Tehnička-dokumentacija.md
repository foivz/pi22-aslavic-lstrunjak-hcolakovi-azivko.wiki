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

| Identifikator      | Jedinstveni identifikator zahtjeva |
|------------------- |------------------------------------|
| Zahtjev            |                                    |
| Obrazloženje       |                                    |
| Način provjere     |                                    |
| Prioritet [1-5]    |                                    |
| Izvor/porijeklo    |                                    |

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
![image](https://user-images.githubusercontent.com/47536035/167263404-d0efcf50-de54-44c8-88b9-d0594138fb03.png)



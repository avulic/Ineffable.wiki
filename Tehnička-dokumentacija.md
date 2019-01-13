# 1. Specifikacija zahtjeva
## 1.1. Pregled
Ovaj dokument predstavlja opis funkcionalnosti aplikacija Ineffable koja služi kao pomoć u vođenju jedne informatičke tvrtke. Bit će opisane tehničke, softverske specifikacije te definirani korisnički zahtjevi. Opisat će se način korištenja aplikacija od strane klijenta, zaposlenika i administratora. Ova je dokumentacija namijenjena naručitelju aplikacije i njenim developerima kako bi dobili opću sliku.
## 1.2. Djelokrug
Aplikacija Ineffable namijenjena je vođenju jedne informatičke tvrtke koja se bavi prodajom informatičke opreme te servisiranje iste. Također je namijenjena klijentima tvrtke koji preko nje mogu pregledavati opremu u ponudi te pratiti servise svojih uređaja. Isporučena aplikacija sastoji se od:
* Desktop aplikacije koja je namijenjena zaposlenicima tvrtke i klijentima. Aplikaciju može koristiti i administrator.
* Baze podataka koja služi kao spremište i izvor podataka kojim upravlja aplikacija. 
## 1.3. Reference
U izradi ove dokumentacije koristili smo sljedeće reference: 
* IEEE Recommended Practice for Software Requirements Specifications, dostupno na e-kolegiju PI Moodle sustava

Korištene su i sljedeće komponente:
* MessagingToolkit.QRCode v1.3.0 by JP
* Version: 1.3.0
* Author(s): JP
* License: http://www.gnu.org/licenses/gpl.html
* Date published: Wednesday, April 18, 2012 (4/18/2012)
* Project URL: http://platform.twit88.com/projects/mt-qrcode
* (komponenta za kodiranje i dekodiranje QR kodova dostupna preko NuGet Package Managera)

## 1.4. Definicije
* Administrator - korisnik aplikacije koji ima pristup svim dijelovima aplikacije
* Zaposlenik - korisnik aplikacije koji upravlja artiklima, kreira račune i radne naloge servisa, prihvaća zahtjeve servisa te kontaktira klijenta
* Klijent - korisnik aplikacije koji rezervira artikle, podnosi zahtjeve za servisom te prati njihovo izvršavanje

# 2. Opis funkcionalnosti aplikacije
## 2.1. Funkcije proizvoda
1. Registracija i prijava korisnika - korisnik se registrira tako što na login formi odabire link za registraciju. Korisnik ispuni podatke, a aplikacija provjerava jesu li podaci pravilno uneseni te šalje natrag odgovor. Korisnik se prijavljuje putem login forme. Provjeravaju se uneseni korisnički podaci i na temelju toga aplikacija omogućuje prijavu.
2. CRUD [dobavljača](#32-funkcionalnost---Kreiranje-novog-zaposlenika), [kupaca](#35-funkcionalnost---ažuriraj-kupca) i [zaposlenika](#32-funkcionalnost---kreiranje-novog-zaposlenika) - pregled, kreiranje, brisanje i ažuriranje dobavljača, kupaca i zaposlenika. Sve navedeno obavlja administrator aplikacije. Nakon što se administrator prijavi u aplikaciju, omogućen mu je odabir formi na kojima se obavljaju funkcionalnosti.
3. Kreiranje i pregled računa - zaposlenik ima mogućnost kreiranja računa na temelju klijentovih rezervacija i servisa. Također ima mogućnost pregleda svih dosadašnjih računa.
4. Rezervacija artikala - klijent ima mogućnost rezerviranja artikala, a zaposlenik pregledava rezervacije na temelju kojih se kreira račun.
5. Kreiranje QR koda za svaki zaprimljeni uređaj na servis - nakon što se uređaj dopremi, provjerava se ima li on QR kod. Ako ima, onda ga zaposlenik skenira i otvara mu se radni nalog tog uređaja, a ako nema, onda zaposlenik putem aplikacije generira novi QR kod.
6. CRUD artikala - pregled, kreiranje i brisanje artikala. Sve navedeno obavlja zaposlenik. 
7. [Upravljanje servisima](#38-funkcionalnost---pregled-servisa) - Pregled svih trenutnih servisa na zaposleničkoj strani aplikacije. Klijent može putem aplikacije zatražiti servis te pratiti njegovo izvršavanje. Omogućavanje komunikacije zaposlenika i korisnika dok je radni nalog otvoren. Zaposlenik tijekom popravka može postaviti pitanje korisniku, a kad korisnik odgovori, radni nalog nastavlja se izvoditi. U međuvremenu, radni nalog je neaktivan i zaposlenik ga ne može uređivati. Ako zaposlenik želi kontaktirati klijenta i pitati ga slaže li se s cijenom popravka, onda to radi putem aplikacije.



# 3. Specifični zahtjevi

##  Opis dizajna sustava
###  ERA Model
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/era.png)
* ERA model prikazuje raspodjelu podataka koji se čuvaju u bazi aplikacije u obliku tablica. Tablica 'korisnik' sprema sve korisnike aplikacije koji se razlikuju po svojoj identifikacijskoj oznaci. Svaki korisnik ima ime, prezime, korisničko ime, lozinku, e-mail, ulogu, adresu, telefon i spol. Uloge su definirane u drugoj tablici 'uloga', a svaka sadrži oznaku i naziv. U tablici 'kupac' nalaze se svi klijenti tvrtke. Tablice 'korisnik' i 'kupac' povezane su vezom 1:1 jer korisnik aplikacije može biti kupac, ali ne mora. Svaki klijent putem aplikacije može podnijeti zahtjev za servisom koji se bilježi u tablici 'zahtjev_za_servisom'. Svaki zahtjev ima svoj datum podnošenja, opis kvara, ID kupca koji je zahtjev podnio, status koji govori je li zahtjev odbijen ili prihvaćen, naziv uređaja, tip uređaja, proizvođača. Tablica sadrži još neke atribute koji pomažu u ostvarivanju komunikacije klijenta i zaposlenika. Svaki novi servis sprema se u tablicu 'radni_nalog_servisa' gdje se uz jedinstvenu identifikacijsku oznaku dodaje vrijeme kreiranja, ID zaposlenika zaduženog za servis, status servisa, ID klijenta vlasnika uređaja, oznaku, naziv uređaja, opis, te ID zahtjeva na temelju kojeg je servis kreiran. Tablica 'servis_log' sadrži sve promjene tijekom servisa. Za svaku izvedenu promjenu, zaduženi zaposlenik bilježi datum izvođenja promjene te opis izvedene promjene te cijenu i status. Svaki klijent koji koristi aplikaciju može izvršiti rezervaciju artikla (neke računalne opreme koju tvrtka prodaje) pa se svaka rezervacija bilježi u tablici 'rezervacija'. Spremaju se datum i vrijeme rezervacije, kolicina, ID rezerviranog artikla te ID kupca koji je artikl rezervirao. Tablica 'artikl' sadrži svu računalnu opremu koju tvrtka prodaje. Svaki artikl ima svoju jedinstvenu oznaku, naziv, opis, cijenu, količinu na skladištu, ID dobavljača pojedinog artikla. Svaki dobavljač može dobaviti jedan ili više artikala pa su tablice 'dobavljac' i 'artikl' povezane vezom 1:M. Dobavljači imaju svoj naziv, adresu, telefon, e-mail. Zaposlenici izdaju račune pa postoji tablica 'racun'. Računi se mogu izdavati za provedene servise ili za prodanu opremu. Svaki račun može sadržavati više artikala, a jedan artikl može biti na više računa. Zato postoji tablica 'stavka' koja sadrži sve stavke pojedinog računa uz količinu i cijenu.
<br />

### Use-Case Dijagram
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Slucajevi_koristenja.jpg)
* Na slici 2 prikazan je općeniti dijagram slučajeva korištenja aplikacije. Kao što vidimo, postoje 3 vrste korisnika aplikacije: klijent, zaposlenik i administrator. Svaki korisnik može se registrirati i prijaviti u aplikaciju. Zaposlenik ima mogućnost kreirati i pregledavati račune, pregledavati zahtjeve za servisom. Ako zaposlenik prihvati zahtjev onda kreira novi QR kod za novi radni nalog servisa. Zaposlenik također ima mogućnost pregledavati servise i artikle te ažurirati, brisati i kreirati artikle. Klijent ima mogućnost slanja zahtjeva za servisom te praćenja izvršavanja svojih servisa. Također ima mogućnost rezervirati artikl. Administrator ima mogućnost obavljanja CRUD funkcija nad zaposlenicima, dobavljačima i kupcima.
<br /> <br /> <br /> <br /> <br />

### Class Dijagram
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Class.jpg)
###
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Dijagram_klasa_Matija.jpg)

### Dijagram komponenata
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Dijagram_komponenata.jpg)

### 3.1. Funkcionalnost - prijava korisnika u aplikaciju
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Prijava.jpg)
* Na slici iznad prikazan je dijagram aktivnosti za prijavu korisnika u aplikaciju. Nakon pokretanja aplikacije, prikazuje se forma za prijavu. Na toj formi korisnik može unositi svoje korisničke podatke ili se prebaciti na formu za registraciju ako nema korisnički račun. Nakon što korisnik stisne gumb za prijavu, aplikacija provjerava jesu li podaci ispravno uneseni. Ako nisu, unos se ponavlja. Ako jesu, instancira se podatkovni objekt 'korisnik' kojem se pridružuju podaci prijavljenog korisnika iz baze podataka. Zatim se prikazuje glavna forma nakon prijave.
### 3.2. Funkcionalnost - Registracija novog korisnika
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Registracija_dijagram_aktivnosti.jpg)

### 3.2. Funkcionalnost - Registracija novog korisnika
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Registracija_dijagram_aktivnosti.jpg)
* Na slici iznad prikazan je dijagram aktivnosti za registraciju korisnika u aplikaciju. Nakon pokretanja aplikacije, prikazuje se forma za prijavu na kojo senalazi gumb 'Registracija' koji otvara formu za regisraciju korisnika. Nakon što korisnik unese podatke i stisne gumb za registraciju, aplikacija provjerava jesu li podaci ispravno uneseni. Ako nisu, unos se ponavlja. Ako jesu, kreče upis podatak u baze te se provjerava koja je uloga korisnika. Zatim se prikazuje forma za prijavu.
<br /> <br /> <br /> <br />
### 3.3. Funkcionalnost - Kreiranje novog zaposlenika
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Kreiranje_zaposlenika_dijagram_aktivnosti.jpg)
* Na slici se nalazi dijagram aktivnosti koji prikazuje kreiranje novog zaposlenika u aplikaciji. Korisnik (zaposlenik) aktivira aplikaciju, a nakon toga se u nju prijavljuje. Nakon uspješne prijave, korisniku se prikazuje početna stranica aplikacije. Korisnik odabire opciju Zaposlenici kako bi vidio sve zaposlenik. Te odabire opciju Kreiraj što mu otvara novu formu u koju upisuje podatke o novom zaposleniku. Nakon što korisnik promijeni kreira zaposlenika, aplikacija će pokrenuti aktivnost analiziranja unesenih vrijednosti. Ako vrijednosti nisu pravilno unesene, aplikacija javlja grešku i onemogućuje spremanje unesenih promjena. Ako su sve vrijednosti pravilno unesene, aplikacija ih pohranjuje u atribute novog korisnika. Nakon toga, korisnik će primiti poruku o uspješno provedenoj akciji kreiranja novog zaposlenika. Korisniku će se prikazati ažurirana forma Zaposlenici koja će sadržavati unesene promjene.
<br /> <br /> <br /> <br />
### 3.4. Funkcionalnost - Brisanje zaposlenika
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Brisanje_zaposlenika_dijagram_aktivnosti.jpg)
* Na slici iznad nalazi se dijagram aktivnosti koji prikazuje brisanje postojećeg artikla iz aplikacije. Korisnik (zaposlenik) aktivira aplikaciju, a tek nakon uspješne prijave prikazuje mu se početna stranica aplikacije. Korisnik zatim odabire Opciju Zaposlenici na kojoj mu se prikazuju svi zaposlenike koji se trenutno nalaze u bazi podataka aplikacije. Korisnik odabire artikl koji želi izbrisati. Aplikacija zatim korisnika upozorava o akciji koju želi provesti i traži potvrdu provedbe akcije. Nakon što korisnik potvrdi poruku, aplikacija će provjeriti je li odabrani artikl povezan s rezervacijama ili računima. Ako jest, aplikacija će onemogućiti brisanje odabranog artikla i obavijestiti korisnika o tome. S druge strane, ako artikl nije povezan s rezervacijama niti s računima, aplikacija pokreće brisanje odabranog artikla. Korisnik se zatim obavještava o uspješno provedenoj akciji brisanja odabranog artikla, a stanje u bazi podataka se ažurira. Na kraju se prikazuje ažurirana forma Artikli koja više ne sadrži izbrisani artikl.
<br /> <br /> <br /> <br />
### 3.5. Funkcionalnost - Ažuriranje zaposlenika
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Azuriranje_zaposlenika_dijagram_aktivnosti.jpg)
* Na slici se nalazi dijagram aktivnosti koji prikazuje ažuriranje postojećeg zaposlenika u aplikaciji. Korisnik (zaposlenik) aktivira aplikaciju, a nakon toga se u nju prijavljuje. Nakon uspješne prijave, korisniku se prikazuje početna stranica aplikacije. Korisnik odabire opciju Zaposlenici kako bi dobio uvid u sve postojeće kupce koji se nalaze u bazi podataka aplikacije. Korisnik odabire zaposlenika kojeg želi izmijeniti pa se otvara forma za izmjenu odabranog zaoslenika. Na toj se formi nalaze polja koja sadrže informacije o zaposleniku, ali moguće ih je promijeniti. Nakon što korisnik promijeni potrebne podatke, aplikacija će pokrenuti aktivnost analiziranja unesenih vrijednosti. Ako vrijednosti nisu pravilno unesene, aplikacija javlja grešku i onemogućuje spremanje unesenih promjena. Ako su sve vrijednosti pravilno unesene, aplikacija ih pohranjuje u atribute postojećeg zaposlenika. Nakon toga, korisnik će primiti poruku o uspješno provedenoj akciji. Odabrani zaposlenik ažurirat će se u bazi podataka. Korisniku će se prikazati ažurirana forma Zaposlenici koja će sadržavati unesene promjene.
<br /> <br /> <br /> <br />
### 3.6. Funkcionalnost - Kreiranje novog kupca
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Kreiranje_kupca_dijagram_aktivnosti.jpg)
* Na slici se nalazi dijagram aktivnosti koji prikazuje kreiranje novog kupca u aplikaciji. Korisnik (zaposlenik) aktivira aplikaciju, a nakon toga se u nju prijavljuje. Nakon uspješne prijave, korisniku se prikazuje početna stranica aplikacije. Korisnik odabire opciju Kupci kako bi vidio sve kupce. Te odabire opciju Novi kupac što mu otvara novu formu u koju upisuje podatke o novom kupcu. Nakon što korisnik kreira kupca, aplikacija će pokrenuti aktivnost analiziranja unesenih vrijednosti. Ako vrijednosti nisu pravilno unesene, aplikacija javlja grešku i onemogućuje spremanje unesenih promjena. Ako su sve vrijednosti pravilno unesene, aplikacija ih pohranjuje u atribute novog kupca. Nakon toga, korisnik će primiti poruku o uspješno provedenoj akciji kreiranja novog kupca. Korisniku će se prikazati ažurirana forma Kupci koja će sadržavati unesene promjene.
<br /> <br /> <br /> <br />
### 3.7. Funkcionalnost - Brisanje kupca
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacijaa/Brisanje_kupca_dijagram_aktivnosti.jpg)
<br /> <br /> <br /> <br />
### 3.8. Funkcionalnost - Ažuriranje kupca
![](https://github.com/foivz/r18075/blob/dokumentacija/dokumentacija/Azuriranje_kupaca_dijagram_aktivnosti.jpg)
* Na slici se nalazi dijagram aktivnosti koji prikazuje ažuriranje postojećeg kupaca u aplikaciji. Korisnik (zaposlenik) aktivira aplikaciju, a nakon toga se u nju prijavljuje. Nakon uspješne prijave, korisniku se prikazuje početna stranica aplikacije. Korisnik odabire opciju kupci kako bi dobio uvid u sve postojeće kupce koji se nalaze u bazi podataka aplikacije. Korisnik odabire kupca kojeg želi izmijeniti pa se otvara forma za izmjenu odabranog kupca. Na toj se formi nalaze polja koja sadrže informacije o kupcu, ali moguće ih je promijeniti. Nakon što korisnik promijeni potrebne podatke, aplikacija će pokrenuti aktivnost analiziranja unesenih vrijednosti. Ako vrijednosti nisu pravilno unesene, aplikacija javlja grešku i onemogućuje spremanje unesenih promjena. Ako su sve vrijednosti pravilno unesene, aplikacija ih pohranjuje u atribute postojećeg artikla. Nakon toga, korisnik će primiti poruku o uspješno provedenoj akciji izmjene vrijednosti odabranog kupca. Odabrani kupac ažurirat će se u bazi podataka. Korisniku će se prikazati ažurirana forma Kupci koja će sadržavati unesene promjene.
<br /> <br /> <br /> <br />
### 3.1. Funkcionalnost - kreiranje artikala
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Kreiranje%20artikla.jpg)
* Na slici iznad nalazi se dijagram aktivnosti koji prikazuje kreiranje novog artikla u aplikaciji. Korisnik (zaposlenik) prvo mora aktivirati aplikaciju da bi se mogao u nju prijaviti. Na svaki neuspješan pokušaj prijave, aplikacija korisniku javlja grešku putem MessageBox-a. Tek nakon što korisnik unese ispravne podatke, aplikacija prikazuje početnu stranicu. Korisnik zatim odabire formu Artikli na kojoj se nalazi pregled svih trenutno dostupnih artikala. Nakon toga korisnik odabire formu za unos novog artikla. Na toj se formi nalaze polja koja omogućavaju unos vrijednosti  koje će novi artikl poprimiti. Nakon što korisnik unese potrebne podatke, aplikacija će pokrenuti aktivnost analiziranja unesenih vrijednosti. Ako vrijednosti nisu pravilno unesene (npr. ne zadovoljavaju format ili nisu unesene sve potrebne vrijednosti), aplikacija korisniku javlja grešku i onemogućuje kreiranje novog artikla. S druge strane, ako su sve vrijednosti pravilno unesene, aplikacija će kreirati novu instancu artikla te će pohraniti unesene vrijednosti u atribute novokreiranog artikla. Nakon toga, korisnik će primiti poruku o uspješno provedenoj akciji kreiranja novog artikla. Novi će se artikl spremiti u bazu podataka, a nakon toga korisniku će se prikazati ažurirana forma Artikli koja će sadržavati i novokreirani artikl.
<br /> <br /> <br /> <br />

### 3.2. Funkcionalnost - ažuriranje artikala
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/A%C5%BEuriranje%20artikla.jpg)
* Na slici se nalazi dijagram aktivnosti koji prikazuje ažuriranje postojećeg artikla u aplikaciji. Korisnik (zaposlenik) aktivira aplikaciju, a nakon toga se u nju prijavljuje. Nakon uspješne prijave, korisniku se prikazuje početna stranica aplikacije. Korisnik odabire formu Artikli kako bi dobio uvid u sve postojeće artikle koji se nalaze u bazi podataka aplikacije. Korisnik odabire artikl koji želi izmijeniti pa se otvara forma za izmjenu odabranog artikla. Na toj se formi nalaze polja koja sadrže vrijednosti artikla, ali moguće ih je promijeniti. Nakon što korisnik promijeni potrebne podatke, aplikacija će pokrenuti aktivnost analiziranja unesenih vrijednosti. Ako vrijednosti nisu pravilno unesene, aplikacija javlja grešku i onemogućuje spremanje unesenih promjena. Ako su sve vrijednosti pravilno unesene, aplikacija ih pohranjuje u atribute postojećeg artikla. Nakon toga, korisnik će primiti poruku o uspješno provedenoj akciji izmjene vrijednosti odabranog artikla. Odabrani artikl ažurirat će se u bazi podataka. Korisniku će se prikazati ažurirana forma Artikli koja će sadržavati unesene promjene.
<br /> <br /> <br /> <br />

### 3.3. Funkcionalnost - brisanje artikala
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Brisanje%20artikla.jpg)
* Na slici iznad nalazi se dijagram aktivnosti koji prikazuje brisanje postojećeg artikla iz aplikacije. Korisnik (zaposlenik) aktivira aplikaciju, a tek nakon uspješne prijave prikazuje mu se početna stranica aplikacije. Korisnik zatim odabire formu Artikli na kojoj mu se prikazuju svi artikli koji se trenutno nalaze u bazi podataka aplikacije. Korisnik odabire artikl koji želi izbrisati. Aplikacija zatim korisnika upozorava o akciji koju želi provesti i traži potvrdu provedbe akcije. Nakon što korisnik potvrdi poruku, aplikacija će provjeriti je li odabrani artikl povezan s rezervacijama ili računima. Ako jest, aplikacija će onemogućiti brisanje odabranog artikla i obavijestiti korisnika o tome. S druge strane, ako artikl nije povezan s rezervacijama niti s računima, aplikacija pokreće brisanje odabranog artikla. Korisnik se zatim obavještava o uspješno provedenoj akciji brisanja odabranog artikla, a stanje u bazi podataka se ažurira. Na kraju se prikazuje ažurirana forma Artikli koja više ne sadrži izbrisani artikl.
<br /> <br /> <br /> <br />

### 3.4. Funkcionalnost - kreiranje novog radnog naloga servisa
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Servis.jpg)
* Na slici iznad nalazi se dijagram koji prikazuje postupak kreiranja novog servisa na zahjev korisnika (klijenta) aplikacije. Nakon što se korisnik (klijent) prijavi u aplikaciju, on odabire formu za kreiranje novog zahtjeva za servisom. Korisniku se otvara forma koju mora popuniti potrebnim podacima. Zatim aplikacija kreira novi zahtjev za servisom i prikazuje ga na zaposleničkoj strani aplikacije. Prije toga zaposlenik je trebao odabrati formu za prikaz novih zahtjeva. Zaposlenik obrađuje zahtjev te odlučuje o tome hoće li ga prihvatiti ili ne. Ako zahtjev nije moguće izvršiti, zaposlenik ga odbija i to bilježi u aplikaciji. Aplikacija obavještava klijenta. Međutim, ako zaposlenik prihvati zahtjev, aplikacija obavještava klijenta da je njegov zahtjev prihvaćen. Nakon toga, zaposlenik doprema uređaj na servis. Provjerava ima li uređaj na sebi QR kod. Ako uređaj nema QR kod, zaposlenik će otvoriti formu za kreiranje novog radnog naloga servisa. Ispunit će potrebna polja, a aplikacija će stvoriti novi radni nalog servisa na temelju prihvaćenog zahtjeva. Zatim će aplikacija generirati novi QR kod za taj uređaj i ispisati ga. Zaposlenik će taj kod nalijepiti na uređaj. S druge strane, ako uređaj ima QR kod na sebi, zaposlenik će ga skenirati. Nakon skeniranja, aplikacija prikazuje radni nalog skeniranog uređaja.
<br /> <br /> <br /> <br />

### 3.5. Funkcionalnost - komunikacija zaposlenika s klijentom
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Komunikacija%20zaposlenika%20s%20klijentom.jpg)
* Na slici iznad nalazi se dijagram aktivnosti koji prikazuje komunikaciju zaposlenika i klijenta. Nakon što se zaposlenik prijavi on odabire formu za komunikaciju. Na klik gumba mu se otvara polje u kojeg unosi ime i prezime klijenta. Nakon toga aplikacija mu prikazuje sve radne naloge tog klijenta. Zaposlenik odabire servis za kojeg planira postaviti pitanje. Otvara mu se forma za unos poruke koju šalje klijentu. Nakon što je unio poruku, aplikacija poruku šalje klijentu i postavlja stanje odabranog servisa na 'neaktivan'. Zatim aplikacija obavještava klijenta da ima novu poruku kada klijent odabere formu za komuniciranje na svojoj strani aplikacije. Ako klijent potvrdi nastavak servisa, aplikacija postavlja stanje servisa na 'aktivan'. Ako klijent ne prihvaća nastavak servisa, poruka se briše.
<br /> <br /> <br /> <br />

### 3.6. Funkcionalnost - obavještavanje klijenta email porukom o završenom servisu
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Obajve%C5%A1tavanje%20klijenta%20e-mailom.jpg)
* Na slici iznad nalazi se dijagram aktivnosti koji prikazuje slanje email poruke klijentu o završenom servisu. Nakon uspješne prijave, zaposleniku se prikazuje početna forma aplikacije. Zaposlenik odabire formu za komunikaciju. Provjerava ima li završenih servisa. Ako ima, zaposlenik gumbom otvara formu za prikaz završenih servisa. Odabire jedan te gumbom otvara formu za slanje email poruke. Aplikacija sama popunjava pošiljatelja i primatelja, a zaposlenik ostala polja. Nakon toga, aplikacija šalje email klijentu. Aplikacija ažurira popis završenih servisa. 
<br /> <br /> <br /> <br />

### 3.7. Funkcionalnost - Kreiranje računa i njihov pregled
* Zaposlenik odabire opciju "Kreiraj račun" nakon čega se otvara forma koja je već popunjenja s nekim podacima. Prvo je potrebno kreirati sam računa na način da se klikne na gumb "Kreiraj" koji zatim stvara račun i sprema ga u bazu. Klikom na gumb "Dodaj stavku" dodaje se stavka (artikl, količina, servis) na aktivni račun. Nakon što smo dodali sve stavke na račun, klikom na gumb "Spremi" računa se ukupni iznos na tom računu, na način da se zbroje cijene svih artikala i cijena servisa ukoliko on postoji.
Dalje, odabirom opcije "Pregledaj račune" otvara se forma na kojoj se nalazi popis svih račun (iznos, zaposlenik, servis, itd.). Klikom na svaki račun ispod njega se prikazuju sve stavke koje se nalaze na označenom računu.
<br /> <br /> <br /> <br />

### 3.8. Funkcionalnost - Rezervacija artikala i pregled rezervacija
* Ova funkcionalnost se dijeli između kupca i zaposlenika. Kupac obavlja dio vezan uz rezervaciju samih artikala, dok zaposlenik ima mogućnost pregledavanja istih. Kupcu se odabirom opcije "Rezervacije" otvara forma na kojoj vidi popis svih artikala uključujući i njihovu cijenu. Osim toga vidi i trenutnu količinu artikala na skladištu. Upisom željene količine te klikom na gumb "Rezerviraj", aktivni kupac rezervira određenu količinu artikala, automatski se umanjuje broj artikala na skladištu za unesenu vrijednost količine. S druge strane, zaposleniku dolazi obavijest da se dogodila neka promjena kod rezervacija. Odabirom opcije "Rezervacije" otvara se forma na kojoj se nalazi popis svih rezervacija. Prikazano je koji artikl je rezerviran, u kojoj količini, u koje vrijeme te je vidljivo i prezime samog kupca koji je obavi tu rezervaciju.
Klikom na gumb "Osvježi", prikazuju se zadnje promjene obavljene kod rezervacija.
<br /> <br /> <br /> <br />

### 3.9. Funkcionalnost - Prikaz faza servisiranja
![](https://github.com/avulic/Ineffable_Test/blob/dokumentacija/dokumentacija/Prikaz_faza_servisa_dijagram_aktivnosti.jpg)
* Na slici se nalazi dijagram aktivnosti koji prikaz faze servisiranja uređaja u aplikaciji. Korisnik (kupac) aktivira aplikaciju, a nakon toga se u nju prijavljuje. Nakon uspješne prijave, korisniku se prikazuje početna stranica aplikacije. Korisnik odabire formu Uređaji kako bi dobio uvid u sve postojeće uređaje koji su mu na popravkuu. Korisnik odabire uređajekoji za koje želi vidjeti stanj i informacije.Forma se osvježaa te se kupcu prikazuje trenutačna faza u kojo je uređaj i njegova cijna ukupna i cijena faze te sam opis od strane servisera za trenutnu fazu. Korisni može pritiskom na pojedinu fazu vidjeti informacije za odabrau fazu.
<br /> <br /> <br /> <br />
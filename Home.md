# Naziv projekta
**POSRačun** - sustav za fiskalizaciju i vođenje skladišta u ugostiteljskim objektima

# Projektni tim
Franjo Pintarić  
**Igor Rinkovec**  
Ivan Solić  

# Metododologija

Pri izradi projekta "POSRačun" odlučili smo se voditi RUP metodologijom (eng. "Rational Unified Process"). RUP se sastoji od četiri faze, a to su: početna faza, faza elaboracije, faza konstrukcije i faza tranzicije. U prvoj fazi je naglasak na provjeri izvodivosti projekta, druga je detaljno planiranje izrade projekta i arhitekture sustava. Faza konstrukcije se ponajviše odnosi na izradu aplikacije, odnosno, samo programiranje te na kraju iste dobiva se beta verzija aplikacije. Zadnja faza, faza tranzicije je omogućavanje korištenja sustava od kranjih korisnika. Važno je naglasiti da se prilikom svake faze vrši jedna ili više iteracija sve dok nisu ispunjeni uvjeti za prelazak na iduću fazu.


# Opis projekta
Aplikacija će se koristiti kao fiskalna blagajna u ugostiteljskim objektima koji poslužuju isključivo pića – kafićima. Primarna motivacija kreiranja ovakve aplikacije je loš user-experience postojećih rješenja koji nepotrebno usporavaju rad korisnika. Aplikacija mora biti u mogućnosti kreirati račune te biti povezana sa državnim fiskalizacijskim sustavom. Osim toga, mora se pridržavati ostalih zakona o izdavanju računa poput definiranja korisnika, poreza prema odgovarajućoj kategoriji proizvoda i slično. Isto tako u cilju nam je omogućiti razne vrste primjene alata kako bi korisnici mogli pronaći način koji im najbolje odgovara u određenoj situaciji. (korištenje miša, korištenje touch-screena, korištenje isključivo tipkovnice, upisivanje šifre i sl.)

Arhitektura sustava sastoji se od lokalne baze podataka na koju se može spojiti N blagajni koje mogu raditi istovremeno. Svaka blagajna mora biti opremljena svojim ili zajedničkim printerom za račune. Izdani računi se preko interneta šalju na obradu u Financijsku Agenciju.

![Arhitektura sustava](http://i.imgur.com/d3N5Rse.png)

# Potencijalni izazovi projekta
Identificirali smo neke izazove projekta na koje posebno obraćamo pažnju.

## Korištenje sustava bez veze s internetom
S obzirom da je funkcioniranje sustava ključno za normalno poslovanje ugostiteljskog objekta, sustav mora biti u mogućnosti raditi i bez kontakta s eksternim serverom FINA-e. Nakon uspostavljanja normalne veze, potrebno je sve zabilježene račune prenjeti na server bez velike intervencije korisnika.

## Kvalitetan UX
Mnoge aplikacije ove namjene su kreirane u žurbi kako bi korisnici čim prije mogli biti u skladu s zakonom. Pri tome je ignorirana osnovna potreba da aplikacija bude brza i jednostavna za korištenje što je u dinamičkom okruženju vrlo bitno.

## Podrška za više klijenata
Ovisno o veličini ugostiteljskog objekta ponekad je potrebno koristiti više od jedne blagajne kako bi se poslovni proces mogao odvijati bez poteškoća. Upravo zbog toga, naša aplikacija mora zadovoljiti ovaj uvijet i dopustiti više korisnika korištenje aplikacije istovremeno.

# Specifikacija zahtjeva i podjela rada
### Login sustav i kontrola pristupa
- **Izvodi:** Pintarić
- Potrebno je omogućiti pristup sustavu s više korisničkih računa kako bi mogli prikazati blagajnika na računu. Isto tako uz svakog korisnika moraju biti navedna njegova korisnička prava (admin, konobar).

### Sustav administracije i podešavanja
- **Izvodi:** Rinkovec
- U ovom sustavu administrator će biti u mogućnosti promijeniti osnovne parametre aplikacije, poput podataka o poduzeću, rasporeda stolova u objektu, manipulirati korisnicima i sl.

### Inventorni sustav
- **Izvodi:** Pintarić
- U inventornom sustavu potrebno je omogućiti unos i manipulaciju proizvodima, kategorijama proizvoda te njihovom količinom u skladištu. Isto tako potreban je način ispisa/izvoza podataka o tim proizvodima.

### Sustav kreiranja i izdavanja računa
- **Izvodi:** Solić
- Ovaj se sustav sastoji od sučelja koje mora biti optimizirano za iznad navedene načine korištenja u kojem će se moći kreirati stavke na računu i izdati isti.

### Fiskalizacija računa i storniranje
- **Izvodi:** Rinkovec
- Ovaj sustav osigurava povezivanje lokalnih računa s FINA serverima te sinkronizaciju računa naknadno ukoliko dođe do prekida veze s internetom. Isto tako potrebno je omogućiti storniranje kreiranih računa.
 
### Modul za financijsko izvještavanje
- **Izvodi:** Solić
- Omogućava pregled dnevnih, mjesečnih i godišnjih stanja poslovanja te izvoz tih podataka. Omogućuje pregled računa i obračun na kraju radnog vremena korisnika.

### Modul za definiranje akcijskih cijena
- **Izvodi:** Solić
- Omogućava unošenje raznih paketa akcijskih cijena koji određuju nove cijene za određene proizvode. Ti paketi se mogu mijenjati po potrebi.

### Modul za vizualni prikaz kafića
- **Izvodi:** Rinkovec
- Kreiranje rasporeda stolova u poslovnom objektu u više pogleda (etaža, terasa i sl.) te dodjeljivanje stavaka na iste.

### Modul za pravne osobe
- **Izvodi:** Pintarić
- Dozvoljava unos pravnih osoba u sustav te omogućuje izdavanje računa za iste.

# Plan projekta
## Tehnologija
Za izradu terminskog plana, gantograma i generiranje troškova razvoja korišten MS Project 2016. Za izradu ERA modela korišten je Vertabelo. Za sami razvoj korišten je C# te .NET framework te je korišten MySQL DBMS.

## Terminski plan

Izrada projekta podijeljena je u tri dijela. Planiranje projekta, izrada dokumentacije i izrada aplikacije.

U prvoj fazi projekta planira se cjelokupni projekt, sastoji se od istraživanja, proučavanja zahtjeva te pisanja prijave projekta.

Druga faza je faza izrade dokumentacije u kojoj se izrađuje projektna te tehnička dokumentacija.

Treća faza je sama izrada aplikacije uz koju se naravno vrše i testiranja te piše korisnička dokumentacija.

Svaka faza u suštini odgovara fazama RUP metodologije, ali treba uzeti u obzir da nismo predvidjeli postojanje četvrte faze u našem projektu, fazu tranzicije.

![](http://i.imgur.com/fEPLGFH.png)

## Troškovi

U tablici ispod nalaze se troškovi po resursima. "Standard rate" predstavlja satnicu, odnosno, koliko pojedini resurs košta po jedinici sata. U stupcu "Cost" nalaze se sveukupni troškovi po jedinici resurza za cjelokupni projekt.

| Name       | Standard Rate | Cost         |
|------------|---------------|--------------|
| Računalo 1 | 2,00 kn/hr    | 330,00 kn    |
| Ivan       | 60,00 kn/hr   | 13.380,00 kn |
| Igor       | 65,00 kn/hr   | 15.535,00 kn |
| Franjo     | 55,00 kn/hr   | 11.605,00 kn |
| Računalo 2 | 2,00 kn/hr    | 274,00 kn    |
| Računalo 3 | 2,00 kn/hr    | 272,00 kn    |


## Ponuda naručitelju
> Poštovani,  
> nakon analiziranja korisničkih zahtjeva i izvršavanja interne procjene odredili smo troškove izrade projekta. U nastavku se nalazi neobvezujuća procjena troškova:  
>
> | Name                                          | Cost         |
> |-----------------------------------------------|--------------|
> | POČETAK PROJEKTA                              | 0,00 kn      |
> | Istraživanje o fiskalizaciji                  | 1.440,00 kn  |
> | Proučavanje zahtjeva                          | 2.520,00 kn  |
> | Pisanje prijave projekta                      | 540,00 kn    |
> | Kraj planiranja                               | 0,00 kn      |
> | Izrada projektne dokumentacije                | 3.828,00 kn  |
> | Završena projektna dokumentacija              | 0,00 kn      |
> | Izrada tehničke dokumentacije                 | 11.828,00 kn |
> | Završena izrada tehničke dokumentacije        | 0,00 kn      |
> | Izrada wiki stranice                          | 730,00 kn    |
> | Završena izrada dokumentacije                 | 0,00 kn      |
> | Izrada grafičkog sučelja                      | 1.822,00 kn  |
> | Izrada login sustava I kontrole pristupa      | 2.058,00 kn  |
> | Završena funkcionalnost                       | 0,00 kn      |
> | Izrada sustava administracije I podešavanja   | 3.293,00 kn  |
> | Završena funkcionalnost                       | 0,00 kn      |
> | Izrada inventornog sustava                    | 1.718,00 kn  |
> | Završen inventorni sustav                     | 0,00 kn      |
> | Izrada sustava kreiranja I izdavanja računa   | 1.746,00 kn  |
> | Završen sustav kreiranja I izdavanja računa   | 0,00 kn      |
> | Izrada fiskalizacije računa I storniranja     | 2.284,00 kn  |
> | Završena fiskalizacija I storniranje računa   | 0,00 kn      |
> | Izrada modula za financijsko izvještavanje    | 2.924,00 kn  |
> | Završena funkcionalnost                       | 0,00 kn      |
> | Izrada modula za definiranje akcijskih cijena | 936,00 kn    |
> | Završena funkcionalnost                       | 0,00 kn      |
> | Izrada modula za vizualni prikaz kafića       | 1.547,00 kn  |
> | Završena funkcionalnost                       | 0,00 kn      |
> | Izrada modula za pravne osobe                 | 688,00 kn    |
> | Završena funkcionalnost                       | 0,00 kn      |
> | Završena aplikacija                           | 0,00 kn      |
> | Dorada dokumentacije                          | 1.494,00 kn  |
> | ZAVRŠETAK PROJEKTA                            | 0,00 kn      |
> 
>Zbrojem svih troškova dolazimo do naše ponude koja u konačnici iznosi 41.396,00 kn. 
>
> Nadamo se uspješnoj suradnji i da ćemo biti u mogućnosti isporučiti Vam sustav u skladu s Vašim zahtjevima.  
>
> Lijep pozdrav,  
> Pintarić, Rinkovec, Solić.

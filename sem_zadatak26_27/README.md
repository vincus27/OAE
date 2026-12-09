# Seminarski zadatak 2026./27. - Osnove ekonometrije

Ova mapa sadrži skupove podataka za seminarski zadatak iz kolegija **Osnove ekonometrije** (Ekonomski fakultet Sveučilišta u Rijeci), akademska godina 2026./27. Svaki student prema *Rasporedu tema za seminarski zadatak* dobiva jednu bazu i zadanu zavisnu varijablu. Nezavisne varijable student bira sam, uz uvjete iz uputa:

- zavisna varijabla je kontinuirana i zadana je Rasporedom tema;
- model ima najmanje tri nezavisne varijable, od kojih je barem jedna kategorička;
- u radu se navodi link na izvornu bazu (stupac *Izvor* u tablici ispod) i link na datoteku u ovom repozitoriju.

Rok predaje je **13. siječnja 2027.** Na Merlin se predaju word, log i do datoteka seminarskog zadatka.

## Učitavanje u Stati

```stata
use "https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/<baza>.dta", clear
describe
```

Primjer za bazu `cps1985.dta`:

```stata
use "https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/cps1985.dta", clear
describe
summarize
```

Sve varijable imaju opis na hrvatskom jeziku (naredba `describe`). Kategoričke varijable spremljene su kao brojevi s oznakama vrijednosti (npr. 0 = `female`, 1 = `male`), pa ih u regresiji koristite s prefiksom `i.` (npr. `reg wage education experience i.gender`). Oznake vrijednosti vidite naredbom `label list`.

## Skupovi podataka

| Datoteka | Zavisna varijabla | Opažanja | Opis | Izvor i literatura |
| --- | --- | :---: | --- | --- |
| [`cps1985.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/cps1985.dta) | `wage` (satnica, USD) | 534 | Determinante plaća, SAD, svibanj 1985. (Current Population Survey) | Berndt (1991); R paket `AER` |
| [`salaries.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/salaries.dta) | `salary` (9-mjesečna plaća, USD) | 397 | Plaće nastavnika jednog američkog fakulteta, 2008./09. | Fox i Weisberg (2019); R paket `carData` |
| [`houseprices.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/houseprices.dta) | `price` (cijena kuće, CAD) | 546 | Prodajne cijene kuća u Windsoru (Kanada), srpanj-rujan 1987. | Anglin i Gençay (1996); R paket `AER` |
| [`journals.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/journals.dta) | `price` (cijena pretplate, USD) | 180 | Pretplate knjižnica na ekonomske časopise, 2000. | Bergstrom (2001); Stock i Watson (2007); R paket `AER` |
| [`teachingratings.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/teachingratings.dta) | `eval` (ocjena nastave, 1-5) | 463 | Studentske ocjene nastave i fizički izgled nastavnika, University of Texas at Austin, 2000.-2002. | Hamermesh i Parker (2005); R paket `AER` |
| [`budgetfood.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/budgetfood.dta) | `wfood` (udio izdataka za hranu) | 23 972 | Anketa o potrošnji kućanstava, Španjolska, 1980. | Delgado i Mora (1998); R paket `Ecdat` |
| [`gapminder.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/gapminder.dta) | `lifeexp` (očekivano trajanje života) | 1 704 | 142 države, 1952.-2007. (svakih 5 godina) | Gapminder; R paket `gapminder` (Bryan, 2017) |
| [`bikes.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/bikes.dta) | `rides` (broj dnevnih vožnji) | 500 | Potražnja za javnim biciklima Capital Bikeshare, Washington D.C., 2011.-2012. | Fanaee-T i Gama (2014); R paket `bayesrules` |
| [`loans.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/loans.dta) | `interest_rate` (kamatna stopa, %) | 10 000 | Krediti odobreni putem platforme Lending Club, siječanj-ožujak 2018. (20 od 55 izvornih varijabli) | Lending Club; R paket `openintro` |
| [`mariokart.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/mariokart.dta) | `total_pr` (ukupna cijena, USD) | 143 | eBay aukcije videoigre Mario Kart za Wii, listopad 2009. | eBay; R paket `openintro` |
| [`star.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/star.dta) | `tmathssk` (rezultat testa iz matematike) | 5 748 | Eksperiment STAR o veličini razreda, Tennessee, vrtić, 1985.-1989. | Krueger (1999); Stock i Watson (2003); R paket `Ecdat` |
| [`creditcard.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/creditcard.dta) | `expenditure` (mjesečna potrošnja karticom, USD) | 1 319 | Podnositelji zahtjeva za kreditnu karticu, SAD | Greene (2003), tablica F21.4; R paket `AER` |
| [`births14.dta`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/births14.dta) | `weight` (porođajna masa, funte) | 1 000 | Slučajni uzorak rođenja u SAD-u, 2014. | CDC/NCHS, Natality Detail File 2014 (ICPSR 36461); R paket `openintro` |

Sve baze preuzete su iz zbirke [Rdatasets](https://github.com/vincentarelbundock/Rdatasets) (Arel-Bundock), koja objavljuje CSV verzije skupova podataka iz R paketa, i pretvorene u Stata format (verzija 118, Stata 14 ili novija). Vrijednosti nisu mijenjane. Izmjene u odnosu na izvorne CSV datoteke: nazivi varijabli pisani su malim slovima, točke u nazivima zamijenjene su podvlakom (npr. `yrs.since.phd` u `yrs_since_phd`), tekstualne kategoričke varijable pretvorene su u brojeve s oznakama vrijednosti, a varijablama su dodani opisi na hrvatskom jeziku.

### Napomene uz pojedine baze

- **`gapminder.dta`** je panel (država-godina). Možete koristiti sve godine ili samo jednu godinu (npr. `keep if year == 2007`); izbor obrazložite u radu.
- **`loans.dta`** sadrži 20 varijabli izvorne baze `loans_full_schema`. Varijabla `grade` je kreditni razred koji Lending Club dodjeljuje na temelju procjene rizika i snažno je povezan s kamatnom stopom. Varijabla `emp_length` nedostaje za 817 opažanja, a `debt_to_income` za 24.
- **`mariokart.dta`** sadrži dva ekstremna opažanja (`total_pr` od 118,50 i 326,51 USD) u kojima je uz igru prodavano i nešto drugo (vidi varijablu `title`). Ako ih isključite iz analize, to navedite i obrazložite.
- **`creditcard.dta`**: za osobe kojima zahtjev nije odobren (`card` = no) potrošnja je 0. Odlučite i obrazložite hoćete li ih zadržati u uzorku.
- **`births14.dta`**: neke varijable imaju nedostajuće vrijednosti (`fage` 114, `visits` 56, `gained` 42, `habit` 19). Stata takva opažanja automatski isključuje iz regresije.
- **`budgetfood.dta`**: varijabla `sex` nedostaje za jedno opažanje. Ukupni izdaci (`totexp`) izraženi su u pezetama.
- **`bikes.dta`**: temperature su u stupnjevima Fahrenheita, a brzina vjetra u miljama na sat.

## Primjer iz uputa (mapa `primjer/`)

[`primjer/FIFA23_official_data.csv`](https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/primjer/FIFA23_official_data.csv) je baza korištena u primjeru seminarskog zadatka (tjedna plaća nogometaša kao funkcija ukupne ocjene igrača, dobi, indeksa tjelesne mase i dominantne noge). To je neizmijenjena datoteka `FIFA23_official_data.csv` s Kaggle-a ([FIFA Player Stats Database](https://www.kaggle.com/datasets/bryanb/fifa-player-stats-database)): 17 660 igrača iz videoigre FIFA 23 (EA Sports) i 29 varijabli. Plaća (`Wage`), visina (`Height`) i masa (`Weight`) zapisane su kao tekst (npr. `€115K`, `189cm`, `82kg`), pa ih prije analize treba pretvoriti u brojeve. Do datoteka primjera to radi ovako:

```stata
import delimited "https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/primjer/FIFA23_official_data.csv", varnames(1) encoding("utf-8") clear
rename wage wage_tekst
generate wage = real(ustrregexra(wage_tekst, "[^0-9.]", ""))
replace wage = wage*1000 if strpos(wage_tekst, "K") > 0
generate bmi = real(subinstr(weight, "kg", "", .))/(real(subinstr(height, "cm", "", .))/100)^2
generate noga = (preferredfoot == "Left")
regress wage overall age bmi i.noga
```

Rezultat je model iz Tablice 3 uputa (koeficijent uz `overall` = 1680,678; R² = 0,3664; n = 17 660). 270 igrača ima plaću 0 eura, pa korigirani model s `ln(wage)` ima 17 390 opažanja.

## Literatura

- Anglin, P. M. i Gençay, R. (1996). Semiparametric Estimation of a Hedonic Price Function. *Journal of Applied Econometrics*, 11(6), 633-648.
- Bergstrom, T. C. (2001). Free Labor for Costly Journals? *Journal of Economic Perspectives*, 15(4), 183-198.
- Berndt, E. R. (1991). *The Practice of Econometrics: Classic and Contemporary*. Reading, MA: Addison-Wesley.
- Bryan, J. (2017). *gapminder: Data from Gapminder*. R paket. https://CRAN.R-project.org/package=gapminder
- Delgado, M. A. i Mora, J. (1998). Testing Non-nested Semiparametric Models: An Application to Engel Curves Specification. *Journal of Applied Econometrics*, 13(2), 145-162.
- Fanaee-T, H. i Gama, J. (2014). Event Labeling Combining Ensemble Detectors and Background Knowledge. *Progress in Artificial Intelligence*, 2(2-3), 113-127.
- Fox, J. i Weisberg, S. (2019). *An R Companion to Applied Regression* (3. izd.). Thousand Oaks, CA: Sage.
- Greene, W. H. (2003). *Econometric Analysis* (5. izd.). Upper Saddle River, NJ: Prentice Hall.
- Hamermesh, D. S. i Parker, A. (2005). Beauty in the Classroom: Instructors' Pulchritude and Putative Pedagogical Productivity. *Economics of Education Review*, 24(4), 369-376.
- Krueger, A. B. (1999). Experimental Estimates of Education Production Functions. *Quarterly Journal of Economics*, 114(2), 497-532.
- Stock, J. H. i Watson, M. W. (2003, 2007). *Introduction to Econometrics*. Boston: Addison-Wesley.
- National Center for Health Statistics (2016). *Natality Detail File, 2014 United States*. ICPSR 36461. https://doi.org/10.3886/ICPSR36461.v1

# OAE — Ekonometrijski skupovi podataka

Ovaj repozitorij sadrži ekonometrijske skupove podataka u Stata (`.dta`) formatu za izravno učitavanje putem interneta (bez ručnog preuzimanja datoteka) u **Stati**, **R-u** i **Pythonu**.

## Struktura repozitorija

| Mapa / lokacija | Broj datoteka | Opis |
| --- | :---: | --- |
| [`wooldridge/`](https://github.com/vincus27/OAE/tree/main/wooldridge) | 115 | Skupovi podataka (`.dta`) iz udžbenika Jeffrey M. Wooldridge, *Introductory Econometrics: A Modern Approach* (izvezeno iz R paketa [`wooldridge`](https://justinmshea.github.io/wooldridge/) v1.4.7). |
| [`poe/`](https://github.com/vincus27/OAE/tree/main/poe) | 158 | Skupovi podataka (`.dta`) iz udžbenika R. Carter Hill, William E. Griffiths i Guay C. Lim, *Principles of Econometrics, 5th Edition* (PoE5). |
| [`sem_zadatak26_27/`](https://github.com/vincus27/OAE/tree/main/sem_zadatak26_27) | 13 (+ primjer) | Skupovi podataka za seminarski zadatak iz Osnova ekonometrije, ak. god. 2026./27., i baza za primjer iz uputa (FIFA 23). Opis baza, izvori i način učitavanja u [`sem_zadatak26_27/README.md`](https://github.com/vincus27/OAE/blob/main/sem_zadatak26_27/README.md). |
| Root repozitorija (`/`) | 7 | Dodatni skupovi podataka za nastavu i vježbe: `arrivals.dta`, `eu_panel.dta`, `gorivo.dta`, `msi-turizam.xlsx`, `rdrobust_senate.dta`, `sbaza.dta`, `zupanije.dta`. |

### Osnovni URL-ovi za izravno učitavanje

Zamijenite `<naziv>` imenom željenog skupa podataka (bez ekstenzije, malim slovima):

- **Wooldridge:** `https://raw.githubusercontent.com/vincus27/OAE/main/wooldridge/<naziv>.dta`
- **PoE5:** `https://raw.githubusercontent.com/vincus27/OAE/main/poe/<naziv>.dta`
- **Seminarski zadatak 2026./27.:** `https://raw.githubusercontent.com/vincus27/OAE/main/sem_zadatak26_27/<naziv>.dta`
- **Ostale datoteke u rootu:** `https://raw.githubusercontent.com/vincus27/OAE/main/<datoteka>`

---

## 1. Učitavanje podataka u Stati

Stata može izravno učitati `.dta` datoteke putem URL-a naredbom `use`:

```stata
* Primjer — Wooldridge (wage1.dta)
use "https://raw.githubusercontent.com/vincus27/OAE/main/wooldridge/wage1.dta", clear
describe
summarize

* Primjer — Principles of Econometrics 5e (food.dta)
use "https://raw.githubusercontent.com/vincus27/OAE/main/poe/food.dta", clear
describe
summarize
```

### Brži rad s više skupova podataka (`global` makroi)

Na početku `.do` datoteke možete definirati osnovne putanje:

```stata
global wooldridge "https://raw.githubusercontent.com/vincus27/OAE/main/wooldridge"
global poe        "https://raw.githubusercontent.com/vincus27/OAE/main/poe"
global oae        "https://raw.githubusercontent.com/vincus27/OAE/main"

use "$wooldridge/hprice1.dta", clear
use "$poe/cps5_small.dta", clear

* Primjer učitavanja datoteke iz roota repozitorija
use "$oae/gorivo.dta", clear
```

---

## 2. Učitavanje podataka u R-u

Za učitavanje Stata `.dta` datoteka u R-u preporučuje se paket **`haven`** jer izravno podržava URL-ove i novije Stata formate (Stata 13+, u kojima su spremljene datoteke u mapi `poe/`, dok osnovni paket `foreign::read.dta()` podržava samo Stata formate do verzije 12).

```r
# Instalacija paketa (samo prvi put):
# install.packages("haven")

library(haven)

# Primjer — Wooldridge (wage1.dta)
wage1 <- read_dta("https://raw.githubusercontent.com/vincus27/OAE/main/wooldridge/wage1.dta")
head(wage1)

# Primjer — Principles of Econometrics 5e (food.dta)
food <- read_dta("https://raw.githubusercontent.com/vincus27/OAE/main/poe/food.dta")
head(food)

# Primjer — datoteka iz roota repozitorija (gorivo.dta)
gorivo <- read_dta("https://raw.githubusercontent.com/vincus27/OAE/main/gorivo.dta")
```

### Pomoćna funkcija za jednostavnije učitavanje u R-u

```r
library(haven)

load_oae <- function(dataset, folder = c("wooldridge", "poe", "")) {
  folder <- match.arg(folder)
  base_url <- "https://raw.githubusercontent.com/vincus27/OAE/main"
  path <- if (nzchar(folder)) paste(folder, paste0(dataset, ".dta"), sep = "/") else paste0(dataset, ".dta")
  read_dta(paste(base_url, path, sep = "/"))
}

wage1 <- load_oae("wage1", "wooldridge")
food  <- load_oae("food", "poe")
```

> **Napomena za R korisnike:** Wooldridgeovi skupovi podataka dostupni su i izravno putem CRAN paketa `wooldridge` (`install.packages("wooldridge"); library(wooldridge); data("wage1")`), uključujući ugrađenu dokumentaciju (`?wage1`).

---

## 3. Učitavanje podataka u Pythonu

U Pythonu možete učitati `.dta` datoteke izravno s GitHuba pomoću funkcije `pandas.read_stata()`:

```python
import pandas as pd

# Primjer — Wooldridge (wage1.dta)
wage1 = pd.read_stata(
    "https://raw.githubusercontent.com/vincus27/OAE/main/wooldridge/wage1.dta"
)
print(wage1.head())

# Primjer — Principles of Econometrics 5e (food.dta)
food = pd.read_stata(
    "https://raw.githubusercontent.com/vincus27/OAE/main/poe/food.dta"
)
print(food.head())

# Primjer — datoteka iz roota repozitorija (gorivo.dta)
gorivo = pd.read_stata(
    "https://raw.githubusercontent.com/vincus27/OAE/main/gorivo.dta"
)
```

### Pomoćna funkcija i čitanje opisa varijabli (variable labels)

```python
import pandas as pd

BASE_URL = "https://raw.githubusercontent.com/vincus27/OAE/main"

def load_oae(dataset: str, folder: str = "wooldridge") -> pd.DataFrame:
    prefix = f"{folder}/" if folder else ""
    url = f"{BASE_URL}/{prefix}{dataset}.dta"
    return pd.read_stata(url)

wage1 = load_oae("wage1", "wooldridge")
food = load_oae("food", "poe")

# Pregled opisa varijabli (ako su spremljeni u .dta datoteci, npr. u PoE5)
with pd.read_stata(f"{BASE_URL}/poe/food.dta", iterator=True) as reader:
    print(reader.variable_labels())
```

> **Excel datoteka u rootu (`msi-turizam.xlsx`):** u Pythonu se može učitati putem `pd.read_excel("https://raw.githubusercontent.com/vincus27/OAE/main/msi-turizam.xlsx")` (zahtijeva paket `openpyxl`).

---

## Napomene

- **Nazivi datoteka:** Svi nazivi u mapama `wooldridge/` i `poe/` pisani su malim slovima (URL-ovi na GitHubu razlikuju velika i mala slova). Cjelovit popis datoteka dostupan je izravno u mapama [`wooldridge/`](https://github.com/vincus27/OAE/tree/main/wooldridge) i [`poe/`](https://github.com/vincus27/OAE/tree/main/poe).
- **Kompatibilnost varijabli (`wooldridge/approval.dta`):** Varijabla `X11.Sep` iz izvornog R paketa preimenovana je u `X11_Sep` jer Stata ne dopušta točku u nazivima varijabli.
- **Oznake kategorija (`wooldridge/happiness.dta`):** Oznake vrijednosti (value labels) varijabli `happy`, `income`, `attend`, `region`, `reg16`, `divorce`, `widowed` i `owngun` u izvozu iz R-a bile su pomaknute za jednu kategoriju i ispravljene su 22. 12. 2026. Numeričke vrijednosti nisu mijenjane.
- **Izvor (`rdrobust_senate.dta`):** Izbori za američki Senat 1914.-2010., Cattaneo, Frandsen i Titiunik (2015), *Randomization Inference in the Regression Discontinuity Design: An Application to Party Advantages in the U.S. Senate*, Journal of Causal Inference 3(1). Preuzeto iz [`rdpackages/rdrobust`](https://github.com/rdpackages/rdrobust); čita se u Stati 14 i novijoj.
- **Lokalni (offline) rad:** Cijeli repozitorij možete preuzeti lokalno naredbom:
  ```bash
  git clone https://github.com/vincus27/OAE.git
  ```
  ili putem gumba **Code → Download ZIP** na stranici repozitorija.

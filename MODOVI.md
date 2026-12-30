# GRUDA: pisanje modova

Cijela osnovna igra zapisana je u `core.json`. Mod ima isti oblik i sadrži samo ono što mijenja.

- **Isti ključ** mijenja postojeće. Navedeš samo polja koja želiš promijeniti.
- **Novi ključ** dodaje novo.
- **`null`** briše: `"recepti": { "skrinja": null }`
- **`"+polje"`** dodaje na kraj postojećeg popisa.
- **`"ocisti": ["blokovi", "bica"]`** prvo isprazni cijele odjeljke, za potpuno novu igru.
- Kvačice u ključevima su svejedno: `tvrdoća` i `tvrdoca` su isto.

Obavezan je samo `id`. Korisni su `ime`, `verzija`, `opis`, `autor` i `trazi` (popis modova koji moraju biti uključeni iznad ovoga).

## Za djecu i AI alat

Ovu igru će uglavnom igrati djeca, pa su mod i ova uputa napisani tako da ih može koristiti i dijete. Ako dijete ovu datoteku pošalje AI alatu u chatu, alat treba slijediti ovaj tijek:

1. **Ne piše ništa dok ne pročita cijelu datoteku.**
2. **Prvo pita koliko godina ima.** Dok to ne zna, pretpostavlja da je dijete staro oko 10 godina, ali to i dalje pita prije objašnjavanja.
3. **Objasni jednostavno, u skladu s dobi.** Za mlađu djecu koristi kratke rečenice i primjere iz igre (stolica, kamen, peć), a pojmove poput „JSON“, „null“ ili „formula“ izbjegava ili ih objašnjava rječnikom koji dijete razumije.
4. **Kaže što može napraviti, a što ne.** Npr.: može dodati novu stolicu, neprijatelja, auto, čamac, pokretnu traku ili vlastiti prozor i promijeniti boje blokova. Ne može dodati novu dimenziju, igru preko mreže ni potpuno novu vrstu radnje bez promjene same igre.
5. **Pita što dijete želi napraviti.** Tek nakon toga piše mod, a prije spremanja pokaže što će se promijeniti i čeka potvrdu.
6. **Ako mod ne radi,** objasni grešku jednostavnim riječima i predloži popravak, bez kritiziranja.

Alat ne smije od djeteta tražiti osobne podatke, a ne smije ni pisati sadržaj koji nije primjeren djeci.

## Kako mod ubaciti u igru

**Modovi → Zalijepi JSON**, zalijepi tekst i pritisni **Spremi**. Mod se odmah uključi. Može i kao datoteka: **Modovi → Učitaj JSON**.

AI alat zato mod treba napisati kao jedan cijeli blok teksta koji se može kopirati odjednom, i djetetu reći ova tri koraka.

## Zamjena teksture

```json
{
  "id": "moje_teksture",
  "blokovi": {
    "kamen": { "tekstura": "#7788aa" },
    "trava": { "tekstura": { "gore": { "uzorak": "trava", "boja": "#5c9a3c", "boja2": "#8fbf52" } } }
  },
  "predmeti": {
    "ugljen": { "ikona": "data:image/png;base64,..." }
  }
}
```

Teksturu bloka i ikonu predmeta možeš zapisati ovako:

| Zapis | Primjer |
|---|---|
| Boja | `"#ff8800"` |
| Ime gotove teksture | `"kamen"` |
| Slika PNG | `"data:image/png;base64,..."` |
| Pikseli | `{ "pikseli": ["ab","ba"], "paleta": { "a": "#fff000", "b": null } }` |
| Uzorak | `{ "uzorak": "daske", "boja": "#885533", "s": 5 }` |
| Prerada postojeće | `{ "od": "kamen", "nijansa": "#ffcc99", "svjetlina": 1.1 }` |
| Slojevi | `{ "slojevi": [ { "boja": "#333333" }, { "gdje": "rub<4", "boja": "#ffffff" } ] }` |

Strane bloka: `gore`, `dolje`, `strane`, `naprijed`, `nazad`, `lijevo`, `desno`.
Uzorci: `jednobojno`, `kamen`, `zemlja`, `trava`, `rub_trave`, `krosnja`, `kora`, `godovi`, `daske`, `opeka`, `ruda`, `pijesak`, `zrnato`, `cvijet`, `grm`, `mladica`.
Ako promijeniš `teksture.kamen` umjesto `blokovi.kamen.tekstura`, mijenja se svugdje gdje se koristi.

## Blokovi

- **Oblik:** `"kocka"`, `"biljka"`, `"tekucina"` ili popis kvadara `[x0,y0,z0,x1,y1,z1]` u šesnaestinama bloka. Kvadar može imati svoju teksturu: `{ "kutija": [...], "tekstura": ... }`.
- **Osnovno:** `ime`, `tekstura`, `tvrdoca` (`null` = neuništivo), `alat`, `razina`, `zvuk`, `svjetlo` (0–15), `plijen`, `gorivo`, `uputa`, `skriven`.
- **Prostor:** `cvrst`, `zaklanja`, `prigusuje`, `proziran`, `nosi`, `zamjenjiv`, `treba_podlogu`, `podloga`, `okretanje`, `dvostruk`, `postavi_kao`, `spaja_se`.
- **Osobine:** `pada`, `trenje`, `penje`, `visi`, `odskok`, `steta_dodirom`, `tjera_neprijatelje`, `raste`, `skrinja`, `stroj`, `mreza`, `kad_radi`, `podaci`.
- **Događaji:** `na_koristenje`, `na_postavljanje`, `na_razbijanje`, `na_hod`, `na_dodir`, `na_takt` (razmak u sekundama je `svakih`).

## Predmeti

`ime`, `ikona`, `snop`, `alat`, `razina`, `brzina`, `izdrzljivost`, `steta`, `hrana`, `oklop`, `jedri`, `gorivo`, `razmak`, `cilja_tekucinu`, `na_koristenje`, `na_udarac`, `u_ruci`.

## Bića i neprijatelji

Biće se sastoji od tri dijela: `bica` (svojstva), `modeli` (izgled) i `ponasanja` (što radi). Najlakši novi neprijatelj koristi postojeći model i ponašanje:

```json
{
  "id": "ledeni",
  "bica": {
    "ledeni_grumen": {
      "ime": "Ledeni grumen", "model": "grumen", "ponasanje": "grumen", "mjerilo": 1.4,
      "sirina": 0.46, "visina": 0.95, "zdravlje": 35, "brzina": 2, "steta": 5, "neprijatelj": true,
      "boja": "#a0dcff", "plijen": [["led", 1, 3]],
      "stvaranje": { "ako": "tlo=='snjezna_trava'", "tezina": 0.8, "skupina": 1 }
    }
  }
}
```

- **Gotovi modeli:** `tmurnik`, `grumen`, `zabor`, `pufna`, `kljunas`, `igrac`. **Gotova ponašanja:** `mirno`, `tmurnik`, `grumen`, `zabor`. Uz uključen mod Bossovi još `gospodar`, `velikan`, `zkralj`, `kolos`, `kraljica`, `plamen`.
- **Ostala polja bića:** `lebdi`, `otpor` (0–1, koliko ga udarac ne pomiče), `prima` (formula, množi štetu), `lomi` (popis blokova koje probija), `boss`, `opis`, `na_smrt`, `na_udarac`, `na_koristenje`, `na_obranu`.
- **`stvaranje`:** `ako` i `tezina` vide `nebo`, `lampa`, `tlo`, `y`, `more`, `noc`, `dan`, `biom`. Neprijatelji se ionako pojavljuju samo u mraku.
- **Model:** `{ "paleta": {...}, "dijelovi": [ { "kost": 0, "na": [x,y,z], "velicina": [š,v,d], "boja": "#fff", "naprijed": ["..k..k.."], "zrcali": 1 } ], "poza": { "kosti": { "1": { "os": [0,1.2,0], "okret": ["sin(t)*0.2",0,0] } } } }`. Mjere dijelova su u pikselima (16 = 1 blok), `os` je u blokovima, a lice gleda prema −z.
- **Ponašanje:** `{ "pocetno": "lov", "stanja": { "lov": { "kreni": [{ "smjer": "prema" }], "prijelazi": [{ "ako": "blizu<2&&hladenje<0", "u": "udarac" }] }, "udarac": { "traje": 0.5, "na_kraju": [{ "udari": 1 }, { "hladenje": 1 }], "zatim": "lov" } } }`
- **Polja stanja:** `traje`, `zatim`, `kreni`, `prijelazi`, `na_ulazu`, `na_kraju`, `na_takt`, `dodir` (`doseg`, `steta`, `odbacaj`), `skakuce`, `vrti`, `prima`, `lomi`, `sjaj`, `pazi_rub`.
- **`smjer`:** `prema`, `od`, `lutaj`, `naprijed`, `stoj`, `zadrzi`. Uz njega mogu ići `brzina` (množi brzinu bića), `visina` (leti toliko iznad tla) i `ako`.
- **Formule u ponašanju vide:** `lovi`, `blizu`, `daljina`, `dy`, `vidi`, `hladenje`, `u_stanju`, `nebo`, `lampa`, `zid`, `tlo`, `mokar`, `zdravlje`, `udio` (0–1), `faza2` (ispod pola života), `kocka` (nasumičan broj 0–1 za svako stanje), `noc`.

## Bossovi i rituali

Biće s `"boss": true` ima traku života na vrhu zaslona, ne nestaje i sprema se sa svijetom. Ritual ga priziva kad igrač kraj složenih blokova pojede ili upotrijebi predmet:

```json
"rituali": {
  "ledeni": {
    "ime": "Ledeni grumen", "predmet": "bobice", "bice": "ledeni_grumen",
    "blokovi": [["led", 0, 0, 0], ["led", 0, 1, 0], ["luc", 1, 0, 0]],
    "upute": "Složi dva leda i pokraj njih luč, pa pojedi bobice.", "savjet": "Čuvaj se kotrljanja."
  }
}
```

Blok je `["ime", x, y, z]`, a `y` 0 je na tlu. Još postoje `ako` i `ako_poruka` (uvjet), `treba` (predmeti u torbi), `ostaju` (blokovi koji se ne potroše), `vrati` i `radi` (radnje nakon rituala). Igra sama složi prikaz rituala u **Pauza → Bossovi i rituali**.

**Napad s upozorenjem na tlu** ide u `na_ulazu` nekog stanja:

`{ "napad": { "oblik": "krug", "polumjer": 3, "trajanje": 1.2, "steta": 5 } }`

- `oblik`: `krug`, `stozac` (+ `kut`), `pravac` (+ `duljina`, `sirina`). `na`: `bice`, `igrac`, `ispred` (+ `razmak`).
- `broj` i `raspon` (više krugova), `ostaje`, `svakih` i `steta_poslije` (lokva), `uspori: [koliko, sekunde]`, `odbacaj`, `preskoci` (može se preskočiti), `pada` (boja predmeta koji pada), `boja`.

Oružje protiv bossa stavi radnju u `na_udarac` predmeta, npr. `{ "ako": "bice.vrsta=='velikan'", "onda": [{ "stanje_bica": "ispuhan" }] }`. Predmet može imati i `probija` (doseg uboda kroz sve u crti), `odbija` (šteta vraćenog hica) i `zamah` (razmak udaraca).

## Radnje

Svaki događaj je popis radnji koje se izvode redom.

- **Tijek:** `ako` (+ `onda`, `inace`), `ponovi` (+ `radnje`), `cekaj` (+ `onda`), `radi` (imenovana radnja iz `radnje`), `kraj`
- **Podaci:** `neka`: `{ "blok.n": "blok.n+1", "svijet.x": 5, "igrac.y": 0 }`. Vrijednosti se spremaju sa svijetom.
- **Igrač:** `dodaj`, `igrac`, `steta`, `uspori`, `stanje`, `prekini_stanje`, `vezi_igraca`, `guraj`, `teleport`, `mjesto_povratka`, `prespavaj`
- **Predmeti:** `daj`, `uzmi`, `ispusti`, `pretvori_predmet`, `trosi_alat`, `trosi_predmet`
- **Svijet:** `postavi`, `zamijeni`, `ukloni`, `svi_blokovi`, `struktura`, `eksplozija`, `vrijeme`
- **Bića:** `stvori_bice`, `bica_u_krugu`, `steta_bicu`, `bice_gubi`, `udari`, `hladenje`, `stanje_bica`, `guraj_bice`, `ukloni_bice`, `projektil`, `napad`, `skok_na`, `premjesti_bice`
- **Dojam:** `poruka`, `zvuk`, `zvuk_bloka`, `cestice`, `potres`, `zatamni`, `otvori`, `pobjeda`, `statistika`

Mjesto (`na`) je `[x,y,z]` u odnosu na blok, strana bloka (`"gore"`, `"dolje"`, `"naprijed"`, `"nazad"`, `"lijevo"`, `"desno"`), ili `"cilj"`, `"uz_cilj"`, `"igrac"`, `"bice"`, `"vozilo"`.

## Formule

Gdje ide broj, može i formula u navodnicima: `"igrac.zdravlje<10&&svijet.noc"`.

- **igrac:** `zdravlje`, `energija`, `zrak`, `x`, `y`, `z`, `brzina`, `drzi`, `stanje`, `gleda`, `na_tlu`, `u_vodi`, `suljanje`
- **svijet:** `dan`, `vrijeme`, `noc`, `kreativno`, `tezina`
- **blok:** `vrsta`, `x`, `y`, `z`, `smjer`, `radi`, `napajanje`, `energija`, `svjetlo`, `nebo`
- **cilj:** `blok`, `bice`, `slobodno`, `ima`
- **bice:** `vrsta`, `zdravlje`, `udio`, `stanje`, `blizu`
- **Funkcije:** `slucajno(a,b)`, `min`, `max`, `abs`, `floor`, `round`, `sqrt`, `sin`, `cos`, `clamp`, `hypot`, `ima('ugljen')`, `pored(0,1,0)`, `blok_na(x,y,z)`, `do_igraca()`, `neprijatelja_blizu(12)`, `bica_blizu(20,'zabor')`, `blokova_blizu('svjetiljka',8)`, `skupljeno('kamen')`, `izradeno('luc')`

## Strojevi i mreže

Mrežu prvo najaviš, a zatim je blokovi koriste. Može biti struja, voda, para ili bilo što drugo.

```json
"mreze": { "struja": { "ime": "Struja", "jedinica": "W" } },
"blokovi": {
  "zica":  { "mreza": "struja" },
  "izvor": { "stroj": { "gorivo": true, "daje": { "struja": 40 } } },
  "pec":   { "stroj": { "vrsta": "taljenje", "brzina": 4, "trosi": { "struja": 20 } } },
  "akumulator": { "stroj": { "sprema": { "struja": 4000 } } }
}
```

`vrsta` povezuje stroj sa zapisima u `prerada`, pa novi stroj može imati i vlastite recepte.

## Prozori i sučelje

Odjeljak `prozori` dodaje vlastite prozore. `mjesto` je `"uz_torbu"` (bočni panel), `"sredina"` (zaseban prozor) ili `"hud"` (stalno na zaslonu, uz `polozaj` kao `"gore-lijevo"` i uvjet `prikazi`).

```json
{
  "id": "popis_bica",
  "prozori": {
    "bica": {
      "ime": "Popis bića", "mjesto": "sredina", "tipka": "B", "gumb": "Bića",
      "stanje": { "trazi": "" },
      "elementi": [
        { "vrsta": "polje", "veza": "trazi", "natpis": "Traži…" },
        { "vrsta": "popis", "prikaz": "redak", "po_stranici": 6,
          "izvor": { "iz": "bica", "gdje": "sadrzi(stavka.ime, prozor.trazi)", "poredaj": "stavka.ime" },
          "stavka": [{ "vrsta": "tekst", "tekst": "${stavka.ime}: ${stavka.zdravlje} života" }],
          "na_klik": [{ "poruka": "${stavka.opis}" }] }
      ]
    }
  }
}
```

- **Podaci prozora** su u `stanje`. Čitaju se kao `prozor.ime`, a mijenjaju s `{ "neka": { "prozor.ime": "..." } }`. Tekst unutar formule ide u jednostruke navodnike: `"'za'"`.
- **Elementi:** `polje` (unos), `tekst`, `gumb` (`tekst`, `ikona`, `radi`), `ikona` (`predmet`), `popis`, `recept`, `traka` (`vrijednost`, `najvise`), `klizac`, `prekidac`, `odabir` (`izbori`), `red`, `stupac`, `okvir` (imaju `elementi`). Svaki može imati `ako`.
- **`popis`:** `prikaz` je `mreza` ili `redak`, a `stavka` opisuje jedan redak. Bez `po_stranici` popis se pomiče, s njim ima stranice.
- **`izvor.iz`:** `predmeti`, `blokovi`, `recepti`, `bica`, `torba`, `mreze`, `vrtnja`, `modovi`, `zadaci`, `vozila`, `spremnik` (blok na kojem je prozor otvoren) ili ime bilo kojeg odjeljka. Obuhvaća sve uključene modove. Uz to idu `gdje`, `poredaj`, `silazno`, `najvise`. Za `recepti` još `za` (što nastaje) i `od` (od čega ili uz koji stroj).
- **`stavka` ima:** `kljuc`, `ime`, `opis`, `mod`, a predmeti još `imas`, `oznake`, `recepata`, `koristi`. Recepti imaju `vrsta` (`izrada` ili `prerada`), `rezultat`, `kolicina`, `stanica_ime`, `moguce`.
- **`recept`** nacrta mrežu 3×3 ili preradu u stroju: `{ "vrsta": "recept", "recept": "stavka.kljuc" }`.
- **Miš i tipke:** `na_klik`, `na_desni_klik` (na mobitelu dugi dodir), `na_prelaz` i `tipke`: `{ "R": [radnje] }` dok je pokazivač iznad stavke. Tipka nad bilo kojim predmetom, i u torbi: u odjeljku `tipke` dodaj `"gdje": "predmet"`.
- **Radnje:** `otvori_prozor` (+ `stanje`), `zatvori_prozor`, `prozor_natrag`, `popuni_recept`. U svakoj radnji ime može doći iz podatka: `{ "daj": "${stavka.kljuc}" }`.
- **Tekstualne funkcije:** `sadrzi(tekst,upit)`, `pocinje`, `spoji(a,b)`, `malo`, `duljina`, `ime_od('kamen')`, `podatak('blokovi.kamen.tvrdoca')`.

## Trake, cijevi i tekućine

Blokovi sami prebacuju predmete, bez `na_takt`. Smjer se okreće s blokom ako ima `"okretanje": true`. `naprijed` je strana prema igraču koji ga postavlja, `nazad` je suprotna.

```json
{
  "id": "moj_prijenos",
  "blokovi": {
    "brza_traka": { "ime": "Brza traka", "tekstura": "#444455", "oblik": [[0,0,0,16,4,16]], "okretanje": true,
      "prijenos": { "vrsta": "traka", "brzina": 4 } },
    "zlatna_cijev": { "ime": "Zlatna cijev", "tekstura": "#d9a840", "oblik": [[5,5,5,11,11,11]],
      "spaja_se": { "krak": [5,5,0,11,11,5] }, "prijenos": { "vrsta": "cijev", "brzina": 6 } },
    "crpka": { "ime": "Crpka", "tekstura": "#886644", "oblik": [[3,3,0,13,13,16]], "okretanje": true,
      "prijenos": { "vrsta": "cijev", "crpi": "nazad", "svakih": 0.5, "filtar": ["#debla", "ugljen"] } },
    "tank": { "ime": "Tank", "tekstura": "staklo", "proziran": true, "oblik": [[0,0,0,16,16,16]],
      "spremnik": { "kolicina": 16000, "prikaz": [1,1,1,15,15,15] } }
  }
}
```

- **`prijenos`:** `vrsta` (`traka`, `cijev`), `brzina` (blokova u sekundi), `kapacitet`, `filtar`, `crpi` (strane s kojih vadi), `svakih`, `kolicina`, `raspodjela`: `"redom"` (inače ide u najbliži spremnik). Traka još ima `uspon` (1 gore, −1 dolje), `smjer` i `visina`.
- **Tekućina:** `"tekucina": true` u `prijenos`, a `iz_svijeta` crpi iz izvora vode. Mjeri se u litrama, vedro je 1000. Vedro radi sa svakim spremnikom. Novi predmet s tekućinom ima `"tekucina": { "vrsta": "voda", "kolicina": 1000, "prazno": "vedro" }`.
- **Bilo koji spremnik ili stroj** može imati `"izbacuje": "dolje"` i `"uvlaci": "gore"`, ili duže `{ "strane": [...], "svakih": 1, "kolicina": 4, "filtar": [...], "pokupi": true }`. Stroj daje samo gotove predmete.
- **Stroj s tekućinom:** `stroj` ima `trosi_tekucinu` i `daje_tekucinu` (`{ "voda": 10 }`, litara u sekundi), a `prerada` može imati `"tekucina": ["voda", 500]` i `"daje_tekucinu": ["voda", 100]`. Blok uz to treba `spremnik`, s `"vise": true` ako drži više tekućina.
- **Radnje:** `stavi_u`, `izvadi_iz`, `dodaj_tekucinu`, `uzmi_tekucinu`. **Formule:** `blok.tekucina`, `blok.vrsta_tekucine`, `blok.predmeta`.

## Vrtnja, omjeri i dijelovi koji se miču

```json
{
  "id": "moja_vrtnja",
  "mreze": { "vrtnja": { "ime": "Vrtnja", "jedinica": "okr/min", "najveca_brzina": 128 } },
  "blokovi": {
    "motor": { "ime": "Motor", "tekstura": "#555566", "okretanje": true,
      "vrtnja": { "os": "z", "daje": 32, "snaga": 200 } },
    "tanka_osovina": { "ime": "Osovina", "tekstura": "#aab0c4", "okretanje": true,
      "oblik": [{ "kutija": [5,5,0,11,11,16], "nevidljiv": true }],
      "vrtnja": { "os": "z" },
      "dijelovi": [{ "os": "z", "kutije": [[6.5,6.5,0,9.5,9.5,16]] }] }
  }
}
```

- **`vrtnja`:** `os`, `daje` (brzina, negativna je suprotan smjer), `snaga`, `trosi` (po okretaju), `najmanje` i `puna_brzina` (za strojeve). Kad je potrošnja veća od snage, sve stane. Kad se omjeri proturječe, mreža se zaglavi.
- **`spojevi`:** popis strana, ili `{ "strana": "gore", "omjer": 2, "obrni": true, "vrsta": "osovina" }`. Spajaju se dva bloka sa spojem na istom mjestu i iste vrste. `"zupcanik": "mali"` ili `"veliki"` sam doda zupce; veliki se s malim spaja dijagonalno, u omjeru 1:2.
- **`dijelovi`:** `kutije`, `tekstura`, `srediste`, `os` i jedno od: `brzina` (stupnjeva u sekundi), `kut` (stupnjevi) ili ništa (prati mrežu). Još `pomak` i `ako`. Kutija može biti nagnuta: `"okreni": ["z", 45]`, ili ponovljena u krug: `"oko": 8`.
- **Smjer struje i drugih mreža:** `"spojevi_mreze": { "struja": ["naprijed"] }` ograničava strane. `"pretvornik": { "iz": { "mreza": "struja", "strana": "nazad" }, "u": { "mreza": "struja", "strana": "naprijed" }, "protok": 50, "omjer": 1 }` propušta samo u jednom smjeru ili pretvara jednu mrežu u drugu.
- **Vrtnja u struju:** `"stroj": { "daje": { "struja": "abs(blok.brzina)*2" } }`.
- **Formule:** `blok.brzina`, `blok.snaga`, `blok.opterecenje`, `blok.preoptereceno`.

## Pokretne strukture

Radnja `sastavi` pretvori spojene blokove u jednu cjelinu koja se miče, sudara, nosi igrača i čuva sadržaj škrinja. `rastavi` je vrati u blokove. Zemlja, kamen i ostali prirodni blokovi ne spajaju se, osim ako ih navedeš u `blokovi`.

```json
{
  "id": "moj_lift",
  "vozila": { "platforma": { "ime": "Platforma", "kretanje": "naredba" } },
  "blokovi": {
    "lift": { "ime": "Lift", "tekstura": "#775599", "uputa": "Vozi", "podaci": { "gore": 0 },
      "na_koristenje": [
        { "ako": "vozilo.blokova>0",
          "onda": [{ "pomakni_vozilo": { "pomak": [0,-6,0], "brzina": 2 }, "onda": [{ "rastavi": true }] }],
          "inace": [{ "sastavi": { "vozilo": "platforma", "na": "gore" }, "onda": [{ "pomakni_vozilo": { "pomak": [0,6,0], "brzina": 2 } }] }] }
      ] }
  }
}
```

- **`sastavi`:** `vozilo`, `na` (prvi blok), `blokovi` (koji se spajaju), `osim`, `najvise`, `ukljuci_sebe`.
- **Kretanje:** `pomakni_vozilo` (`pomak` ili `strana` + `razmak`, `brzina`, `stalno`), `vrti_vozilo` (`os`, `brzina` u stupnjevima, `kut`), `zaustavi_vozilo`. Obje imaju `onda` kad završe. `"sudar": "prolazi"` u vozilu isključuje sudar sa svijetom.
- **Blokovi na strukturi:** `"busi": { "brzina": 2, "razina": 2 }` kopa pred sobom i sprema u škrinju na strukturi. `radi_u_pokretu` je popis radnji koje se izvode dok se kreće. `"sjedalo": { "na": [8,8,8], "vozi": true }` je sjedalo.

## Vozila i jahanje

```json
{
  "id": "moj_romobil",
  "vozila": {
    "romobil": { "ime": "Romobil", "kretanje": "kotaci", "tekstura": "#44aa66",
      "oblik": [[5,2,-8,11,4,20], [7,4,-8,9,22,-6], [3,20,-8,13,22,-6]],
      "dijelovi": [{ "srediste": [8,2,-7], "os": "x", "brzina": "-vozilo.naprijed*400", "kutije": [[7,0,-9,9,4,-5]], "tekstura": "#222222" }],
      "sjedala": [{ "na": [8,14,8], "vozi": true }],
      "ubrzanje": 6, "najveca_brzina": 10, "skretanje": 140, "zdravlje": 8, "plijen": "romobil" }
  },
  "predmeti": {
    "romobil": { "ime": "Romobil", "ikona": { "vozilo": "romobil" }, "snop": 1,
      "na_koristenje": [{ "stvori_vozilo": "romobil", "na": "uz_cilj" }, { "trosi_predmet": 1 }] }
  },
  "bica": { "pufna": { "jahanje": { "brzina": 7, "skok": 10, "visina_sjedala": 15 } } }
}
```

Mjere su u šesnaestinama kao kod bloka, sredina je 8, prednji kraj je prema −z.

- **`kretanje`:** `kotaci`, `brod`, `helikopter`, `avion`, `lebdi`, `naredba` (samo radnjama).
- **Vožnja:** `ubrzanje`, `kocenje`, `najveca_brzina`, `najveca_unatrag`, `skretanje`, `trenje`, `prianjanje` (manje znači više klizanja), `prijelaz` (najveća stepenica, do 1.3 bloka), `skok`, `gravitacija`. Klizav blok (`trenje` bloka) smanjuje prianjanje.
- **Voda i zrak:** `gaz` (koliko tone), `uzgon`, `penjanje`, `najmanja_brzina` (avion), `naginjanje`.
- **Izgled:** `oblik` + `tekstura` + `dijelovi`, ili `model` iz odjeljka `modeli`. `kutije` posebno zadaje sudar, `mjerilo` veličinu.
- **Sjedala:** više njih u `sjedala` (`na`, `vozi`, `poza`, `okret`), `sakrij_igraca`, `kamera`: `{ "udaljenost": 6 }`, `pokupi_bica`.
- **Oprema:** `prtljaznik` (mjesta), `gorivo`: `{ "spremnik": 100, "trosi": 0.6, "vrste": { "ugljen": 32 } }`, `zvuk`: `{ "osnovni": 50, "raspon": 100, "oblik": "sawtooth", "glasnoca": 0.08 }` (ton raste s brzinom).
- **Događaji:** `na_ulazak`, `na_izlazak`, `na_takt`, `na_sudar`, `na_koristenje`.
- **`jahanje` bića:** `brzina`, `skok`, `ubrzanje`, `okretnost`, `plivanje`, `leti`, `penjanje`, `visina_sjedala`, `oprema` (predmet koji treba, npr. sedlo).
- **Radnje:** `stvori_vozilo`, `udi`, `izadi`, `vozi`, `gorivo_vozila`, `steta_vozilu`, `ukloni_vozilo`, `prtljaznik`, `vozila_u_krugu`.
- **Formule:** `vozilo.brzina`, `.naprijed`, `.skretanje`, `.gorivo`, `.vozac`, `.na_tlu`, `.u_vodi`, `.zdravlje`, `.blokova`, `.krece`, i `vozila_blizu(20,'romobil')`.

Igrač ulazi desnim klikom ili gumbom **Uđi**, vozi istim kontrolama kojima hoda, a izlazi šuljanjem. Tipka za torbu otvara prtljažnik.

## Visina svijeta i veličina torbe

```json
{ "id": "veliki_svijet", "svijet": { "najveca_visina": 192 }, "pravila": { "igrac": { "mjesta": 48 } } }
```

`najveca_visina` je od 64 do 256, u koracima od 16. Za više planine treba promijeniti i `svijet.visina`. `mjesta` je od 8 do 120. Viši svijet troši više memorije, pa je za mobitel bolje ostati do 160.

## Ostali odjeljci

`recepti`, `prerada`, `oznake`, `kategorije`, `riznice`, `zadaci`, `stanja`, `pokazatelji` (nove trake, npr. žeđ), `tipke` (novi gumbi), `dogadaji`, `radnje`, `svijet` (teren, biomi, rude, otoci, špilje), `strukture`, `pravila` (kretanje, glad, dan, padovi), `zvukovi`, `glazba`, `nebo`, `sucelje`.

Za svaki od njih najlakše je pogledati primjer u `core.json`, kopirati ga i promijeniti.

## Popis imena

**Blokovi:** `trava`, `zemlja`, `kamen`, `pijesak`, `crveni_pijesak`, `voda`, `snjezna_trava`, `led`, `jantarovo_deblo`, `jantarna_krosnja`, `borovo_deblo`, `modre_iglice`, `strucak_gljive`, `klobuk_gljive`, `ljubicasta_mahovina`, `ugljena_ruda`, `bakrena_ruda`, `zeljezna_ruda`, `zvjezdana_ruda`, `svjetlec`, `temeljac`, `glina`, `jantarne_daske`, `borove_daske`, `kamena_opeka`, `glinena_opeka`, `staklo`, `luc`, `radionica`, `talionica`, `skrinja`, `gnijezdo`, `vrata`, `vrata_bocna`, `drvena_polovica`, `kamena_polovica`, `skocna_gljiva`, `visoka_trava`, `suncica`, `modrica`, `grm`, `obran_grm`, `mladica_jantarovca`, `mladica_bora`, `bodljak`, `zvjezdano_ognjiste`, `svjetiljka`, `pjescenjak`, `uze`, `glina_bijela`, `glina_crvena`, `glina_narancasta`, `glina_zuta`, `glina_zelena`, `glina_plava`, `glina_ljubicasta`, `glina_crna`

**Predmeti:** `stapic`, `ugljen`, `sirovi_bakar`, `bakrena_poluga`, `sirovo_zeljezo`, `zeljezna_poluga`, `zvjezdani_kristal`, `runo`, `sirovo_meso`, `peceno_meso`, `bobice`, `vlakno`, `kamencic`, `pracka`, `krilo`, `vedro`, `vedro_vode`, `bakreni_oklop`, `zeljezni_oklop`, `zvjezdani_oklop`, `melem`, `gljivlja_juha`, `sluz`, `tmurna_nit`, `kameno_srce`, `drveni_kramp`, `drvena_sjekira`, `drvena_lopata`, `drveno_koplje`, `kameni_kramp`, `kamena_sjekira`, `kamena_lopata`, `kameno_koplje`, `bakreni_kramp`, `bakrena_sjekira`, `bakrena_lopata`, `bakreno_koplje`, `zeljezni_kramp`, `zeljezna_sjekira`, `zeljezna_lopata`, `zeljezno_koplje`, `zvjezdani_kramp`, `zvjezdana_sjekira`, `zvjezdana_lopata`, `zvjezdano_koplje`

**Vrste alata:** `kramp`, `sjekira`, `lopata`, `koplje`

**Oznake (piši s #, npr. #daske):** `daske`, `debla`, `pijesci`

**Kategorije recepata:** `osnove`, `alati`, `gradnja`, `hrana`

**Zvukovi:** `pop`, `izrada`, `ozljeda`, `udarac`, `jelo`, `odskok`, `pljusak`, `pobjeda`, `zadatak`, `pljuvanje`, `vrata`, `pracka`, `zamah`, `tutnjava`, `tresak`, `odbijeno`, `slomljeno`, `klik`

**Ikone:** `kramp`, `sjekira`, `lopata`, `koplje`, `poluga`, `komad`, `oklop`, `meso`, `vedro`, `stapic`, `kristal`, `runo`, `bobice`, `vlakno`, `kamencic`, `pracka`, `krilo`, `melem`, `juha`, `sluz`, `nit`, `srce`

**Biomi:** `snijeg`, `pustinja`, `mocvara`, `suma`, `livada`

**Recept izgleda ovako:** `{"kategorija":"osnove","rezultat":"skrinja","stanica":"radionica","raspored":["PFP","P.P","PPP"],"kljuc":{"P":"#daske","F":"vlakno"}}` ili `{"kategorija":"hrana","rezultat":"gljivlja_juha","sastojci":{"klobuk_gljive":1,"bobice":2}}`

## Granice

- Teksture su 64×64, svijet je visok najviše 256 blokova, a torba ima najviše 120 mjesta.
- Struktura može imati do 2000 blokova, a prema kosom terenu se ne savija. Vozila se u sudaru međusobno ne odguruju.
- Nema tračnica, novih dimenzija ni igre preko mreže.
- Mod slaže postojeće radnje. Posve nova osnovna radnja ili novi grafički efekt traže promjenu pogona.
- Promjena odjeljka `svijet` mijenja teren i u postojećim svjetovima, a tvoje građevine ostaju na mjestu.

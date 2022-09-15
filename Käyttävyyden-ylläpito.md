# Käyttävyyden ylläpito

## Varmuuskopioi 
Vasmuuskopioinnin suunnittelussa huomioitava

1. Media johon varmistetaan: nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen kestää > varmuuskopiointistrategiat

* Täysivarmistus (Full backup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differentiaalivarmistus (differintal backup): kaikki edellisen täysivarmistuksen jälkeen muuttuneet tiedostot varmistetaan, muttei merkitä
varmistettavaksi 
* inkrementalisuus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmisstetaviksi.

Palauttaminen: 

Differentaalivarmistusstategiassa palautetaan ensin täysivarmistus ja sitten viimeinen differentiaalivarmistus. Ajan myötä differenttaalivarmistuten
ottamiseen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää siloin, kun varmistusta ollaan ottamassa.

inkrementaalivarmistuksessa palautetaan ensin täysivarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäiseen 
inkrementaalivvarmistuksessa vaalima aika pysyy "Lyhyenä" mutta palautusaika yleensä pidempi kun differentimentaalivarmistus tekniikassa.

### Miter hoidetaan varmistusten välillä lisäys tai muutetut tiedot.

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:
1. Vikasietoisilla levyalijärjestelmillä -> **RAID** (Redudant Array of Inexpensive Disks), esim. peilaus (mirroring) tai kahdennus (cuplexing)
[Raid-tasot wikipediassa](https://fi.wikipedia.org/wiki/RAID_(tietotekniikka)

2. Ryvästämällä palvelimia (clustering): samat tiedot tallenetaan eri palvelimen muodostemaan ryväkseen eli klusteriin. Tiedot voidaan
tallentaa samanaikaisesti tai siten, että päivitys tapahtuu yhteen palvelimeenm josta tiedot kopioidaan muihin palvelimiin (relpikonti, replicotion)

3. Tapahtumakäsittelyä (transaction) tukevia tietokantoja käyttämällä: Tietokantaan tehdyt muutokset (CUD, Create, Update) kirjoitetaan
tietokantatiedoston (database file) lisäksi erilliseen taphtumalokitiedostoon ( transaction log), joka sijoitetaan eri fyysiselle levylle tai 
palvelimelle kuin varsinaisen tietokanta.

^^palutus: Täysvarmistus + viimeinen differentaalikopio / kaikki inkrementaalikopiot + häntäloki (tail log)^^, varmistus median sisältö pitää myös verrata alkuperäiseen mediaan -> verify.


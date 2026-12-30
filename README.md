# mappe-moto

Mappe dell'Italia da usare senza connessione, divise in zone di un grado per lato.

I file sono nelle [versioni pubblicate](../../releases). Il nome di una zona è la longitudine e la latitudine del suo angolo a sud-ovest: `11_43.zip` va da 11° a 12° est e da 43° a 44° nord, e comprende Firenze.

Ogni zona contiene:

- `map.mbtiles`: la mappa da disegnare, in riquadri vettoriali da zoom 11 a 14
- `relief.mbtiles`: le quote del terreno, da zoom 9 a 11
- `search.db`: vie, numeri civici e luoghi utili, in un archivio SQLite
- `roads/`: la rete stradale per calcolare i percorsi con Valhalla

`base.zip` contiene tutta l'Italia con meno dettaglio. `index.json` elenca le zone, con la dimensione e l'impronta SHA-256 di ogni file.

Le zone di una versione vanno usate insieme: la rete stradale di una continua in quella accanto.

## Dati e licenze

Questi file sono ricavati dai dati elencati qui sotto e si distribuiscono con licenza [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), salvo le parti che hanno una licenza propria.

- Strade, passi e luoghi: © contributori di [OpenStreetMap](https://www.openstreetmap.org/copyright), ODbL 1.0, e [Overture Maps Foundation](https://overturemaps.org), ODbL 1.0 e CDLA Permissive 2.0. Versione 2026-12-16.
- Indirizzi: ANNCSU, Istat e Agenzia delle Entrate, CC BY 4.0. I numeri civici sono stati raggruppati per via.
- Quote: Copernicus DEM GLO-30, © DLR e.V. 2010-2014 e © Airbus Defence and Space GmbH 2014-2018, fornito nell'ambito di COPERNICUS dall'Unione europea e dall'ESA; tutti i diritti riservati. Quote ricalcolate.

I dati possono contenere errori: sulla strada valgono sempre i cartelli.

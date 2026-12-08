# Brazil — OpenStreetMap places and cities

The named places and the cities of **Brazil** (BR), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 608,748 places in 58 part(s) of this repository
- 258,174 cities, towns, villages and hamlets in 21 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **420 cities**, **3,041 towns** and 254,713 smaller settlements, 258,174 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Alagoinhas | city | -12.1335 | -38.4208 |
| Almadina | city | -14.7040 | -39.6383 |
| Almirante Tamandaré | city | -25.3133 | -49.2998 |
| Alta Floresta | city | -9.8698 | -56.0835 |
| Altamira | city | -3.2041 | -52.2100 |
| Altos | city | -5.0394 | -42.4612 |
| Alvorada | city | -29.9981 | -51.0772 |
| Americana | city | -22.7392 | -47.3306 |
| Ananindeua | city | -1.3740 | -48.4017 |
| Angra dos Reis | city | -23.0064 | -44.3163 |
| Anápolis | city | -16.3333 | -48.9526 |
| Aparecida de Goiânia | city | -16.8227 | -49.2452 |
| Apucarana | city | -23.5525 | -51.4611 |
| Aracaju | city | -10.9162 | -37.0775 |
| Araguari | city | -18.6511 | -48.1934 |
| Araguaína | city | -7.1937 | -48.2065 |
| Arapiraca | city | -9.7549 | -36.6615 |
| Arapongas | city | -23.4153 | -51.4294 |
| Araraquara | city | -21.7887 | -48.1773 |
| Araras | city | -22.3572 | -47.3839 |
| Araripina | city | -7.5769 | -40.5038 |
| Araruama | city | -22.8733 | -42.3429 |
| Araucária | city | -25.5861 | -49.4051 |
| Araxá | city | -19.6009 | -46.9409 |
| Araçatuba | city | -21.2080 | -50.4390 |
| Arcoverde | city | -8.4209 | -37.0548 |
| Aripuanã | city | -10.1739 | -59.4542 |
| Ariquemes | city | -9.9077 | -63.0331 |
| Assis | city | -22.6621 | -50.4206 |
| Assu | city | -5.5836 | -36.9139 |
| Atibaia | city | -23.1177 | -46.5548 |
| Açailândia | city | -4.9515 | -47.5007 |
| Bacabal | city | -4.2318 | -44.7812 |
| Bagé | city | -31.3314 | -54.1063 |
| Balneário Camboriú | city | -26.9924 | -48.6340 |
| Balsas | city | -7.5321 | -46.0372 |
| Barbacena | city | -21.2254 | -43.7735 |
| Barcarena | city | -1.5108 | -48.6191 |
| Barra do Corda | city | -5.4968 | -45.2485 |
| Barra do Garças | city | -15.8916 | -52.2618 |
| Barra Mansa | city | -22.5428 | -44.1692 |
| Barras | city | -4.2446 | -42.2920 |
| Barreiras | city | -12.1440 | -44.9967 |
| Barreirinhas | city | -2.7541 | -42.8260 |
| Barretos | city | -20.5531 | -48.5697 |
| Barueri | city | -23.5112 | -46.8765 |
| Bauru | city | -22.3174 | -49.0690 |
| bela vista | city | -6.7273 | -39.5219 |
| Belford Roxo | city | -22.7636 | -43.3996 |
| Belo Horizonte | city | -19.9227 | -43.9451 |
| Belém | city | -1.4506 | -48.4682 |
| Bento Gonçalves | city | -29.1657 | -51.5201 |
| Betim | city | -19.9703 | -44.2065 |
| Birigui | city | -21.2908 | -50.3414 |
| Blumenau | city | -26.9196 | -49.0658 |
| Boa Vista | city | 2.8209 | -60.6720 |
| Bom Jesus | city | -9.0712 | -44.3584 |
| Bom Jesus da Lapa | city | -13.2578 | -43.4068 |
| Botucatu | city | -22.8880 | -48.4411 |
| Bragança | city | -1.0574 | -46.7635 |

The other 3,401 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.

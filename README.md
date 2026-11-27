# Reps & Bites food packs

Offline product packs for the [Reps & Bites](https://github.com/Kristiii101) app. Each pack is a SQLite
file with the food products sold in one country, so barcode scanning and food search work without
internet. The app downloads `packs.json` from the latest release and then the pack for the user's
country.

Each pack keeps up to 20,000 products of its country: the ones scanned most on Open Food Facts,
then the most complete. So search stays fast on the phone and every pack is under 50 MB. Products
outside a pack are still found online.

| Pack | Country | Products |
| --- | --- | --: |
| `ae.db` | الإمارات | 5,028 |
| `ar.db` | Argentina | 6,978 |
| `at.db` | Österreich | 19,783 |
| `au.db` | Australia | 19,859 |
| `be.db` | België / Belgique | 19,828 |
| `bg.db` | България | 12,054 |
| `br.db` | Brasil | 19,827 |
| `ca.db` | Canada | 19,955 |
| `ch.db` | Schweiz / Suisse / Svizzera | 19,916 |
| `cl.db` | Chile | 5,142 |
| `co.db` | Colombia | 5,769 |
| `cz.db` | Česko | 15,684 |
| `de.db` | Deutschland | 19,947 |
| `dk.db` | Danmark | 19,831 |
| `ee.db` | Eesti | 6,009 |
| `es.db` | España | 19,881 |
| `fi.db` | Suomi | 19,872 |
| `fr.db` | France | 19,951 |
| `gb.db` | United Kingdom | 19,806 |
| `gr.db` | Ελλάδα | 9,347 |
| `hk.db` | 香港 | 4,146 |
| `hr.db` | Hrvatska | 5,965 |
| `hu.db` | Magyarország | 9,390 |
| `ie.db` | Ireland | 19,453 |
| `il.db` | ישראל | 7,458 |
| `in.db` | India | 10,543 |
| `it.db` | Italia | 19,842 |
| `jp.db` | 日本 | 19,941 |
| `lt.db` | Lietuva | 7,315 |
| `lu.db` | Lëtzebuerg | 9,961 |
| `lv.db` | Latvija | 4,019 |
| `ma.db` | المغرب / Maroc | 10,000 |
| `mx.db` | México | 13,183 |
| `nl.db` | Nederland | 19,886 |
| `no.db` | Norge | 19,928 |
| `nz.db` | New Zealand | 13,434 |
| `ph.db` | Pilipinas | 4,456 |
| `pl.db` | Polska | 19,549 |
| `pt.db` | Portugal | 15,812 |
| `re.db` | La Réunion | 3,451 |
| `ro.db` | România | 13,630 |
| `rs.db` | Srbija | 3,618 |
| `ru.db` | Россия | 16,582 |
| `sa.db` | السعودية | 5,630 |
| `se.db` | Sverige | 19,780 |
| `sg.db` | Singapore | 6,733 |
| `si.db` | Slovenija | 3,894 |
| `sk.db` | Slovensko | 5,667 |
| `th.db` | ประเทศไทย | 8,539 |
| `tr.db` | Türkiye | 5,777 |
| `ua.db` | Україна | 5,374 |
| `us.db` | United States | 19,936 |
| `za.db` | South Africa | 6,291 |

## Contents

- Product names (the country's language, English and the product's main language), brand, barcode,
  serving size, and per 100 g: energy, fat, saturated fat, carbohydrates, sugars, protein and salt
  (the values EU labels must show).
- `estimated`: fiber, vitamins and minerals. The Open Food Facts export mixes label values with its
  own estimates from the ingredient list without saying which is which, so all of these are treated
  as estimates and the app marks them as estimated.
- `categories`: the median vitamin and mineral values of products in each Open Food Facts category,
  computed from products worldwide that list them. The app uses them to **estimate** values a
  product does not list, and marks them as estimated.

## Source and licence

Contains data from [Open Food Facts](https://world.openfoodfacts.org), available under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Individual
contents are under the [Database Contents License](https://opendatacommons.org/licenses/dbcl/1-0/).

The packs are an adapted version of the Open Food Facts database and are themselves made available
under the ODbL 1.0. You may use, share and adapt them under the same terms: keep this attribution
and licence notice, and share any adapted database under the ODbL.

Estimated values are typical values of similar products, not measurements. Data may be incomplete
or wrong; it is provided as is, without warranty. It is not medical or dietary advice.

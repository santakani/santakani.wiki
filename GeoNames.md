We use [GeoNames](http://www.geonames.org/) dump data and API to import some country and city information, including names, latitude and longitude, timezone.

## Database Support

In country and city table, a `geoname_id` column to link to GeoNames data, and a `imported_at` column to record last time of data import.

## Initial Import

Use data dump from <http://download.geonames.org/export/dump/>. Country data use `countryInfo.txt` and city data use `cities15000.zip` (contains only major cities).

Dump files are csv format plain text files.

Columns in `countryInfo.txt`:

Column # | Field | Content | Import?
---------|-------|---------|--------
0 | ISO | AD | Yes
1 | ISO3 | AND | No
2 | ISO-Numeric | 020 | No
3 | FIPS | AN | No
4 | Country | Andorra | Yes
5 | Capital | Andorra la Vella | No
6 | Area(in sq km) | 468 | No
7 | Population | 84000 | No
8 | Continent | EU | Yes
9 | Top Level Domain | .ad | No
10 | CurrencyCode | EUR | Yes
11 | CurrencyName | Euro | No
12 | Phone | 376 | No
13 | Postal Code Format | AD### | No
14 | Postal Code Regex | ^(?:AD)*(\d{3})$ | No
15 | Languages | ca | No
16 | geonameid | 3041565 | Yes
17 | neighbours | ES,FR | No
18 | EquivalentFipsCode | - | No

Columns in `cities15000.txt`:

Column # | Field | Content | Import?
---------|-------|---------|--------
0 | geonameid | 658225 | Yes
1 | Name | Helsinki | Yes (Name)
2 | ASCII Name | Helsinki | Yes (slug)
3 | Alt. Names | Elsin'ki,Elsinki,Elzinki,Gel'sinki,Ḥélsinki,ヘルシンキ,赫尔辛基... | No
4 | Latitude | 60.16952 | Yes
5 | Longitude | 24.93545 | Yes
6 | Feature Class | P | No
7 | Feature Code | PPLC | No
8 | Country Code | FI | No
9 | CC2 | | No
10 | Admin1 Code | 01 | No
11 | Admin2 Code | 011 | No
12 | Admin3 Code | 091 | No
13 | Admin4 Code | | No
14 | Population | 558457 | No
15 | Elevation | | No
16 | GTOPO30 | 26 | No
17 | Timezone | Europe/Helsinki | Yes
18 | Modification Date | 2014-09-25 | No

## Update Through API

GeoNames API has rate limits. So we only fetch data from API by click buttons on website. API calls to GeoNames are done by PHP. Only when imported data is older than 30 days, they could be imported again.

Use getJSON API, example:

http://api.geonames.org/getJSON?geonameId=658225&username=guoyunhe
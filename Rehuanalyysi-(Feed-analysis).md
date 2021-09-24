Viitattu: EL01(2)

-   Laboratorioanalyysi (Luken laboratoriossa tehdyt analyysit
    > tallentuvat LIMS-järjestelmään) 

-   Mittaus 1/päivä – 1/viikko / navetta (tai ruokintapöytä) 

| Tunnus | Nimi / Relaatio rooli                                       | Tyyppi                 | Toistettavuus | Kuvaus                                                                      | Viittaus |
|--------|-------------------------------------------------------------|------------------------|---------------|-----------------------------------------------------------------------------|----------|
| RA01   | Näytetunnus (Sample Id)                                     | Merkkijono             | 1..1          | Näytteen tunniste                                                           |          |
| RA02   | Paikka (Location)                                           | Merkkijono             | 0..1          | Paikka (näytteenoton paikka, navetta, Viikki, Jokioinen tai Maaninka)       |          |
| RA03   | Laboratorio (Laboratory)                                    | Koodisto: Laboratorio  | 0..1          | Analyysilaboratorio                                                         |          |
| RA04   | Analyysin numero (Analysis number)                          | Merkkijono             | 1..1          | Analyysinäytteen tunniste (analyysin numero)                                |          |
| RA05   | Rehun nimi (Feed name)                                      | Merkkijono             | 1..1          | Rehun nimi                                                                  |          |
| RA06   | Rehu ID (Feed Id)                                           | Relaatio: Rehu         | 1..1          | Rehuanalyysin liitos syötetyn rehun koostumukseen                           |          |
| RA07   | Kuvausteksti (Description)                                  | Merkkijono             | 0..1          | Mahdollinen muu analyysinäytteen kuvausteksti                               |          |
| RA08   | Koenumero (Experiment number)                               | Merkkijono             | 1..1          | Koenumero                                                                   |          |
| RA09   | Näytepäivämäärä alkaen (Sample start date)                  | Päivämäärä             | 1..1          | Näytepäivämäärän alkamisaika. Aikaväli tai jakso, jota rehunäyte edustaa    |          |
| RA10   | Näytepäivämäärä päättyen (Sample end date)                  | Päivämäärä             | 0..1          | Näytepäivämäärän päättymisaika. Aikaväli tai jakso, jota rehunäyte edustaa  |          |
| RA11   | Primäärinen kuiva-ainepitoisuus (Primary dry matter)        | Kokonaisluku           | 0..1          | Primäärinen kuiva-ainepitoisuus (g/kg)                                      |          |
| RA12   | Sekundäärinen kuiva-ainepitoisuus (Secondary dry substance) | Kokonaisluku           | 0..1          | Sekundäärinen kuiva-ainepitoisuus (g/kg)                                    |          |
| RA13   | Tuhkapitoisuus (Ash content)                                | Kokonaisluku           | 0..1          | Tuhkapitoisuus (g/kg)                                                       |          |
| RA14   | Raakavalkuaispitoisuus (Crude protein)                      | Kokonaisluku           | 0..1          | Raakavalkuaispitoisuus (g/kg ka)                                            |          |
| RA15   | Rasvapitoisuus (Fat)                                        | Kokonaisluku           | 0..1          | Rasvapitoisuus (g/kg ka)                                                    |          |
| RA16   | NDF                                                         | Kokonaisluku           | 0..1          | NDF-pitoisuus (g/kg ka)                                                     |          |
| RA17   | INDF                                                        | Kokonaisluku           | 0..1          | INDF (g/kg ka)                                                              |          |
| RA18   | ADF                                                         | Kokonaisluku           | 0..1          | ADF-pitoisuus (g/kg ka)                                                     |          |
| RA19   | Tärkkelyspitoisuus (Starch)                                 | Kokonaisluku           | 0..1          | Tärkkelyspitoisuus (g/kg ka)                                                |          |
| RA20   | AIA                                                         | Kokonaisluku           | 0..1          | AIA-pitoisuus (g/kg ka)                                                     |          |
| RA21   | OA:n sellulaasiliukoisuus in vitro (Cellulase solubility)   | Kokonaisluku           | 0..1          | OA:n sellulaasiliukoisuus in vitro (g/kg OA)                                |          |
| RA22   | OA:n sulavuus in vitro (Digestivity)                        | Kokonaisluku           | 0..1          | OA:n sulavuus in vitro (g/kg OA)                                            |          |
| RA23   | D-arvo (D-value)                                            | Kokonaisluku           | 0..1          | D-arvo (g/kg ka)                                                            |          |
| RA24   | pH                                                          | Desimaaliluku          | 0..1          | pH                                                                          |          |
| RA25   | Sokeripitoisuus (Sugar)                                     | Desimaaliluku          | 0..1          | Sokeripitoisuus (%)                                                         |          |
| RA26   | NH3-N                                                       | Desimaaliluku          | 0..1          | NH3-N (%)                                                                   |          |
| RA27   | Etanoli (Ethanol)                                           | Desimaaliluku          | 0..1          | Etanoli (%)                                                                 |          |
| RA28   | Kokonais-N (Total N)                                        | Desimaaliluku          | 0..1          | Kokonais-N (%)                                                              |          |
| RA29   | Maitohappo (Lactic acid)                                    | Desimaaliluku          | 0..1          | Maitohappo (%)                                                              |          |
| RA30   | Etikkahappo (Acetic acid)                                   | Desimaaliluku          | 0..1          | Etikkahappo (%)                                                             |          |
| RA31   | Propionihappo (Propionic acid)                              | Desimaaliluku          | 0..1          | Propionihappo (%)                                                           |          |
| RA32   | Voihappo (Butyric acid)                                     | Desimaaliluku          | 0..1          | Voihappo (%)                                                                |          |
| RA33   | Isovoihappo (Isobutyric acid)                               | Desimaaliluku          | 0..1          | Isovoihappo (%)                                                             |          |
| RA34   | Isovaleriaanahappo (Isovaleric acid)                        | Desimaaliluku          | 0..1          | Isovaleriaanahappo (%)                                                      |          |
| RA35   | Kapronihappo (Capronic acid)                                | Desimaaliluku          | 0..1          | Kapronihappo (%)                                                            |          |
| RA36   | Organisaatio (Organization)                                 | Koodisto: Organisaatio | 1..1          |                                                                             |          |
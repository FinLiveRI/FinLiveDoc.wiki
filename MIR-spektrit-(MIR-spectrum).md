Viitattu: EL01(2), LT13(5)

Maitonäytteiden MIR-spektrit tallennetaan Valion laboratoriossa ja data
täytyy toistaiseksi ainakin Jokioisen tutkimusnavetan
osalta pyytää Valiolta (poimitaan Fujitsun avulla). Spektrit tallentuvat
sekä koenäytteistä että tuotosseurantanäytteistä. Normaalisti
valiolaisilta tiloilta spektrit tallentuvat
automaattisesti Mtechin tietokantaan.

| Tunnus | Nimi / Relaatio rooli                 | Tyyppi                        | Toistettavuus | Kuvaus                                       | Viittaus |
|--------|---------------------------------------|-------------------------------|---------------|----------------------------------------------|----------|
| MI01   | EU-tunnus (EU Id)                     | Relaatio: Eläimen perustiedot | 1..1          | Eläimen yksilöivä globaalisti uniikki tunnus |          |
| MI02   | Näytetunnus (Sample Id)               | Merkkijono                    | 1..1          | Näytteen tunniste                            |          |
| MI03   | Näytteenottopvm (Sampling date)       | Päivämäärä                    | 1..1          | Näytteenottopvm                              |          |
| MI04   | Analysointipäivämäärä (Analysis date) | Päivämäärä                    | 1..1          | Analysointipäivämäärä                        |          |
| MI05   | Analysaattori (Analyzer)              | Merkkijono                    | 1..1          |                                              |          |
| MI06   | Exportid                              | Merkkijono                    | 0..1          | Exportid (analysaattorista)                  |          |
| MI07   | Lypsykerta (Milking event)            | Koodisto                      | 1..1          | Lypsykerta (aamu/ilta)                       |          |
| MI08   | Absorbanssiarvo (Absorbance value)    | Kokonaisluku                  | 0..1          | Absorbanssiarvot 1-1060                      |          |
| MI10   | Lypsytapahtuma                        | Relaatio: Lypsytapahtuma      | 1..1          |                                              |          |
| MI11   | Organisaatio (Organization)           | Koodisto: Organisaatio        | 1..1          |                                              |          |
| MI12   | Laboratorio (Laboratory)              | Koodisto: Laboratorio         | 1..1          | Laboratorio, jossa näyte otettu              |          |

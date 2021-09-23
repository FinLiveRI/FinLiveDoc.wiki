# Eläimen perustiedot (Animal)

Viitattu: POI1(2.1), SIE1(2.2), TII1(2.3), EPA1(2.4), RU03(3), LT01(6),
KA02(7), MA01(8), RE01(10), VE01(11), SO01(12), MI01(13)

| Tunnus | Nimi / Relaatio rooli                      | Tyyppi                              | Toistettavuus | Kuvaus                                       | Viittaus |
|--------|--------------------------------------------|-------------------------------------|---------------|----------------------------------------------|----------|
| EL01   | EU-tunnus (EU ID)                          | Merkkijono                          | 1..1          | Eläimen yksilöivä globaalisti uniikki tunnus |          |
| EL02   | Nimi (Name)                                | Merkkijono                          | 0..1          | Eläimen nimi                                 |          |
| EL03   | Rotu (Breed)                               | Koodisto: Eläimen perustiedot: Rotu | 0..1          | Eläimen rotu                                 |          |
| EL04   | Sukupuoli (Gender)                         | Koodisto: Female/Male               | 0..1          | Eläimen sukupuoli                            |          |
| EL05   | Syntymäpäivä (Birth date)                  | Päivämäärä                          | 0..1          |                                              |          |
| EL05   | Korvanumero (Animal ID)                    | Merkkijono                          | 0..1          | Eläimen Korvanumero tilalla.                 |          |
|        |                                            |                                     |               |                                              |          |
| EL06   | Karjanumero (Farm ID)                      | Koodisto: Navetta                   | 0..1          | Eläimen Karjanumero (navettakohtainen)       |          |
| EL07   | Tilalle tulo (Arrival date)                | Päivämäärä                          | 0..1          | Osto- tai syntymäpäivä                       |          |
| EL08   | Poikiminen (Calving)                       | Relaatio: Poikiminen                | 0..n          | Tiedot poikimisesta                          |          |
| EL09   | Siemennys (Insemination)                   | Relaatio: Siemennys                 | 0..n          |                                              |          |
| EL010  | Tiineystarkastus (Gestation inspection)    | Relaatio: Tiineystarkastus          | 0..n          |                                              |          |
| EK11   | Paino (Weight)                             | Relaatio: Eläimen paino             | 0..n          |                                              |          |
| EK12   | Tilalta poistopvm (Departure data)         | Päivämäärä                          | 0..1          |                                              |          |
| EK13   | Tilalta poistaminen syy (Departure reason) | Merkkijono                          | 0..1          |                                              |          |
| EK14   | Organisaatio (Organization)                | Koodisto: Organisaatio              | 1..1          |                                              |          |

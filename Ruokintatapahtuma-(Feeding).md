Viitattu: EL01(2)

Syöttötapahtuma. Automaattimittaus Insentec RIC-kupeilla, erillisessä
väkirehukioskissa tai lypsyrobotilla.

| Tunnus | Nimi / Relaatio rooli                | Tyyppi                                          | Toistettavuus | Kuvaus                                                              | Viittaus |
|--------|--------------------------------------|-------------------------------------------------|---------------|---------------------------------------------------------------------|----------|
| RU01   | Laitetunnus (Equipment Id)           | Koodisto: Laitteiston tunnisteet (Equipment Id) | 1..1          | Laitteiston yksilöivä tunniste. Insentec-laitteistolla kupin numero |          |
| RU02   | Tyyppi (Equipment type)              | Koodisto: Ruokintalaitteen (Feeding type)       | 1..1          | Insentec/väkirehukioski/lypsyrobotti                                |          |
| RU03   | EU-tunnus (EU Id)                    | Relaatio: Eläimen perustiedot                   | 1..1          | Eläimen yksilöivä globaalisti uniikki tunnus                        |          |
| RU04   | RFID                                 | Merkkijono                                      | 1..1          | Lehmän Insentec RFID numero                                         |          |
| RU05   | Korvanumero (Animal ID)              | Merkkijono                                      | 1..1          | Lehmän Korvanumero                                                  |          |
| RU06   | Karjanumero (Farm ID)                | Koodisto: Navetta                               | 1..1          | Eläimen Karjanumero (navettakohtainen)                              |          |
| RU07   | Käynnin alkuaika (Visit start time)  | Aikaleima                                       | 1..1          |                                                                     |          |
| RU08   | Käynnin loppuaika (Visit end time)   | Aikaleima                                       | 0..1          |                                                                     |          |
| RU09   | Käynnin kesto (Visit duration)       | Aika                                            | 0..1          | Käynnin kesto (s)                                                   |          |
| RU10   | Rehun paino (Feed weight)            | Desimaaliluku                                   | 0..1          | Rehun paino kupissa käynnin alussa                                  |          |
| RU11   | Rehun kulutus (Feed consumption)     | Desimaaliluku                                   | 0..1          | Rehun kulutus/kg                                                    |          |
| RU12   | Rehu ID (Feed Id)                    | Relaatio: Rehu                                  | 1..1          |                                                                     |          |
| RU13   | Organisaatio (Organization)          | Koodisto: Organisaatio                          | 1..1          |                                                                     |          |

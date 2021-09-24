Viitattu: EL01(2), MA08(8),MI10(13)

| Tunnus | Nimi / Relaatio rooli                          | Tyyppi                        | Toistettavuus | Kuvaus                                                             | Viittaus |
|--------|------------------------------------------------|-------------------------------|---------------|--------------------------------------------------------------------|----------|
| LT01   | EU-tunnus (EU Id)                              | Relaatio: Eläimen perustiedot | 1..1          | Eläimen yksilöivä globaalisti uniikki tunnus                       |          |
| LT02   | Karjanumero (Farm ID)                          | Koodisto: Navetta             | 1..1          | Eläimen Karjanumero (Barn) (navettakohtainen)                      |          |
| LT03   | Kokonaismaitomäärä (Total milk weight)         | Desimaaliluku                 | 1..1          | Maitomäärä (kg) . Tietokanta laskee automaattisesti kokonaissumman |          |
| LT04   | OE maitomäärä (RF milk)                        | Desimaaliluku                 | 0..1          | Maitomäärä. Neljä lukua per lehmän lypsykerta                      |          |
| LT05   | OT maitomäärä (RB milk)                        | Desimaaliluku                 | 0..1          | Maitomäärä. Neljä lukua per lehmän lypsykerta                      |          |
| LT06   | VE maitomäärä (LF milk)                        | Desimaaliluku                 | 0..1          | Maitomäärä. Neljä lukua per lehmän lypsykerta                      |          |
| LT07   | VT maitomäärä (LB milk)                        | Desimaaliluku                 | 0..1          | Maitomäärä. Neljä lukua per lehmän lypsykerta                      |          |
| LT08   | Alkuaika (Start time)                          | Aikaleima                     | 1..1          |                                                                    |          |
| LT09   | Loppuaika (End time)                           | Aikaleima                     | 1..1          |                                                                    |          |
| LT10   | OE Sähkönjohtokyky (RF conductivity)           | Desimaaliluku                 | 0..1          | Sähkönjohtokyky. Neljä lukua per lehmän lypsykerta                 |          |
| LT11   | OT Sähkönjohtokyky (RB conductivity)           | Desimaaliluku                 | 0..1          | Sähkönjohtokyky. Neljä lukua per lehmän lypsykerta                 |          |
| LT12   | VE Sähkönjohtokyky (LF conductivity)           | Desimaaliluku                 | 0..1          | Sähkönjohtokyky. Neljä lukua per lehmän lypsykerta                 |          |
| LT13   | VT Sähkönjohtokyky (LB conductivity)           | Desimaaliluku                 | 0..1          | Sähkönjohtokyky. Neljä lukua per lehmän lypsykerta                 |          |
| LT14   | Soluluku (Somatic cell count)                  | Merkkijono?                   | 0..1          | (vain robotti; ei käytössä Viikissä)                               |          |
| LT15   | Väri (Colour)                                  | Koodisto                      | 0..1          | Maidon väri                                                        |          |
| LT16   | Lämpötila (Temperature)                        | Desimaaliluku                 | 0..1          | Maidon lämpötila (°C)                                              |          |
| LT17   | Virtauksen kokonaiskesto (Total flow duration) | Kokonaisluku                  | 0..1          | Maidon virtauksen kesto (s) . Neljä eri lukua                      |          |
| LT18   | OE Virtauksen kesto (RF flow duration)         | Kokonaisluku                  | 0..1          | Maidon virtauksen kesto (s) .                                      |          |
| LT19   | OT Virtauksen kesto (RR flow duration)         | Kokonaisluku                  | 0..1          | Maidon virtauksen kesto (s) .                                      |          |
| LT20   | VE Virtauksen kesto (LF flow duration)         | Kokonaisluku                  | 0..1          | Maidon virtauksen kesto (s) .                                      |          |
| LT21   | VT Virtauksen kesto (LR flow duration)         | Kokonaisluku                  | 0..1          | Maidon virtauksen kesto (s) .                                      |          |
| LT22   | Lypsyjärjestelmä (Milking system)              | Relaatio: Lypsyjärjestelmä    | 1..1          |                                                                    |          |
| LT11   | Organisaatio (Organization)                    | Koodisto: Organisaatio        | 1..1          |                                                                    |          |
| LT12   | Maitoanalyysi (Milk analysis)                  | Relaatio: Maitoanalyysi       | 0..n ?        |                                                                    |          |
| LT13   | MIR-spektri (MIR spectrum)                     | Relaatio: MIR spektrit        | 0..n ?        |                                                                    |          |

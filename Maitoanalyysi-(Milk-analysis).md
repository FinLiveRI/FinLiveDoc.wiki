Viitattu: EL01(2), LT12(5)

Laboratorioanalyysi (analyysit aamu- ja iltamaidosta).
Mittaus 2/viikko - 2/kuukausi/eläin.

| Tunnus | Nimi / Relaatio rooli          | Tyyppi                        | Toistettavuus | Kuvaus                                             | Viittaus |
|--------|--------------------------------|-------------------------------|---------------|----------------------------------------------------|----------|
| MA01   | EU-tunnus (EU Id)              | Relaatio: Eläimen perustiedot | 1..1          | Eläimen yksilöivä globaalisti uniikki tunnus       |          |
| MA02   | Valkuaispitoisuus (Protein)    | Desimaaliluku                 | 0..1          |                                                    |          |
| MA03   | Rasvapitoisuus (Fat)           | Desimaaliluku                 | 0..1          |                                                    |          |
| MA04   | Laktoosipitoisuus (Lactose)    | Desimaaliluku                 | 0..1          |                                                    |          |
| MA05   | Soluluku (Somatic cell count)  | Desimaaliluku                 | 0..1          |                                                    |          |
| MA06   | Aikaleima (Time stamp)         | Aikaleima                     | 1..1          | Maitoanalyysin ajankohta. Päivämäärä + kelloanaika |          |
| MA07   | Karjanumero (Farm ID)          | Koodisto: Navetta             | 1..1          | Eläimen Karjanumero (Barn) (navettakohtainen)      |          |
| MA08   | Lypsytapahtuma (Milking event) | Relaatio: Lypsytapahtuma      | 1..1          |                                                    |          |
| MA09   | Organisaatio (Organization)    | Koodisto: Organisaatio        | 1..1          |                                                    |          |
| MA10   | Laboratorio (Laboratory)       | Koodisto: Laboratorio         | 1..1          | Laboratorio, jossa analyysi on tehty               |          |

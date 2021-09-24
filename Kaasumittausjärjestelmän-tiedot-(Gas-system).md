Viitattu: EL01(2)

Viikissä Greenfeed lypsyrobotin yhteydessä, Maaningalle ja Jokioisille
tulossa Greenfeed-kioskit.

-   Data Excel tiedostona, haettava itse lataamalla palvelusta 

-   Siirto FinLiveen viikoitttain/kuukausittain 

-   0 – 4 mittausta/eläin/päivä (kaikilta päiviltä ei välttämättä ole
    > järjestelmän hyväksymää mittausta)

| Tunnus | Nimi / Relaatio rooli              | Tyyppi                           | Toistettavuus | Kuvaus                                       | Viittaus |
|--------|------------------------------------|----------------------------------|---------------|----------------------------------------------|----------|
| KA01   | Tunniste (Equipment Id)            | Koodisto: Laitteiston tunnisteet | 1..1          | Metaanin mittausjärjestelmän tunniste        |          |
| KA02   | EU-tunnus (EU Id)                  | Relaatio: Eläimen perustiedot    | 1..1          | Eläimen yksilöivä globaalisti uniikki tunnus |          |
| KA03   | RFID                               | Merkkijono                       | 1..1          | Lehmän RFID numero                           |          |
| KA04   | Alkuaika (Start time)              | Aikaleima                        | 1..1          | Käynnin alkuaika                             |          |
| KA05   | Loppuaika (End time)               | Aikaleima                        | 1..1          | Käynnin loppuaika                            |          |
| KA06   | Mittausaika (Measurement duration) | Aika                             | 1..1          | Mittausaika (min)                            |          |
| KA07   | CO2                                | Kokonaisluku                     | 0..1          | CO2 määrä (g)                                |          |
| KA08   | CH4                                | Kokonaisluku                     | 0..1          | CH4 määrä (g)                                |          |
| KA09   | O2                                 | Kokonaisluku                     | 0..1          | O2 määrä (g)                                 |          |
| KA10   | H2                                 | Kokonaisluku                     | 0..1          | H2 määrä (g)                                 |          |
| KA11   | Organisaatio (Organization)        | Koodisto: Organisaatio           | 1..1          |                                              |          |

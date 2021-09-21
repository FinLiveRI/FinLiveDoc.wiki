Alla kuvatuissa taulukoissa on järjestelty FinLive-hankkeen tietomallin attribuutit taulukoihin.  

Attribuuttilistojen jälkeen dokumentissa on tietomallin määrittelyn yhteydessä järjestelmään koodistoiksi tunnistetut tiedot ja niiden alustavat arvolistat. 

Pääluvuissa 1-24 oleviin taulukoihin liittyy seuraavia lukuohjeita: 

* Tunnus kuvaa tässä dokumentissa identifioituja attribuutteja tai tietorakenteita. Nämä samat tunnukset ovat käytössä tämän dokumentin pohjalta piirretyssä UML-kaaviossa 
* Nimi/Relaatio rooli kuvaa attribuutin, tietorakenteen tai relaation nimeä
* Tyyppi kertoo, mitä tyyppiä määritelty attribuutti on
  * Relaatio tarkoittaa sitä, että kyseinen attribuutti viittaa tai rakentuu rakenteellisesta entiteetistä, joita luvut 1-12 kuvaavat. Relaation yhteydessä on aina ilmaistu rakenteellinen entiteetti ja tämän nimi toimii linkkinä dokumentin sisällä ko. entiteettiin
  * Koodisto tarkoittaa sitä, että attribuutti voi saada arvonsa tietystä koodistosta, jotka on määritelty luvussa 12. Tyypin yhteydessä on aina ilmaistu koodiston luvun numero ja tämän nimi, jotka molemmat toimivat tämän dokumentin sisällä linkkinä ko. koodistoon
  * Teksti tarkoittaa tekstimuotoista arvoa, jonka pituuksia ei toistaiseksi ole ollut tarvetta rajoittaa
  * Luku kuvaa lähtökohtaisesti arvoa, jonka tarkkuus on tarkimmillaan kaksi desimaalia
  * Kokonaisluku tarkoittaa lukua, jolla ei ole desimaaleja
  * Boolean tarkoittaa datatyyppiä, joka voi saada arvoksi joko yes (y) tai no (n) (tai true tai false)
* Toistettavuus kertoo, onko tietty attribuutti tai liitos pakollinen ja toistettava
  * 0…1 -> valinnainen, ei voida toistaa
  * 0…n -> valinnainen, voidaan toistaa
  * 1…1 -> pakollinen, ei voida toistaa
  * 1…n -> pakollinen, voidaan toistaa
* Kuvaus kuvaa kyseistä attribuuttia tai liitosta ja sen tarkoitusta – joskus jopa esimerkein.
* Viittaus tarkoittaa kohdetta tämän dokumentin ulkopuolelle. Viitattu kohde vastaa tämän dokumentin attribuuttia tai suhdetta. Viittausta on käytetty lähinnä viittamaan standardeihin (ja siirtoformaatteihin)
* Pää- tai alalukujen otsikoiden jälkeen on listattu ne taulukoissa olevat attribuutit, joista on viitattu kyseiseen pää- tai alalukuun. Attribuutin tunnuksen jälkeen suluissa on linkki siihen pää- tai alalukuun, josta attribuutti löytyy
    
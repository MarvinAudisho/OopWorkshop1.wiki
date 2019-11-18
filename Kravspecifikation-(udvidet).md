# Workshop – Kravspecifikation - ufuldstændig
## **Krav ID** _Navn_ Beskrivelse
1. **F01** _Tilføjelse af bygning_ Det skal være muligt at tilføje en bygning til systemet. En
bygning er kendetegnet ved et unikt navn,
1. **F02** _Fjernelse af bygning_ Det skal være muligt at fjerne en bygning fra systemet, hvorved
sensorer og aktuatorer associeret med bygningen også fjernes.
1. **F03** _Tilføjelse af sensor_ Det skal være muligt at tilføje en sensor til systemet og
associere denne med en bygning. En sensor er kendetegnet ved
et unikt navn, en type (CO2/Temperatur) og dens nuværende
værdi. Værdien er indtil videre bare en dummyværdi, da der i
dette system ikke skal interfaces mod hardware.
1. **F04** _Fjernelse af sensor_ Det skal være muligt at fjerne en given sensor fra systemet,
hvorved den fjernes fra den bygning som den er associeret med.
1. **F05** _Hent sensorværdi_ Det skal være muligt at udlæse CO2 niveau eller temperatur, afhængigt af sensoren.
1. **F06** _Tilføjelse af aktuator_ Det skal være muligt at tilføje en aktuator til systemet og
associere denne med en bygning. En aktuator er kendetegnet
ved et unikt navn, en type (kun ventilation indtil videre), og
dens nuværende setpunkt.
1. **F07** _Fjernelse af aktuator_ Det skal være muligt at fjerne en aktuator fra systemet, hvorved den fjernes fra den bygning som den er associeret med.
1. **F08** _Ændring af aktuatorværdi_ Det skal være muligt at ændre setpunkts-værdien for en
aktuator.
1. **F09** _Hent aktuatorværdi_ Det skal være muligt at udlæse setpunktsværdien for en given
aktuator.
1. **F10** _Liste over bygninger_ Det skal være muligt at hente en liste over bygninger der er
tilføjet til systemet.
1. **F11** _Liste over sensorer_ Det skal være muligt at hente en liste over sensorer
associeret med en given bygning.
1. **F12** _Liste over aktuatorer_ Det skal være muligt at hente en liste over aktuatorer
associeret med en given bygning.
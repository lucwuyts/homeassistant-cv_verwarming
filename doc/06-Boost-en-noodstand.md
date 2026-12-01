# Boost en noodstand

Deze werking is actief in Home Assistant sinds 23 augustus 2026.

## Helpers

| Helper | Functie | Normale stand |
|---|---|---|
| `input_number.cv_boost_aanvoer_temp` | OpenTherm-aanvoertemperatuur tijdens boost | 60 °C bij de opname van 13 november 2026 |
| `input_boolean.cv_ketelsturing_ha_actief` | bepaalt of Home Assistant setpoints naar de ketel mag sturen | aan |

`input_boolean.cv_ketelsturing_ha_actief` is de noodschakelaar. Zet deze uit wanneer een gewone noodthermostaat de ketel moet overnemen. Home Assistant blijft dan wel de overige automatiseringen uitvoeren, maar stuurt setpoint 0 °C om de OpenTherm-override vrij te geven.

## Boostgedrag

| Zone | Boosthelper | Kranen tijdens boost | Ketelsetpoint tijdens boost |
|---|---|---|---:|
| Bureel | `input_boolean.cv_boost_bureel` | Bureel volledig open, setpoint 30 °C zolang lokaal tekort minstens 0,5 °C is | `cv_boost_aanvoer_temp` |
| Living | `input_boolean.cv_boost_living` | Living volledig open, setpoint 30 °C zolang lokaal tekort minstens 0,5 °C is | `cv_boost_aanvoer_temp` |
| Keuken + Tussen | `input_boolean.cv_boost_keuken` | Keuken en Tussen volledig open, setpoint 30 °C zolang lokaal tekort minstens 0,5 °C is | `cv_boost_aanvoer_temp` |

Vanaf een lokaal tekort van 0,5 °C gaat de kraan meteen naar het Tado-maximum van 30 °C en blijft daar tot het tekort kleiner dan 0,5 °C wordt. Een opdracht van 35 °C wordt niet ondersteund. Bij kleinere tekorten gebruikt de regeling `basis + 3 × delta` plus het positieve verschil tussen de lokale kraanmeting en de stabiele ruimtesensor (maximaal +2 °C); het totale kraansetpoint blijft maximaal 30 °C. Bij afnemende vraag verlaagt ze maximaal 0,5 °C per minuut. Een nieuwe ketelvraag start direct op 50 °C bij een tekort boven 2 °C, op 45 °C bij een tekort boven 1 °C tot en met 2 °C, en anders op 30 °C. Alleen als de ruimtetemperatuur vijftien minuten lang niet minstens 0,2 °C stijgt, wordt de aanvoer met 2 °C verhoogd. Deze langere meetperiode houdt rekening met de tragere reactie van de ruimtesensoren zonder geforceerde luchtstroming. Wanneer het tekort onder 0,5 °C zakt, wordt de aanvoer iedere minuut geleidelijk met 2 °C verlaagd. Bij 8 °C wordt de OpenTherm-override vrijgegeven met 0 °C. De limiet is 36 °C bij maximaal 0,75 °C warmtevraag, 42 °C tot 1,25 °C, 50 °C tot 2 °C en normaal 60 °C. Bij een warmtevraag boven 2 °C en buitentemperatuur van 0 °C of lager mag de limiet 65 °C zijn. Een ketelvraag start boven 0,5 °C. Bij een tekort kleiner dan 0,5 °C wordt de lopende aanvoer iedere minuut met 2 °C afgebouwd tot 8 °C, waarna de override met 0 °C wordt vrijgegeven. Bij geen vraag wordt de OpenTherm-override vrijgegeven met 0 °C.

De actieve automatisering is `automation.cv_control_setpoint_dynamisch`. Ze berekent iedere 30 seconden het actuele setpoint en schrijft wijzigingen meteen. `CV Control Setpoint Keepalive` herhaalt een actief setpoint vanaf 8 °C iedere minuut zolang de setpointregelaar recent nog actief is; zo blijft de OTGW-override geldig zonder die wijzigingsactie iedere 30 seconden te herhalen.

| Situatie | OpenTherm-setpoint vanuit Home Assistant |
|---|---:|
| `cv_ketelsturing_ha_actief` uit | 0 °C (override vrijgeven) |
| Boost actief | `input_number.cv_boost_aanvoer_temp` |
| Geen lopende ramp en delta `<= 0,5 °C` | 0 °C (nog geen warmtevraag) |
| Lopende ramp en tekort `< 0,5 °C` | Aanvoer iedere minuut met 2 °C verlagen; bij 8 °C de override vrijgeven met 0 °C |
| Nieuwe warmtevraag: tekort `> 2 °C` | 50 °C direct, nadat vragende kranen zijn ingesteld |
| Nieuwe warmtevraag: `1 °C < tekort <= 2 °C` | 45 °C direct |
| Nieuwe warmtevraag: `0,5 °C < tekort <= 1 °C` | 30 °C direct |
| Tekort groeit tijdens een actieve cyclus | Direct verhogen naar de passende startwaarde van 30, 45 of 50 °C |
| Geen meetbare kamerrespons na vijftien minuten | +2 °C, begrensd op de limiet voor de huidige warmtevraag |
| Kamer reageert minstens 0,2 °C | huidig setpoint vasthouden |

## Controle

Gebruik deze controles na een wijziging of bij twijfel:

1. zet `input_boolean.cv_ketelsturing_ha_actief` uit;
2. controleer in OTGW logging dat Home Assistant geen nieuwe `Control setpoint` writes doet;
3. test dat de gewone noodthermostaat warmtevraag kan maken zonder door Home Assistant te worden teruggezet;
4. zet `input_boolean.cv_ketelsturing_ha_actief` weer aan;
5. start boost op één zone;
6. controleer dat alleen de kranen van die zone naar 30 °C gaan zolang het lokale tekort minstens 0,5 °C is;
7. controleer dat OTGW tijdens boost ongeveer dit toont:

```text
   Write-Data Control setpoint: 60.00
```

De software-noodstand vervangt geen fysieke test. Controleer apart of de noodthermostaat elektrisch en OpenTherm-technisch correct kan overnemen.

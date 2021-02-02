# [Obsolete]
# Conversion Matrices Signal

> ## Contents
> [Signal type](#signal-type) <br/>
> [Signal position](#signal-position) <br/>
> [ATPType](#atptype)

## Signal type
**Type van het lichtsein. De lijst van opties is voorgedefinieerd.**
IMSpoor | Definition (NL) | EULYNX | Details
--- | --- | --- | ---
Unknown | Onbekend | | 
LevelCrossing | 226b/c= Overwegsein t.b.v. het treinverkeer. | LightSignal  |
Automatic | Automatisch sein, niet permissief | LightSignal  |
AutomaticPermissive | Automatisch sein, permissief | LightSignal  |
AtbCodeChange | RS 330= ATB-codewisseling | Sign |
DistantStop | RS 283= Afzonderlijk geplaatst wit lichtsein met driehoek, aankondiging voor een stopplaats (blauwe lamp) | LightSignal |
EndShuntingYard| Einde rangeer lamp |  |
Repeat | RS 272,RS 273= Afzonderlijk geplaatst herhalingssein | LightSignal |
BeginShuntingYard| RS272, RS273= Heuvel seinpaal |  |
CargoSignal | RS 277: H-bak, indien aan: stop voor dit sein (alleen voor goederen) | LightSignal |
TrackVacancyLight | RS 360a/b/c= Signaleringslichten voor spoorbezetting te Kijfhoek | LightSignal |
DistantCargoSignal | RS 276: L-bak: voorsein voor H-bak |  |
CautionLevelCrossing | RS 291a: OOWS: Overwegontruimingswaarschuwingssein voor het treinverkeer | Sign | 
Controlled | Bediend sein | Sign? |
StopDouble | RS 303= Dubbelzijdig stopplaatssein | Sign |
StopSingle | RS 303= Enkelzijdig stopplaatssein | Sign |
HumpSignal | RS 270a/b/c= Op Kijfhoek geplaatst heuvelsein | LightSignal |
MVB_SEIN | RS 223= MiddenVoetsBrug Sein, toont alleen rood en wit. | LightSignal |
Technical | Technisch sein. Dit betreft een lichtsein in combinatie met een bord met een zwarte driehoek (RS 215a, RS 220, RS 220a, RS 221, RS 221a, RS 222) | LightSignal | Add Sign with black triangle to signal frame |
DistantSignal | RS217= Voorsein | LightSignal | Add Sign with black background and white V to signal frame |
AntiIcing | RS 370 | LightSignal | |
AntiIcingAdvisorySpeed | RS 371 acti-icing bord/sein met snelheidsadvies | LightSignal  |  |
AntiIcingCurrentSpeed | RS 372 | LightSignal  | |
AntiIcingBrake | RS 374 | LightSignal | |
LanternStop | RS243= Afsluitlantaarn stop: Stoppen voor het sein indien het sein op een beweegbare brug is geplaatst, stoppen voor de brug. Dit seintype kan ook worden gebruikt bij een stootjuk | Sign |
MarshallingPermission | RS 268a/b en RS 269a/b= Indicatie van toestemming om spoorvoertuigen naar of over de heuvel te duwen. | Sign | |

## Signal position
**Lichtseinplaatsing (hoog, laag, verhoogd). De lijst van opties is voorgedefinieerd.**
IMSpoor | Definition (NL) | EULYNX | Details
--- |--- | --- | ---
Unknown | Onbekend | | 
NA | Niet van toepassing | |
Elevated | Verhoogde plaatsing. Voor montage op portalen perronoverkappingen tunnelwanden enz. |  |
High | Hoog geplaatst sein | |
Low | Laag geplaatst sein |  |

## ATPType[]

IMSpoor | Definition (NL) | EULYNX | Details
--- | --- | --- | ---
Unknown | Onbekend | | 
ATBEG_ATBVV | ATB-EG (ATBVV) | |
ATBNG | ATB-NG | |
ETCS_L1_L2_L3 | ETCS L1, ETCS L2, ETCS L3 | |
PZB | PZB ("Indusi") | |
Memor | Memor ("Krokodillen") | |

## Has Shunting Indicator
**Indicatie voor rangeren.**

## Has Spreader Lens
**Indicatie voor een spreidlens.**

## Has Danger Sign
**Indicatie of het lichtsein een gevaar-onderbord heeft.**

If true:<br/>
Add Sign object on Signal Frame to Support structure

## Is out of service
**Tijdelijke buitendienststelling.**

## Has Arrow Marker
**Indicatie of er een pijlbord aanwezig is.**

## Has White Lamp
**RS 216: Door een bedieningshandeling uitgeschakeld sein. Het sein mag worden voorbijgereden na verkregen toestemming tot rangeren.**
> ![](https://www.dutchrail.eu/images/nl/seinenboek/216.png)

## Has Direction Indicator
**Geeft aan dat een richtingaanwijzer, beter bekend als de Koeienkop RS252, aanwezig is.**
> ![](https://www.dutchrail.eu/images/nl/seinenboek/252.png)

## Is Dimmable
**Een indicatie dat de lamp van het lichtsein dimbaar is.**
hasLightIntensity
LightIntensityTypes.switchable

## Has Hardware Input
**Een indicatie of het sein doormiddel van een hardware input in stand stop te brengen is.**

## Illuminated Sign[]
**(List) Type voor een lichtbak bij een sein. In een lichtbak staat een tekst.**

## Reflector Post[]
**(List) Aanduiding van de nadering van een lichtsein of een stopplaatsmarkering nr. 227a of nr. 227b'.**
> ![](https://www.dutchrail.eu/images/nl/seinenboek/251.png)

## Stop Connection
**Stop-Door configuratie**

## Route Timer[]
**(List) Routetimer** 

## Gantry ref
**Een PUIC referentie naar het seinportaal waarop het lichtsein is gemonteerd.**

## Roll on Block Demarcation ref
**Een PUIC verwijzing naar de afrijdlas behorende bij het lichtsein.**

## Tunnel tube ref
**Een PUIC relatie naar een tunnelbuis waarvan dit lichtsein de toegang geeft.**

## Backup signal ref
**Een PUIC verwijzing naar lichtsein tbv een lampkoppeling. Bij een defect neemt het andere lichtsein het seinbeeld over.**

## Stop marker board ref
**Een PUIC verwijzing naar Stopmarkeerbord.**

## Flood barrier ref
**Een PUIC verwijzing naar de waterkering die wordt afgedekt door het lichtsein.**

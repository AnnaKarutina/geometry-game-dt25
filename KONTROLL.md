# CI kontrollimine

## Eesmärk

Kontrollida GitHub Actionsi automaatse kontrollimise toimimist ning selgitada välja, milliseid programmis esinevaid vigu suudab CI tuvastada.

## Katsete tulemused

| Katse | Oodatav tulemus | Tegelik tulemus (näidis) | Selgitus |
|---|---|---|---|
| Korrektne programm | CI õnestub | Success | Programm ja automaattestid töötavad korrektselt. |
| Süntaksiviga | CI ebaõnnestub | Failure | Python ei suuda vigase süntaksiga koodi käivitada. |
| Käitusaegne viga | CI ebaõnnestub | Failure | Programmi testimise käigus tekib erind, näiteks nulliga jagamine. |
| Loogikaviga | CI ebaõnnestub, kui test kontrollib vigast loogikat | Failure / Success | Programm töötab, kuid annab vale tulemuse. Viga tuvastatakse ainult vastava testi olemasolul. |

## Järeldus

GitHub Actions võimaldab automaatselt kontrollida programmi korrektsust pärast muudatuste saatmist kaugrepositooriumisse.

CI suudab tuvastada süntaksivigu ja testimise käigus ilmnevaid käitusaegseid vigu. Loogikavigade tuvastamine sõltub aga automaattestide olemasolust ja kvaliteedist.

CI edukas läbimine ei tähenda tingimata, et programm on vigadeta.
# CI kontrollimine

| Katse | Oodatav tulemus | Tegelik tulemus | Selgitus |
|-------|-----------------|-----------------|----------|
| Korrektne programm | Programm töötab ilma vigadeta.| Programm käivitub edukalt ja annab õige tulemuse.| Programm on õigesti kirjutatud ja töötab nii, nagu peab.|
| Süntaksiviga | Programm ei tohiks käivituda.| CI tuvastab vea ja annab veateate.| Koodis on kirjutamisreeglite rikkumine, näiteks puuduv sulg või koolon.|
| Käitusaegne viga | Programm peaks töötamise ajal veast teada andma.| Programm käivitub, kuid töö katkeb vea tõttu.| Viga tekib programmi töötamise ajal, näiteks jagamisel nulliga.|
| Loogikaviga | Programm peaks andma õige tulemuse.| Programm töötab, kuid annab vale tulemuse.| Koodis on loogikaviga, mistõttu programm ei tee seda, mida sooviti.|

## Järeldused

1. Milliseid vigu suudab meie CI tuvastada?
CI suudab tuvastada süntaksivigu, kompileerimisvigu ja neid vigu, mille jaoks on loodud automaatsed testid.
2. Milliseid vigu meie CI veel ei tuvasta?
CI ei pruugi tuvastada kõiki loogikavigu ega olukordi, mida testidega pole kontrollitud. Samuti ei pruugi see märgata kõiki programmi kasutamisel tekkivaid probleeme.
3. Miks on vaja üksusteste?
Üksusteste on vaja selleks, et kontrollida programmi väiksemaid osi eraldi ja veenduda, et need töötavad õigesti. Need aitavad vigu varakult leida ning muudavad programmi parandamise ja arendamise lihtsamaks.
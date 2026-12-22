# Sodelovanje pri receptu

## Zadeve

- Najprej preverimo, ali za nalogo že obstaja zadeva (issue). Vzdrževalec zadevo po dogovoru dodeli enemu izvajalcu. Za mnenje osebo omenimo z `@`.
- Dogovor o izvedbi zapišemo v zadevo. Zadeve za isto izdajo dodelimo skupnemu mejniku.

## Fork, veja in PR

- Za vsako samostojno nalogo ustvarimo delovno vejo iz posodobljenega `main` skupnega repozitorija. Objavimo jo v svojem forku; lastnik jo objavi v skupnem repozitoriju.
- En PR obravnava eno nalogo. Če jo v celoti reši, v opis dodamo `Closes` in številko zadeve. Pregledovalca izberemo pri **Reviewers**.
- PR, ki še ni pripravljen za združitev, lahko odpremo kot osnutek (**Draft**). Pri odvisnem PR-ju v opisu navedemo, od katerega PR-ja je odvisen.

## Pregled in združitev

- Popravke in uskladitve z `main` objavimo na isti delovni veji. Po vsebinski spremembi znova zahtevamo pregled.
- PR odobri in združi drug sodelavec z možnostjo **Create a merge commit**. GitHub na `main` zahteva odobren PR; zgodovine skupne veje ne prepisujemo.
- Gesla, žetoni in osebni podatki ne sodijo v repozitorij.

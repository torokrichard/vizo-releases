# Vizo: apartamente, case, terenuri și chirii, toate într-un loc

Vizo adună anunțurile imobiliare de pe mai multe site-uri din România, pentru orice județ. Același apartament apare o singură dată, chiar dacă e pus pe trei site-uri, iar la fiecare vezi dacă prețul cerut e bun față de altele la fel.

**Site: [vizo-romania.vercel.app](https://vizo-romania.vercel.app/)**

## Cum îl instalezi

Cel mai simplu e din **[Microsoft Store](https://apps.microsoft.com/detail/9PFQTXCMLBLK?hl=ro-RO&gl=RO)**: apeși pe Instalează și atât.

Aici, pe GitHub, sunt doar versiunile pentru Windows gata făcute. Codul nu e public. Dacă vrei varianta de aici:

1. Deschide [`releases`](releases), apoi dosarul cu cea mai nouă dată, și descarcă `Vizo-<versiune>.zip`.
2. Dezarhivează și pornește `Vizo\Vizo.exe`. Windows poate arăta „Windows a protejat PC-ul”, fiindcă fișierul descărcat de aici nu are semnătura unui editor cunoscut. Alegi **Mai multe informații**, apoi **Rulează oricum**. Varianta din Microsoft Store nu are pasul ăsta.
3. Alegi județul, ce cauți și până la ce preț. Primele anunțuri apar repede, iar restul vin pe rând.

## Bine de știut

- Fără Vizo Plus vezi primele 3 anunțuri la fiecare căutare și câte mai sunt. Cu Vizo Plus le vezi pe toate. Prețurile sunt pe [site](https://vizo-romania.vercel.app/#preturi).
- Prețurile sunt cele **cerute** în anunțuri, nu cele de la notar. „Prețul bun” e o estimare față de anunțuri asemănătoare și poate greși.
- Anunțurile, notițele și setările tale stau pe calculatorul tău, în `%LOCALAPPDATA%\Vizo\date`. Ce se trimite și când scrie în [politica de confidențialitate](https://vizo-romania.vercel.app/confidentialitate).
- Întrebări: vizo.romania@gmail.com

## Actualizări

Varianta de aici se actualizează singură. Vizo citește `manifest.json` din acest loc și instalează o versiune nouă doar dacă e semnată (Ed25519), are exact amprentele sha256 din manifest și e mai nouă decât cea instalată. Se aplică la următoarea pornire, iar versiunea veche rămâne pentru întoarcere.

Cheia publică, pentru cine vrea să verifice manual:

```
mtiRBPdA3e8qOOjf8I7fnp///JYpSbA0AZitTPgzmVA=
```

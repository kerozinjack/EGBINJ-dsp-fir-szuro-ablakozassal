# DSP – FIR szűrőtervezés ablakozással

A Pannon Egyetem mérnökinformatikus BSc képzésének Digitális jelfeldolgozás tantárgyához készült második MATLAB-projektfeladat.

## A projekt célja

- Aluláteresztő és felüláteresztő FIR szűrők tervezése.
- Téglalap- és Hamming-ablakozás.
- Frekvenciaválasz kiszámítása DTFT alapján, mátrixszorzással.
- Tesztjel szűrése konvolúcióval.
- Kauzális szűrő késleltetésének bemutatása.

## Fájlok

| Fájl | Feladat |
|---|---|
| fir_ablak.m | FIR szűrők tervezése |
| freqvalasz.m | Komplex frekvenciaválasz kiszámítása |
| teszt_fir.m | Az öt kötelező teszteset ellenőrzése |
| szures_demo.m | Jelszűrés és a három ábra előállítása |
| matkonv_idx.m | Konvolúció időindexek kezelésével |
| matkonv.m | Konvolúció mátrixszorzással |
| konvmatrix.m | Konvolúciós mátrix előállítása |
| jegyzokonyv.pdf | A projekt jegyzőkönyve |

## Futtatás

A tesztek futtatása:

```matlab
teszt_fir
```

A szűrés és az ábrák megjelenítése:

```matlab
szures_demo
```

## Eredmények

- A téglalapablak keskenyebb átmeneti sávot biztosít.
- A Hamming-ablak jobban elnyomja a zárótartománybeli frekvenciákat.
- A 31 elemű kauzális szűrő késleltetése 15 minta.
- A kauzális kimenet alakja változatlan, csak időben eltolódik a nem kauzális kimenethez képest.

## Fejlesztői környezet

- MATLAB R2026b
- Signal Processing Toolbox nélkül
- Git / GitHub

## Kapcsolódó projekt

[Konvolúció mátrixszorzással](https://github.com/kerozinjack/EGBINJ-dsp-konvolucio-matrixszorzassal)

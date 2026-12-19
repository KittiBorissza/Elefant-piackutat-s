# Elefánt Piackép

[Piackép megnyitása](https://kittiborissza.github.io/Elefant-piackutat-s/dist/) · [Adatimport](scripts/import_snapshot.py) · [Utolsó import adatai](dist/snapshot-meta.json)

Mennyibe kerül egy hasonló fogás más veszprémi éttermekben? A Piacképet az Elefánt étterem kínálatának és árazásának összehasonlításához készítettem. Az **Éttermek** nézetből indulva az **Ételek** és **Árak** nézetben lehet szűkíteni az összehasonlítást.

Az árak a megfigyelés időpontját tükrözik. Összehasonlítás előtt ellenőrizd a dátumot, az adagméretet és azt, hogy az ár tartalmazza-e a köretet.


## Rövid esettanulmány

- **Kiindulás:** A környék éttermi árait és kínálatát nehéz közvetlenül összehasonlítani, ha az információ különböző étlapokban és táblázatokban található.
- **Megoldás:** Szűrhető piackutatási felületet készítettem az éttermek, fogások és árak áttekintésére, XLSX-importtal és dátumozott adatkivonattal.
- **Miért így?** A döntés előtt összehasonlíthatóvá válnak a megfigyelések, miközben az eltérő adagméretet, köreteket és adatdátumot továbbra is figyelembe kell venni.

## Adatok frissítése

Az oldal a [dist](dist/) könyvtárba mentett pillanatképet olvassa. A Google-táblázat módosításai új import után jelennek meg. A frissítéshez exportáld a táblázatot XLSX formátumban, majd a repó gyökeréből futtasd az alábbiakat.

```sh
python3 -m pip install openpyxl
python3 scripts/import_snapshot.py export.xlsx
git diff --stat -- dist
python3 -m http.server 8000 --bind 127.0.0.1 --directory dist
```

Csak előnézethez elég az utolsó parancs. A [helyi felületen](http://127.0.0.1:8000/) ellenőrizz néhány árat a forrásfájl alapján. Importhiba esetén előbb a táblázat szerkezetét javítsd.

**Adatkezelés.** Ez a repó és a Pages-oldal nyilvános. Az eredeti munkafüzetet, privát megjegyzéseket és hozzáférési adatokat tartsd a repón kívül. A publikált adatfájlok közvetlenül is letölthetők.

---

Kutatás és megvalósítás · [Kitti Borissza](https://kitti.borissza.com/)

# Medailonky Pogo & Yakul — soubory pro 3D tisk

Reliéfní medailonky (⌀ 58 mm, výška 7 mm) se jménem zvířete. Připraveno k tisku
na běžné FDM tiskárně (Prusa, Bambu Lab, Ender…) — stačí otevřít soubor ve
slicezu a tisknout, žádné úpravy nejsou potřeba.

## Co vytisknout

Pro každé zvíře jsou dvě varianty — vyber jednu:

| Soubor | Popis |
|---|---|
| `pogo_placka` / `yakul_placka` | plná placka s rovnou zadní stranou |
| `pogo_magnet` / `yakul_magnet` | zezadu kapsa na neodymový magnet ⌀ 20 × 2 mm |

Formáty: `3mf/` (doporučeno — menší soubor, správné jednotky) nebo `stl/`
(stejná geometrie, univerzální). Oba fungují ve všech slicerech.

## Nastavení tisku

- **Materiál:** PLA (jakákoli barva)
- **Výška vrstvy:** 0,12–0,16 mm (jemnější reliéf); 0,2 mm také funguje
- **Perimetry:** 2–3, **výplň:** 15 %
- **Podpěry:** žádné
- **Orientace:** rovnou zadní stranou na podložku (soubory už tak jsou položené)

U magnetové verze je kapsa na spodní straně — strop kapsy se tiskne jako
most (bridge), běžný slicer to zvládne bez podpěr. Magnet ⌀ 20 × 2 mm se po
tisku vlepí (kapka vteřinového lepidla), sedí zarovno se zadní stranou.

## Obsah repozitáře

```
3mf/       finální modely k tisku (doporučený formát)
stl/       stejné modely jako STL
preview/   náhledy reliéfu
original/  původní verze (se srdíčky u jména) + zdrojové obrázky
```

## Náhledy

| Pogo | Yakul |
|---|---|
| ![Pogo](preview/pogo.png) | ![Yakul](preview/yakul.png) |

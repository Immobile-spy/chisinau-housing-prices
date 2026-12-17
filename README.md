# Chisinau Housing Asking Prices by Sector (immobile spy)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25328851.svg)](https://doi.org/10.5281/zenodo.25328851)

Cite this dataset: immobile spy (2026). *Chisinau Housing Asking Prices by Sector* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25328851

## What this is

Aggregated asking-price statistics for housing in Chișinău, Moldova: apartments and houses, for sale and for rent, by sector and by snapshot date. The figures are medians, percentiles and listing counts. The dataset contains no individual listings, listing URLs, addresses or listing texts.

Source: aggregated from public listings of Chisinau real-estate agencies, as published on https://immobile-spy.online.

## How it was measured

- **Asking prices, not transaction prices.** All prices are the prices advertised in real-estate agency listings, in euro (EUR). They are not registered sale or rental transaction prices, which are not public in Moldova. Final agreed prices are usually lower than asking prices.
- **Snapshots.** Listings are collected in snapshots. Every snapshot date published by the source is included: 2026-11-26, 2026-12-01 and 2026-12-08. The snapshots are assigned to dates as on the source.
- **Filters**, the same as on the source's price pages:
  - listings of homes under construction are excluded;
  - closed listings are excluded;
  - placeholder or implausible prices are excluded (sale price below €5,000 or below €50/m²; rent below €50 or above €20,000 a month, or above €100/m²);
  - the same property advertised more than once, or by more than one agency, is counted once.
- **Median.** The middle value: half of the listings are below it, half above. Price per m² of a listing is its price divided by its area. Percentiles use linear interpolation (PERCENTILE.INC).
- **Small groups.** Groups with fewer than 5 listings are suppressed: `listing_count` is kept, the medians and percentiles are left empty and `suppressed` is `true`.

## Files

| File | Content |
| --- | --- |
| `chisinau_housing_asking_prices_by_sector.csv` | One row per snapshot date × deal type × property type × market segment × area (city total, all areas, each sector). |
| `chisinau_housing_asking_prices_summary.csv` | City and all-area totals only. |
| `LICENSE` | CC BY 4.0. |
| `CITATION.cff`, `.zenodo.json`, `dataset-metadata.json` | Citation and platform metadata. |

## Column dictionary

Both CSV files:

| Column | Description |
| --- | --- |
| `snapshot_date` | Date of the snapshot (YYYY-MM-DD). |
| `deal_type` | `sale` or `rent`. |
| `property_type` | `apartment` or `house`. |
| `market_segment` | `all`; for apartments also `new_build` (new buildings) and `resale` (secondary market), from the "housing stock" characteristic of the listing. Listings without this characteristic are only in `all`. |
| `area_level` | `city` (Chișinău without suburbs), `all` (city and suburbs) or `sector`. |
| `listing_count` | Number of unique listings (properties) in the group after the filters. |
| `suppressed` | `true` if the group has fewer than 5 listings; medians and percentiles are then empty. |
| `median_price_eur` | Median asking price in EUR: total price for sale, monthly rent for rent. |
| `p25_price_eur` | 25th percentile of the asking price (sale) or monthly rent (rent), EUR. |
| `p75_price_eur` | 75th percentile of the asking price (sale) or monthly rent (rent), EUR. |
| `median_price_per_m2_eur` | Median asking price per m² in EUR (sale only). |
| `median_monthly_rent_eur` | Median monthly asking rent in EUR (rent only). |

Only in `chisinau_housing_asking_prices_by_sector.csv`:

| Column | Description |
| --- | --- |
| `sector` | Sector code: `centru`, `buiucani`, `riscani`, `telecentru`, `botanica`, `ciocana`, `posta_veche`, `sculeni`, `suburbs`; or `city` / `all` for totals. |
| `sector_name_en`, `sector_name_ru`, `sector_name_ro` | Sector name in English, Russian and Romanian. |

Localities outside the eight city sectors are grouped as `suburbs`. The city totals are the headline figures of the apartment price pages; for houses, the source's headline covers all areas (city and suburbs).

## Update cadence

Monthly. Each update adds the latest snapshot of the month.

## Source tables

- Russian: https://immobile-spy.online/ceny-na-kvartiry
- Romanian: https://immobile-spy.online/ro/preturi-apartamente

## License

CC BY 4.0. Attribute as "immobile spy" (https://immobile-spy.online).

---

## Română

Statistici agregate ale prețurilor cerute pentru locuințele din Chișinău: apartamente și case, vânzare și chirie, pe sectoare și pe date ale măsurărilor. Sursă: agregat din anunțurile publice ale agențiilor imobiliare din Chișinău, așa cum sunt publicate pe https://immobile-spy.online. Prețurile sunt cele cerute în anunțurile agențiilor imobiliare, nu prețuri de tranzacție. Aceeași proprietate este numărată o singură dată; anunțurile de locuințe în construcție, cele închise și prețurile neplauzibile sunt excluse. Grupurile cu mai puțin de 5 anunțuri sunt ascunse. Setul nu conține anunțuri individuale. Actualizare: lunar. Tabelele sursă: https://immobile-spy.online/ro/preturi-apartamente (în rusă: https://immobile-spy.online/ceny-na-kvartiry). Licență: CC BY 4.0, atribuire „immobile spy”.

## Русский

Агрегированная статистика запрашиваемых цен на жильё в Кишинёве: квартиры и дома, продажа и аренда, по секторам и датам замеров. Источник: агрегировано из публичных объявлений кишинёвских агентств недвижимости, опубликованных на https://immobile-spy.online. Это цены предложения из объявлений агентств недвижимости, а не цены сделок. Один и тот же объект считается один раз; строящееся жильё, закрытые объявления и неправдоподобные цены исключены. Группы меньше 5 объявлений скрыты. Отдельных объявлений в наборе нет. Обновление: ежемесячно. Исходные таблицы: https://immobile-spy.online/ceny-na-kvartiry (на румынском: https://immobile-spy.online/ro/preturi-apartamente). Лицензия: CC BY 4.0, указание авторства «immobile spy».

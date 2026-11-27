# Adana Yol Güvenliği Kusur Haritası

**Canlı harita:** https://darkeaglehome.github.io/adana-yol-guvenligi-haritasi/

## Türkçe — Kısa Özet

Adana ilindeki karayolu ağının OpenStreetMap verisi ve SRTM tabanlı sayısal yükseklik
modeli (DEM, ~30 m) üzerinden taranmasıyla üretilen **interaktif yol güvenliği kusur
haritası**. Çalışma kapsamında 59.972 kusur noktası yedi türde sınıflandırıldı: keskin
viraj, dar kesit/şişe boyun, dar açılı kör kavşak, çıkmaz sokak, dönüş cebi, kritik
boyuna eğim ve eğim kırılması. Her nokta, yol sınıfına göre yasal hız limiti ile geometrik
güvenli hız arasındaki farkı temel alan 0-100 arası bir **Yol Güvenliği Endeksi (YGE)**
ile derecelendirildi (≥75 kritik kara nokta, 55-74 yüksek, 35-54 orta, <35 düşük risk).
Harita Esri altlıkları üzerinde çalışır; kusur türü, risk derecesi ve ilçe bazında
filtrelenebilir, noktalar tıklanarak koordinat ve risk detayları görüntülenebilir.

Tüm veri tarayıcıda gömülü olarak taşınır — sunucu veya veritabanı gerekmez, tek bir
HTML dosyası GitHub Pages üzerinde yayınlanır.

## English — Short Summary

An **interactive road-safety defect map** for the Adana province road network, built by
screening OpenStreetMap road geometry together with a SRTM-based digital elevation model
(~30 m). 59,972 defect locations were classified into seven categories: sharp curves,
narrow sections/bottlenecks, acute-angle blind junctions, dead ends, turning pockets,
critical longitudinal grades and grade breaks. Each location is graded with a 0-100
**Road Safety Index (YGE)** derived from the gap between the legal speed limit for its
road class and the geometrically safe speed (≥75 critical black spot, 55-74 high,
35-54 medium, <35 low risk).

The map runs on Esri basemaps (World Imagery / Street / Topo / NatGeo / Hillshade) and can
be filtered by defect type, risk level and district; clicking a point shows its
coordinates and risk attributes. All data is embedded in the page, so the whole
application is a single static HTML file served from GitHub Pages — no backend required.

## Kapsam / Scope

| | |
|---|---|
| İl / Province | Adana (15 ilçe / 15 districts) |
| Kusur noktası / defect points | 59.972 |
| Kusur türü / defect types | 7 |
| Risk derecesi / risk levels | 4 (kritik / yüksek / orta / düşük) |
| Koordinat sistemi / CRS | WGS84 (EPSG:4326), analiz WGS84 / UTM 36N (EPSG:32636) |
| Altlık / basemap | Esri ArcGIS Online servisleri |
| Harita motoru / map engine | Leaflet 1.9.4 (canvas render) |

## Dosyalar / Files

- `index.html` — tüm veriyi gömülü taşıyan interaktif harita / self-contained interactive map
- `Adana_OSM_Ilce_Ozeti.csv` — ilçe bazında kusur ve risk özeti / per-district summary

## Yöntem / Method

1. OSM yol segmentlerinin (motorway → residential) çıkarılması ve temizlenmesi.
2. Her segment için eğrilik yarıçapı, genişlik, kavşak açısı, çıkmaz uç ve dönüş cebi
   testleri.
3. DEM üzerinden boyuna eğim ve eğim kırılması hesabı.
4. 30 m kümeleme, yasal hız (Karayolları Trafik Yön. Md. 100) ve geometrik güvenli hız
   karşılaştırmasıyla risk skoru (YGE 0-100).

## Veri Kaynakları / Data Sources

- OpenStreetMap katkıda bulunanlar (ODbL)
- AWS Terrarium / SRTM ~30 m DEM
- Esri World Imagery, World Street Map, World Topo Map, NatGeo, Hillshade (altlık)

> Bu harita bir tarama/analiz çıktısıdır; resmî bir kara nokta tespiti veya trafik
> güvenliği kararı yerine geçmez. /
> This map is a screening/analysis output and does not replace an official black-spot
> determination or road-safety decision.

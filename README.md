# IMEI scanner

Web app that reads all 20 IMEI numbers from a phone carton label at once, from the large 2D code (PDF417) on the label: live camera or photo.

App: https://alhussienitradingco-design.github.io/imei-scanner/

- **Kamara toos ah**: kamarada u jeedi sticker-ka; marka 20-ka IMEI la helo, kartoonka si toos ah ayaa loo kaydiyaa.
- **Sawir qaad / Sawirro ka soo dooro**: sawirro ka akhri.
- IMEI kasta waa la hubiyaa (Luhn), kuwa laba jeer ah waa la calaamadiyaa.
- Koobi ama CSV (Excel) u dhoofi. Liiska waxaa lagu kaydiyaa browser-ka taleefanka.

Barcode reading: [@zxing/library](https://github.com/zxing-js/library) 0.21.3, loaded from unpkg.

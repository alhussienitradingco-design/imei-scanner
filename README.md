# IMEI scanner

Web app that reads all 20 IMEI numbers from a phone carton label at once, from the large 2D code (PDF417) on the label: live camera or photo.

App: https://alhussienitradingco-design.github.io/imei-scanner/

- **Kamara toos ah**: kamarada u jeedi sticker-ka; marka 20-ka IMEI la helo, kartoonka si toos ah ayaa loo kaydiyaa.
- **Sawir qaad / Sawirro ka soo dooro**: sawirro ka akhri.
- IMEI kasta waa la hubiyaa (Luhn), kuwa laba jeer ah waa la calaamadiyaa.
- Koobi ama CSV (Excel) u dhoofi. Liiska waxaa lagu kaydiyaa browser-ka taleefanka.

Barcode reading, best engine first:
1. the phone's built-in `BarcodeDetector` (Android Chrome),
2. [zxing-cpp](https://github.com/zxing-cpp/zxing-cpp) via [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 2.2.4 (MIT), vendored here as `zxing-reader.js` + `zxing_reader.wasm`,
3. [@zxing/library](https://github.com/zxing-js/library) 0.21.3 (Apache-2.0), loaded from unpkg.

A photo is read whole, then straightened at small angles, then in overlapping enlarged tiles; when a 2D code is seen but not read, that spot is re-read close up.

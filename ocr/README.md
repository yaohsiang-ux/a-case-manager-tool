# 本機文字辨識檔

「照專共訪」截圖辨識用，全部在使用者自己的瀏覽器裡執行，截圖不會上傳。第一次辨識時才下載（約 6 MB，手機只會下載其中一個 core 檔），之後由 sw.js 快取，離線可用。

| 檔案 | 來源 | 授權 |
|---|---|---|
| tesseract.min.js、worker.min.js | npm `tesseract.js` 6.0.1 | Apache-2.0（見 LICENSE-tesseract.js.md） |
| tesseract-core-simd-lstm.wasm.js、tesseract-core-lstm.wasm.js | npm `tesseract.js-core` 6.1.2 | Apache-2.0 |
| chi_tra.traineddata.gz | npm `@tesseract.js-data/chi_tra` 1.0.0（4.0.0_best_int，源自 tesseract-ocr/tessdata） | Apache-2.0 |

# 方法 · Methods

本版依館方 IIIF 順序編號，涵蓋 5 冊、761 幅。每幅記來源畫布、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。分開正文、氏族章名、目錄、日期小註與書寫異文；每幅先核正反面墨色、方向與相鄰頁位置，再定正文。兩列小字依所對主欄順序轉錄。

本機 NDL 古籍 OCR 針對 761 幅提出候選，其中 751 幅產生候選收據。10 幅封底或襯紙未產生 OCR 候選，但原圖仍逐幅檢視。透墨、框註、側訓及花押依圖判讀。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 761 canvases were inspected against the source images with AI assistance. Local NDL OCR generated candidate receipts for 751 of the 761 images. Ten rear covers or endpaper images produced no OCR candidate and were inspected visually. Main text, indices, headings, dates and marginal references are distinguished. Pale mirrored writing was checked against adjacent leaves before treating a surface as blank. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00005183) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00005183/manifest.json)

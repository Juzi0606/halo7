Halo7° 發布用靜態站（僅本地）
========================
不要上傳、不要建倉庫——託管由用戶自行決定。

本機預覽：
  cd /workspace/halo7/halo7-release
  python3 -m http.server 8877 --bind 127.0.0.1
打開 http://127.0.0.1:8877/

頁面相對路徑：
  /                 作品檔案 Archive
  /gallery/         作品圖覽 Project Index
  /about/           關於 About
  /contact/         聯絡 Contact
  /cases/<id>/      六個案例

相對路徑可用於 GitHub Pages 項目站子路徑。
未包含：驗收工具條、本機路徑欄位、內部備註、_archive、images/ 原圖庫、未核實署名展示。

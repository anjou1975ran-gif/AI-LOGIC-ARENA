# V0.1 圖片素材上傳與驗證指引

## 上傳狀態

GitHub Repository 已建立為 PUBLIC。第一批十張圖卡、兩張 CG 教材圖及一張 AI LOGIC ARENA 主視覺均已出現在 `main` 分支的預定目錄。

本文件不再是待上傳清單，而是上傳後驗證指引。

## 已上傳目錄

1. `01_CARDS/LOGIC_CARDS_01_10/`：十張圖卡。
2. `03_CG_EDUCATION/`：兩張 CG 教材圖。
3. `06_BRAND/`：一張專案主視覺。

## 尚待完成的驗證

1. 從 GitHub 公開下載每個原始圖片檔。
2. 對下載後的實際位元組計算 SHA-256。
3. 與 `SHA256SUMS.txt` 對照。
4. 若任何檔案不一致，先查明是否曾轉檔、壓縮或替換；不得直接把舊雜湊標成通過。
5. 完成十張卡、兩張 CG 圖及主視覺的人類視覺抽查。
6. 驗證完成後，更新 `PUBLICATION_STATUS.md`，逐項記錄結果。

## 狀態用語

- `PRESENT`：GitHub Tree 中存在該路徑。
- `DOWNLOAD_VERIFIED`：公開下載成功。
- `SHA256_VERIFIED`：下載後重新計算的雜湊與清單一致。
- `VISUAL_REVIEWED`：人類已檢查圖片內容、文字與清晰度。

不得把以上四種狀態混為一談。

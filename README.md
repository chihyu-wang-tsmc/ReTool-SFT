# ReTool-SFT

Hugging Face 資料集 [JoeYing/ReTool-SFT](https://huggingface.co/datasets/JoeYing/ReTool-SFT) 的完整複本。整份 5.1 MB，一個 repo 放得下，沒有分 part。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 用程式工具解題的示範 |
| 訓練步驟 | 文字 SFT |
| 規模 | 2,000 筆 |
| 用到的訓練框架 | verl-recipe 的 ReTool |
| 授權 | Apache-2.0 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `ReTool-SFT/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[JoeYing/ReTool-SFT](https://huggingface.co/datasets/JoeYing/ReTool-SFT)，revision `74943ce52f389f16926702302fcff6255875cbb2`，2026-12-18 下載，收錄 2 個檔案、5,094,500 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`ReTool-SFT/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 1,283 | ReTool-SFT |
| `train_2000.parquet` | 5,093,217 | ReTool-SFT |

另外有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 還原

下載後 `ReTool-SFT/` 就是原本的資料集，可以直接讀：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/ReTool-SFT.git
cd ReTool-SFT
sha256sum -c SHA256SUMS
```

合併後的 `ReTool-SFT/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./ReTool-SFT")` 讀，或直接讀裡面的檔案。

---
title: "《興大歷史學報》撰稿格式"
date: "2026-12-22"
bibliography: ref.bib
csl: nchu-history.csl
nocite: |
  @*
---

# 《興大歷史學報》格式測試

以下測試中文／西文專著、期刊論文、篇章、學位論文與報紙註釋。

陳弱水的專著可見 [@chen2020, 45]；同書再引可簡化為 [@chen2020, 46]。王立平的期刊論文例：[@wang2022, 57-76]。篇章例：[@lin2018, 91-92]。學位論文例：[@li2019, 12]。

Western monograph example: [@powell1985, p. 10]. Journal article example: [@watters1998, pp. 134-150]. Edited collection example: [@shapiro1992, pp. 49-66]. Newspaper example: [@times1915, p. 15].

## 參考文獻

::: {#refs}
:::

# 《興大歷史學報》BibTeX 建立與維護說明

本文說明同資料夾中的 [nchu-history.csl](./nchu-history.csl)、[ref.bib](./ref.bib) 與 [index.md](./index.md)。新增或修改文獻時，應先確認資料來源，再選用最接近的 BibTeX 類型；最後以 Pandoc／Quarto 渲染並核對註釋與書目。

## 1. 基本規則

每筆資料需要唯一且穩定的 citation key，例如 `chen2020`。正文以 `[@citation-key]` 引用；引用特定頁碼時使用 `[@citation-key, 45]`，西文可依稿約或實際輸出使用 `[@powell1985, p. 10]`。

| 欄位 | 用途 | Pandoc／CSL 對應 |
|---|---|---|
| `author` | 作者；機構作者用雙層大括號 | `author` |
| `editor` | 編者或主編 | `editor` |
| `title`、`booktitle`、`journal`／`journaltitle` | 書名、篇章所收來源、期刊或報紙名稱 | `title`、`container-title` |
| `address`／`publisher` | 出版地／出版者 | `publisher-place`／`publisher` |
| `year`、`date` | 出版或發表日期 | `issued` |
| `langid` | 中日韓文語言；例如 `zh-TW`、`ja`、`ko` | 通常轉為 CSL `language` |
| `volume`、`number` | 期刊卷、期 | `volume`、`issue` |
| `pages` | 書目頁碼範圍 | `page` |
| `url`／`urldate` | 網址／擷取日期 | `URL`／`accessed` |
| `note` | 版本、校本、典藏或稿約所需的補充說明 | `note` |

中日韓文資料通常填 `langid = {zh-TW}` 等語言欄位；西文資料一般不填 `langid`，以免目前 CSL 誤判為中日韓文分支。頁碼屬於每次引用位置，建議放在 Markdown citation 的 locator；書目頁碼範圍則填入 `pages`。

## 2. 專書

一般專書使用 `@book`：

```bibtex
@book{chen2020,
  author    = {陳弱水},
  title     = {隋唐政治史},
  address   = {臺北},
  publisher = {三民書局},
  year      = {2020},
  langid    = {zh-TW}
}
```

西文專書不填 `langid`，作者姓氏建議採 `Family, Given`：

```bibtex
@book{powell1985,
  author    = {Powell, Ronald R.},
  title     = {Basic Research Methods for Librarians},
  address   = {Greenwich, CT},
  publisher = {Ablex},
  year      = {1985}
}
```

多人作者以 `and` 分隔；機構作者使用雙層大括號，例如 `author = {{國立中興大學歷史學系}}`。古籍、影印本或不同版本應維持不同 citation key，並在 `edition`、`volume` 或 `note` 保存刊本、影印本、校本、叢書與卷頁等資訊，不要只靠一個模糊的通用標題區分。

## 3. 期刊論文與報紙

期刊論文使用 `@article`：

```bibtex
@article{wang2022,
  author       = {王立平},
  title        = {明清戰爭與地方社會},
  journaltitle = {興大歷史學報},
  volume       = {38},
  number       = {2},
  pages        = {57--176},
  year         = {2022},
  langid       = {zh-TW}
}
```

卷、期與頁碼應依期刊封面、目次或官方索引核對，不確定時不要臆測。BibTeX 常見亦使用 `journal = {...}`；Pandoc 通常可將其轉為期刊容器名稱。若同一檔案混用 `journal` 與 `journaltitle`，維護時應選定一種慣例，避免轉換結果不一致。

報紙可先嘗試使用 `@article`，並以 `journal`／`journaltitle` 註明報名、`date` 註明日期、`pages` 註明頁碼、`note` 保存版次或版別：

```bibtex
@article{times1915,
  title   = {Women War Service},
  journal = {The Times},
  address = {London},
  date    = {1915-03-23},
  pages   = {15},
  note    = {版次／版別依原件核對}
}
```

若環境支援較明確的報紙類型，先確認 Pandoc 將它轉出的 CSL 類型，再調整 CSL；不要假設所有 BibTeX 工具都支援 `@newsarticle`。

## 4. 收錄於編著／論文集的篇章

篇章使用 `@incollection`：

```bibtex
@incollection{lin2018,
  author    = {林會承},
  title     = {城市與近代臺灣社會},
  editor    = {張淑雅 and 陳正芳},
  booktitle = {臺灣社會變遷論集},
  address   = {臺北},
  publisher = {臺大出版中心},
  year      = {2018},
  pages     = {91--208},
  langid    = {zh-TW}
}
```

Pandoc 通常將 `@incollection` 轉為 CSL `chapter`。西文篇章同樣使用此類型，作者為篇章作者、`editor` 為編者。

## 5. 學位論文

學位論文可使用 `@thesis`，並將論文類型與授予機構分欄保存：

```bibtex
@thesis{li2019,
  author      = {李明華},
  title       = {清代地方社會與公共空間},
  type        = {博士論文},
  institution = {國立中興大學歷史學研究所},
  year        = {2019},
  langid      = {zh-TW}
}
```

目前 CSL 的學位論文分支會使用論文類型、機構與年代；若實際轉換後機構未出現，應先確認所用 CSL processor 將 `institution` 映射到哪個 CSL 欄位，再調整 BibTeX 或樣式。

## 6. 網路資料與未出版資料

網路資料可使用 `@online`：

```bibtex
@online{nchu-history-format,
  author  = {{國立中興大學歷史學系}},
  title   = {興大歷史學報徵稿簡約與格式},
  url     = {https://www.history.nchu.edu.tw/},
  urldate = {2026-12-22},
  langid  = {zh-TW}
}
```

`urldate` 使用 `YYYY-MM-DD`。檔案、館藏、未出版手稿或考古資料可依實際型態選用 `@unpublished`、`@report`、`@misc` 或 `@book`，並在 `note` 保存機構、全宗、卷宗、館藏號、檔名或典藏日期。正式出版的考古報告通常較適合 `@book` 或 `@report`；期刊考古報告使用 `@article`。

## 7. 維護 checklist

- citation key 唯一且穩定，不因作者或年份文字修訂而任意改寫既有引用。
- 中日韓文與西文不要混用語言判斷；西文通常不填 `langid`。
- 出版地、出版者、卷期、出版年、頁碼逐項核對來源。
- 古籍版本、影印本、校本、卷頁與現代出版項分欄保存。
- 報紙版次不要與期刊卷期混用。
- 網路資料保留實際 URL 與擷取日期。
- 新增文獻類型前，先確認 Pandoc 對該 BibTeX 類型的 CSL mapping；若目前 CSL 未支援，再補充對應樣式分支。
- 渲染後確認首次註、後續簡化、`同前註`、參考文獻及頁碼輸出。

---
title: "《臺大歷史學報》撰稿格式"
date: "2026-12-25"
bibliography: ref.bib
csl: ntu-history.csl
nocite: |
  @*
---

# 《臺大歷史學報》格式測試

以下文字測試腳註式引用、中文／西文專書與論文、報紙及網路資料。

梁庚堯的研究可見 [@liang2010nansong, 381]。後文再引此書時可簡化為 [@liang2010nansong, 382]。潘光哲討論胡適與羅爾綱的文章亦可參考 [@pan1995huashi, 76]，後續再引為 [@pan1995huashi, 77]。古籍引用須註明版本及卷頁，例如 [@liuyxiangLieNvZhuan, 12]。西文格式例：[@evans1997introducing, 50-51]，後續簡化為 [@evans1997introducing, 52]；期刊論文例：[@smith2022history, 25-48]，後續簡化為 [@smith2022history, 49]。

報紙資料：[@huazi1920]。

網路資料：[@ntuHistorySite]。

## 參考文獻引用

::: {#refs}
:::



# 《臺大歷史學報》BibTeX 建立與維護說明

本文說明同資料夾中的 [ntu-history.csl](./ntu-history.csl)、[ref.bib](./ref.bib) 與 [index.md](./index.md)。寫法參考 [new-history/index.md](../new-history/index.md)，但不變更該檔案。

## 1. 基本規則

每筆資料需要唯一的 citation key，例如 `liang2010nansong`。正文以 `[@citation-key]` 引用；引用特定頁碼時使用 `[@citation-key, 381]` 或 `[@citation-key, pp. 50-51]`。

| 欄位 | 用途 | Pandoc／CSL 對應 |
|---|---|---|
| `author` | 作者；機構作者用雙層大括號 | `author` |
| `editor` | 編者 | `editor` |
| `translator` | 譯者；目前樣式是否完整支援需視 CSL 實際分支而定 | `translator` |
| `title` | 書名、篇名或題名 | `title` |
| `shorttitle` | 後續簡化引用可使用的簡稱／簡短篇名 | `title-short` |
| `address`／`publisher` | 出版地／出版者 | `publisher-place`／`publisher` |
| `year`、`date` | 出版日期 | `issued` |
| `langid` | 中日韓文等語言；Pandoc 通常轉為 CSL `language` | `language` |
| `journal`／`journaltitle` | 期刊或報紙名稱 | `container-title` |
| `volume` | 卷數 | `volume` |
| `number` | 期數 | `issue` |
| `pages` | 頁碼範圍 | `page` |
| `url`／`urldate` | 網址／擷取日期 | `URL`／`accessed` |
| `note` | 版本、校本、叢書或其他出版說明 | `note` |

中日韓文資料通常需填 `langid`，例如 `zh-TW`、`ja` 或 `ko`。西文資料一般不填；目前 CSL 依「是否存在 `language`」選擇中日韓文或西文分支，不應把西文資料誤填為 `langid = {en}`。

頁碼屬於每次引用位置，建議放在 Markdown citation 的 locator，例如 `[@liang2010nansong, 381]`。書目中的頁碼則放在 `pages` 或相應欄位。

## 2. 文獻史料、檔案與原典

投稿格式將檔案、原典、考古報告等列為「文獻史料」，並依時代先後排序。BibTeX 可用 `@book`、`@unpublished`、`@report` 或最接近實體的類型；若目前 CSL 尚未為該類型特別設計，應先確認 Pandoc 轉出的 CSL 類型，再調整樣式。

### 古籍／原典

古籍原典可用 `@book`，並在 `note` 保留版本、雕刊／影印、校本與卷頁等必要資訊：

```bibtex
@book{liuyxiang-lienvzhuan,
  author    = {劉向},
  title     = {列女傳},
  address   = {出版地},
  publisher = {刊本或出版者},
  year      = {出版年},
  note      = {道光 17 年振綺堂原雕，同治 13 年補刊，梁端校讎本；卷 2，頁 12},
  langid    = {zh-TW}
}
```

引用原版或影印古籍時，至少維護：

- 原作者與書名；
- 原刻／原雕／影印或重印版本；
- 補刊、校本或叢書版本；
- 現代影印／出版項；
- 卷數與頁碼。

影印版古籍可在 `note` 描述版本，必要時另用 `edition`。若資訊較複雜，避免把現代出版項與古籍版別混成一個無法辨識的字串；維護時應分欄。

### 收錄於叢書的古籍

收錄於叢書的古籍可用 `@incollection`，以 `booktitle` 表示叢書名、`volume` 表示冊數：

```bibtex
@incollection{example-jibu,
  author    = {作者},
  title     = {篇名或書名},
  booktitle = {叢書名},
  volume    = {第幾冊},
  address   = {出版地},
  publisher = {出版者},
  year      = {出版年},
  note      = {影印或據本說明},
  langid    = {zh-TW}
}
```

Pandoc 通常將 `@incollection` 轉為 CSL `chapter`。若格式與一般章節合併，需在 CSL 另加叢書古籍判斷或額外欄位。

### 考古報告、檔案與未出版資料

這些資料沒有固定的通用輸入格式。建立時先確認實際出版／典藏方式，再選最接近的 BibTeX 類型：

- 正式出版考古報告：通常用 `@book` 或 `@report`；
- 期刊考古報告：用 `@article`；
- 檔案／館藏資料：可用 `@unpublished`、`@misc` 或帶 `type` 的自訂資料，再在 `note` 註明典藏機構、全宗、卷宗、件名與日期；
- 未出版論文或手稿：用 `@unpublished`。

維護者應保留原始典藏資訊，不只依靠館藏目錄中的現代標題。

## 3. 近人論著：中日韓文專書

一般專書用 `@book`：

```bibtex
@book{liang2010nansong,
  author    = {梁庚堯},
  title     = {南宋鹽榷──食鹽產銷與政府控制},
  shorttitle = {南宋鹽榷},
  address   = {臺北},
  publisher = {臺大出版中心},
  year      = {2010},
  langid    = {zh-TW}
}
```

中日韓文專書首次引用應包含出版地、出版者與年代；後續引用可透過 `shorttitle` 簡化。CSL 中的後續引用會依作者、簡稱與 locator 輸出。

多人作者可用 `and` 分隔，例如 `author = {李明 and 王華 and 張偉}`。機構作者使用雙層大括號，例如 `author = {{國立臺灣大學歷史學系}}`。

## 4. 近人論著：中日韓文論文

期刊論文用 `@article`：

```bibtex
@article{pan1995huashi,
  author    = {潘光哲},
  title     = {胡適與羅爾綱},
  shorttitle = {胡適與羅爾綱},
  journal   = {國立臺灣大學文史哲學報},
  volume    = {42},
  number    = {期數；若投稿格式只採期數而非卷期可留空或按來源填寫},
  pages     = {76-78},
  year      = {1995},
  address   = {臺北},
  langid    = {zh-TW}
}
```

不確定期數時不要臆測，應依目錄、期刊封面或官方索引核實。期刊出版地也依來源與投稿格式需要填寫。

## 5. 西文專書與論文

西文專書一般不填 `langid`：

```bibtex
@book{evans1997introducing,
  author     = {Evans, Mary},
  title      = {Introducing Contemporary Feminist Thought},
  shorttitle = {Introducing Contemporary Feminist Thought},
  address    = {Cambridge, England},
  publisher  = {Polity Press},
  year       = {1997}
}
```

西文期刊論文：

```bibtex
@article{smith2022history,
  author     = {Smith, John},
  title      = {History and Historical Method},
  shorttitle = {History and Historical Method},
  journal    = {Journal of Historical Studies},
  volume     = {18},
  number     = {2},
  pages      = {25-48},
  year       = {2022}
}
```

西文作者姓氏建議採 BibTeX 慣例 `Family, Given`。機構作者使用雙層大括號。標題大小寫可保留原始詞彙；Pandoc／BibLaTeX 轉換後可能調整大小寫，建議最後以實際輸出檔核對。

## 6. 報紙

目前 ref.bib 使用 `@newsarticle`，但此類型不一定是所有 BibTeX／Pandoc 環境的通用項目。若環境不支援，可能需改用 `@article` 加 `note = {報紙}`，或設定自訂的 CSL 類型轉換。

```bibtex
@newsarticle{huazi1920,
  title   = {挨戶勸填新規約},
  journal = {華字日報},
  year    = {1920},
  month   = {5},
  day     = {24},
  section = {3},
  pages   = {4},
  langid  = {zh-TW}
}
```

報紙版次與頁碼若來源欄位不一致，可使用：

- `section`：版次；
- `pages`：頁碼；
- 或 `note`：保存無法可靠對應的版別說明。

維護前應核對報紙原件或可靠目錄，避免把版次誤當卷期。

## 7. 網路資料

使用 `@online`：

```bibtex
@online{ntu-history-site,
  author  = {{臺大歷史學系}},
  title   = {臺大歷史學報投稿須知與撰稿格式},
  url     = {https://example.invalid/path},
  urldate = {2026-12-20},
  langid  = {zh-TW}
}
```

`urldate` 使用 `YYYY-MM-DD`。URL 應保留實際可驗證的版本；若頁面會變動，可補充存取日、快照或標題。

## 8. 首次引用與後續簡化引用

首次引用應由資料庫提供完整出版項；後續引用由 CSL 的 `position="subsequent"`／`position="ibid"` 分支簡化。Pandoc／citeproc 的實際首次與後續判定受引用順序及同一 citation group 的影響。

測試時建議：

1. 在 [index.md](./index.md) 依實際出現順序引用；
2. 首次引用帶出版項所需欄位；
3. 後續引用帶 locator；
4. 重複引用同一筆時確認簡化輸出；
5. 不要把不同版本、影印本或作者相同但不同年份的資料共用同一 citation key。

若只需一次引用中的特定頁碼，不必為每一頁建立 separate BibTeX entry；頁碼應放在正文 citation locator。

## 9. 書目分類與排序

投稿格式要求書目依「文獻史料（檔案、原典、考古報告等）、近人論著（中日韓文在前、西文在後）」分類列出；文獻史料依時代先後，近人論著依作者姓氏筆劃或字母排序，同一作者年代早者在前。

目前檔案中的 `<bibliography>` 排序主要由 CSL 的現有規則處理，不代表已完整產生稿約所要求的分類標題與人工分組。若需要「文獻史料／近人論著／中日韓文／西文」標題，僅靠目前 CSL 不一定足夠；需在文件或額外 Pandoc Lua filter/後處理中分組。分組時仍應保留各分類內的排序規則。

## 10. 維護 checklist

- citation key 唯一且穩定，不因修改作者或年份改寫既有引用；
- 中日韓文與西文分支不要混用語言判斷；
- `address`／`publisher`、卷期、出版年、頁碼逐項核對；
- 古籍版本、影印本、卷頁與現代出版項分清；
- 報紙版次不要與期刊卷期混用；
- 網路資料保留實際 URL 與擷取日期；
- `shorttitle` 只填真正可作簡化引用的簡稱，不要因格式需求重複填入冗長全名；
- 新增分類前先確認 Pandoc 轉出的 CSL 類型；
- 修改 CSL 後重跑 `index.md` 預覽，並至少檢查首次引用、後續引用、書目、特殊標點與斷行；
- 不要將個人假設或未核實出版資訊直接寫入正式 `ref.bib`。

---
title: "《臺灣史研究》撰稿格式"
date: "2026-12-21"
bibliography: ref.bib
csl: tw-history-research.csl
nocite: |
  @*
---

# 《臺灣史研究》格式測試

以下文字測試腳註式引用、中文／西文專書與論文、檔案、資料庫、研究報告、口述歷史、報紙及網路資料。

王世慶從清代臺灣農田水利的發展討論農村社會關係，見 [@wang1985-irrigation, 107]。曹永和的專著為臺灣早期史研究提供了重要基礎 [@cao1985-taiwan-history, 25]；再次引用此書可簡化為 [@cao1985-taiwan-history, 31]。松田吉郎收於論文集的研究亦可參考 [@matsuda1992-irrigation, 105]。

西文史學著作可參考 Shepherd 的專著 [@shepherd1993-statecraft, 50]；期刊論文例有 Coe 的研究 [@coe1955-bunun, 181-198]。論文著作集中的 Wang 論文亦可作為英文章節格式測試 [@wang2013-legal-modernization, 89]。

史料方面，檔案可見中央研究院臺灣史研究所所藏 [@changlong-taiyi-1850]，資料庫可參 [@ith-staff-database]，未刊魚塭總簿名見 [@linbian-fishpond-1951]，口述歷史另見 [@wang-oral-history-2023]。報紙資料可引 [@taiwan-daily-news-1909]；網路資料的引用方式可參 [@hu2025-sakura]。

## 引用結果

::: {#refs}
:::

# 《臺灣史研究》`.bib` 新增與維護說明

本文說明同資料夾中的 [tw-history-research.csl](./tw-history-research.csl)、[ref.bib](./ref.bib) 與本檔案。新增文獻時，先確認稿約要求的文獻類別，再選擇最接近的 BibTeX 類型及欄位。

## 1. 基本規則

- 每筆資料須有唯一且穩定的 citation key，例如 `wang1985-irrigation`。
- Markdown 正文使用 `[@citation-key]`；引用特定頁碼時使用 `[@citation-key, 107]`。
- 中、日文資料通常填入 `langid = {zh-TW}` 或 `langid = {ja}`，以便 CSL 選用中文／中日文格式；西文資料一般不填 `langid`。
- 機構作者請用雙層大括號，例如 `author = {{中央研究院臺灣史研究所}}`。
- 多人作者以 `and` 分隔；編者、譯者、訪問者與口述者應依原始資料保留，不要混合填入 `author`。
- 切勿臆測出版地、卷期、頁碼、日期或典藏識別號，應以原刊、目錄或館藏紀錄核對。

常用欄位如下：

| 欄位 | 用途 |
|---|---|
| `author`／`editor`／`translator` | 作者／編者／譯者 |
| `title`／`booktitle`／`journaltitle` | 標題／論文集名／期刊名 |
| `address`／`publisher`／`institution` | 出版地／出版者／機構 |
| `year`／`date` | 年份／完整日期 |
| `volume`／`number`／`pages` | 卷／期／頁碼 |
| `url`／`urldate` | 網址／下載日期 |
| `note`／`type`／`genre` | 版本、典藏、未出版或論文類型說明 |
| `langid` | 中日韓文等語言；本樣式以此切換中文／西文分支 |

## 2. 史料

稿約將檔案、原典、資料庫、未刊稿、研究報告、口述歷史及報紙列入史料。BibTeX 沒有完全對應所有種類時，應選用最接近的類型並在 `title`、`note` 或自訂欄位保留必要資訊。

### 檔案與資料庫

檔案可用 `@misc`；識別號、館藏機構及典藏位置宜集中於 `note`：

```bibtex
@misc{changlong-taiyi-1850,
  title = {長崎泰益號文書},
  note = {識別號：T1001_02_07_044。臺北：中央研究院臺灣史研究所檔案館藏},
  langid = {zh-TW}
}
```

資料庫可用 `@misc` 或 `@database`（需確認 Pandoc／CSL 能正確轉換）。機構、資料庫名稱、網址及下載日期至少不可省略：

```bibtex
@misc{ith-staff-database,
  author = {{中央研究院臺灣史研究所}},
  title = {臺灣總督府職員錄系統資料庫},
  url = {https://who.ith.sinica.edu.tw/},
  urldate = {2025-08-29},
  langid = {zh-TW}
}
```

### 未刊稿與口述歷史

未刊稿可用 `@unpublished`；口述、訪問紀錄與訪談日期可用 `@misc`，並於 `note` 明確區分口述者、訪問者、地點與紀錄形式：

```bibtex
@unpublished{linbian-fishpond-1951,
  title = {1951年屏東林邊安豐魚塭總簿},
  note = {筆者收藏（未出版資料）},
  year = {1951},
  langid = {zh-TW}
}

@misc{wang-oral-history-2023,
  author = {王明國口述},
  title = {魚苗商人王明國先生口述訪談},
  note = {薛月順、曾品滄訪問紀錄，2023年11月21日於王家},
  year = {2023},
  langid = {zh-TW}
}
```

若口述者不是資料的主要作者，或需同時保留口述者、訪問者與整理者，建議在 `author`、`note` 及相關自訂欄位中分工記錄，避免把多種角色全部塞入 `author`。

### 研究報告

研究報告可用 `@report`，機構放 `institution`，出版地放 `address`：

```bibtex
@report{xu2008-leftwing,
  author = {許雪姬},
  title = {日治時期臺灣左翼人士與戰後政治案件的關聯：白色恐怖中的左翼人士及其思想},
  institution = {財團法人戒嚴時期不當叛亂暨匪諜審判案件補償基金會},
  address = {臺北},
  year = {2008},
  langid = {zh-TW}
}
```

## 3. 報紙、期刊論文與論文著作集

報紙使用 `@newsarticle`；版次放 `section`，頁碼放 `pages`。若環境不支援此類型，可改用 `@article` 加 `note = {報紙}`，但需先確認 CSL 類型轉換。

```bibtex
@newsarticle{taiwan-daily-news-1909,
  title = {臺北市街改正之議},
  journal = {臺灣日日新報},
  year = {1909},
  month = {3},
  day = {12},
  section = {3},
  pages = {2},
  langid = {zh-TW}
}
```

期刊論文使用 `@article`；期刊名可用 `journaltitle`，卷期分別放 `volume`、`number`：

```bibtex
@article{wang1985-irrigation,
  author = {王世慶},
  title = {從清代臺灣農田水利的開發看農村社會的關係},
  journaltitle = {臺灣文獻},
  address = {南投},
  volume = {36},
  number = {2},
  pages = {107-150},
  year = {1985},
  langid = {zh-TW}
}
```

收於論文集的篇章使用 `@incollection`；論文集編者放 `editor`，論文集名放 `booktitle`：

```bibtex
@incollection{matsuda1992-irrigation,
  author = {松田吉郎},
  title = {臺灣の水利事業と一田兩主制},
  editor = {陳秋坤 and 許雪姬},
  booktitle = {臺灣歷史上的土地問題},
  pages = {105-138},
  address = {臺北},
  publisher = {中央研究院臺灣史田野研究室},
  year = {1992},
  langid = {ja}
}
```

## 4. 專著、學位論文與西文資料

一般專著使用 `@book`；古籍、叢書及影印本可在 `edition`、`series` 或 `note` 保留版本、原刊年或叢刊資訊。

西文專書不填 `langid`，作者姓氏建議採 `Family, Given`：

```bibtex
@book{shepherd1993-statecraft,
  author = {Shepherd, John R.},
  title = {Statecraft and Political Economy on the Taiwan Frontier, 1600-1800},
  address = {Stanford},
  publisher = {Stanford University Press},
  year = {1993}
}
```

學位論文使用 `@thesis`；學位類型放 `type`，授予機構放 `institution`：

```bibtex
@thesis{liu1991-economic-policy,
  author = {劉士永},
  title = {光復初期臺灣經濟政策的檢討（1945-1952）},
  institution = {國立臺灣大學歷史學研究所},
  type = {碩士論文},
  address = {臺北},
  year = {1991},
  langid = {zh-TW}
}
```

西文期刊論文、論文集及專著的欄位與中文／日文相同；中、日、西文資料應在書目中分開排列並依稿約排序。

## 5. 網路資料

網路資料使用 `@online`；保留實際可驗證的網址及擷取日期。若平台會變動或頁面為即時更新，可補充標題、發佈日期與存取日期。

```bibtex
@online{hu2025-sakura,
  author = {胡蓬生},
  title = {你的櫻花鉤吻鮭正在直播！雪管處推即時影像、可以隨時觀看「國寶魚實境秀」},
  url = {https://ubrand.udn.com/ubrand/story/123659/8693396},
  date = {2025-04-25},
  urldate = {2025-06-09},
  langid = {zh-TW}
}
```

## 6. 維護與測試清單

1. 新增或修改 citation key 後，檢查正文與 `.bib` 是否一致且無重複 key。
2. 修改語言、文獻類型或欄位後，確認 Pandoc 對 CSL 類型與欄位的轉換。
3. 核對作者／編者角色、出版地、出版者、年份、卷期、頁碼與網址。
4. 報紙版次不要與期刊卷期混用；檔案、資料庫、未刊稿與口述史料應保留典藏或訪問資訊。
5. 修訂 CSL 後重跑本頁，至少檢查首次註釋、再次引用、書目、中文標點、英文格式及網路資料。
6. 若某 BibTeX 類型在預覽中未得到預期格式，應先確認 Pandoc 轉出的 CSL 類型，再調整 `.bib` 欄位或 [tw-history-research.csl](./tw-history-research.csl)，不要只以註解或人工字串補救。
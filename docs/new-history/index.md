---
title: "《新史學》撰稿格式"
date: "2026-12-25"
bibliography: ref.bib
csl: new-history.csl
nocite: |
  @*

---

# 《新史學》格式

參考 2025 年 9 月修訂版本，未考慮所有字型。

## 內文引用測試

中日文專書例：杜維運討論清代史學可參考 [@du1984qingdai, 38-45]。影印古籍例：王鳴盛《十七史商榷》可參考 [@wang1972shiqi, 卷 12，頁 1。]。叢書古籍例：袁甫《蒙齋集》可參考 [@yuan1983mengzhai, 卷 5，〈論史宅之奏〉，頁 11a。]。

中日韓文期刊論文例：黃一農的文章可參考 [@huang2003zhongguo, 157-158]；田中太郎的專書可參考 [@tanaka2020nihon, 25-26]。

西文專書例：[@smith2021history, 102-103]。西文期刊論文例：[@johnson2022data, 45-46]。

報紙資料例：[@huazi1920aighu, 4]。

中文網站資料例：[@zhang2012yuanmingyuan]；英文網站資料例：[@nypl2008history]。

::: {#refs}


:::


```bib
@book{du1984qingdai,
  author = {杜維運},
  title = {清代史學與史家},
  publisher = {東大圖書公司},
  address = {臺北},
  year = {1984},
  langid = {zh}
}
@article{huang2003zhongguo,
  author = {黃一農},
  title = {中國科技史研究的新挑戰},
  journal = {新史學},
  volume = {14},
  number = {4},
  pages = {157-176},
  year = {2003},
  address = {臺北},
  langid = {zh}
}
% 古籍影印版：
@book{wang1972shiqi,
  author = {王鳴盛},
  title = {十七史商榷},
  publisher = {樂天出版社},
  address = {臺北},
  year = {1972},
  note = {景印廣雅書局本},
  langid = {zh}
}
% 叢書古籍：

@incollection{yuan1983mengzhai,
  author = {袁甫},
  title = {蒙齋集},
  booktitle = {景印文淵閣四庫全書},
  volume = {第1175冊},
  publisher = {臺灣商務印書館},
  address = {臺北},
  year = {1983},
  note = {據國立故宮博物院藏本影印},
  langid = {zh-TW}
}
% 報紙：
@newsarticle{huazi1920aighu,
  title = {挨戶勸填新規約},
  journal = {華字日報},
  address = {香港},
  year = {1920},
  month = {5},
  day = {24},
  chapter = {3},
  pages = {4},
  langid = {zh}
}

@book{tanaka2020nihon,
  author = {田中太郎},
  title = {日本史研究の新展開},
  publisher = {東京大学出版会},
  address = {東京},
  year = {2020},
  langid = {ja}
}
@book{smith2021history,
  author = {John Smith},
  title = {A History of Modern Analytics},
  publisher = {Academic Press},
  address = {New York},
  year = {2021}
}

@article{johnson2022data,
  author = {Mary Johnson},
  title = {Data Science in Business Context},
  journal = {Journal of Business Analytics},
  volume = {15},
  number = {3},
  pages = {45-67},
  year = {2022}
}
% 多作者
@book{li2020combined,
  author = {李明 and 王華 and 張偉},
  title = {現代史學研究方法},
  publisher = {學術出版社},
  address = {北京},
  year = {2020},
  langid = {zh}
}
% 編者
@book{chen2019edited,
  editor = {陳教授},
  title = {史學論文集},
  publisher = {大學出版社},
  address = {上海},
  year = {2019},
  langid = {zh}
}
% 譯者
@book{brown2018translated,
  author = {Brown, John},
  title = {西方史學理論},
  translator = {劉譯者},
  publisher = {翻譯出版社},
  address = {北京},
  year = {2018},
  langid = {zh}
}

%  new history 2
@book{wang2020history,
  author = {王明珂},
  title = {華夏邊緣},
  publisher = {聯經出版公司},
  address = {台北},
  year = {2020},
  langid = {zh}
}

@book{smith2020empire,
  author = {Smith, John},
  title = {Empire and Memory},
  publisher = {Oxford University Press},
  address = {Oxford},
  year = {2020}
}

% 網路資料範例（《新史學》撰稿格式第 9 節）
@online{zhang2012yuanmingyuan,
  author = {張恩蔭},
  title = {《蓬壺春永》圓明園二十景彩繪圖源流考},
  url = {http://www.yuanmingyuanpark.com/zy/yj4.htm},
  urldate = {2012-08-29},
  langid = {zh}
}

@online{nypl2008history,
  author = {{The New York Public Library}},
  title = {History},
  url = {http://www.nypl.org/pr/history.cfm},
  urldate = {2008-12-22}
}

```



# 《新史學》CSL 格式使用說明

本文說明同資料夾中的 [new-history.csl](./new-history.csl)與[ref.bib](./ref.bib)。

## 1. BibLaTeX 文獻資料格式

每筆資料需要唯一的 citation key，例如 `du1984qingdai`；正文以 `[@du1984qingdai]` 引用。常用欄位如下：

| 欄位 | 用途 | Pandoc／CSL 對應 |
|---|---|---|
| `author` | 作者；機構作者請用雙層大括號 | `author` |
| `title` | 書名或篇名 | `title` |
| `address` | 出版地 | `publisher-place` |
| `publisher` | 出版者 | `publisher` |
| `year`、`date` | 出版日期 | `issued` |
| `langid` | 文獻語言 | `language` |
| `journal`、`journaltitle` | 期刊或報紙名稱 | `container-title` |
| `volume` | 卷 | `volume` |
| `number` | 期 | `issue` |
| `pages` | 頁碼 | `page` |
| `url`、`urldate` | 網址、擷取日期 | `URL`、`accessed` |

### 頁下注與引用位置（locator）

頁碼是引用位置，不是所有文獻都應再寫入書目欄位 `pages`。BibTeX／Pandoc 的 `pages` 主要描述書目中的頁碼範圍；某次引用的卷、頁或其他位置應在 Markdown citation 的 locator 表示，例如 `[@du1984qingdai, 38-45]`。

locator 的格式需依文獻類型判斷：

| 文獻類型 | Markdown citation 範例 | 頁下注處理 |
|---|---|---|
| 一般中日文專書 | `[@du1984qingdai, 38-45]` | 樣式通常自行加入「頁」，不必在 locator 重複寫「頁」 |
| 西文專書／論文 | `[@smith2021history, 102-103]` | 樣式依西文格式輸出 locator |
| 中日文期刊論文 | `[@huang2003zhongguo, 157-158]` | 樣式通常自行加入「頁」 |
| 有版本註記的影印／原版古籍 | `[@wang1972shiqi, 卷 12，頁 1。]` | 因古籍需完整表示卷、頁，locator 應自行寫「卷／頁」及句號；不要只寫 `12, 1` |
| 叢書古籍（`@incollection`／CSL `chapter`） | `[@yuan1983mengzhai, 卷 5，〈論史宅之奏〉，頁 11a。]` | locator 應自行表示卷、篇名與頁；出版項與 locator 的銜接以全形逗號為目標 |
| 報紙 | `[@huazi1920aighu, 4]` | 報紙版次、日期與頁碼應以 BibTeX 的 `chapter`、日期欄位及 `pages` 維護；不要把版次誤當期刊卷期 |

一般專書、期刊及西文資料可先以頁碼或頁碼範圍作 locator；古籍與叢書古籍則需保留格式所要求的完整名稱，不要讓 CSL 或 Pandoc 自動把逗號分隔的數字誤解成卷、頁。例如影印古籍應寫：

```markdown
王鳴盛《十七史商榷》可參考 [@wang1972shiqi, 卷 12，頁 1。]。
```

叢書古籍應寫完整卷、篇名與頁：

```markdown
袁甫《蒙齋集》可參考 [@yuan1983mengzhai, 卷 5，〈論史宅之奏〉，頁 11a。]。
```

若來源格式只需頁碼，仍建議同一頁碼放在同一次 locator，例如 `[@du1984qingdai, 38]`；不要只依書目中的 `pages` 推測引用位置。注意：本節列出的古籍／叢書古籍寫法是依《新史學》頁下注格式的完整 locator；實際輸出是否完全採用全形標點，可能受 Pandoc／citeproc、CSL locale 與目前樣式分支影響，維護時應以渲染結果核對。

### 中文專書

中文文獻加上 `langid`，讓 CSL 選用中文格式：

```bibtex
@book{du1984qingdai,
  author    = {杜維運},
  title     = {清代史學與史家},
  publisher = {東大圖書公司},
  address   = {臺北},
  year      = {1984},
  langid    = {zh}
}
```

### 西文專書

西文資料使用相同的書籍欄位；本樣式以「沒有 `language` 欄位」作為西文格式的判斷方式：

```bibtex
@book{smith2021history,
  author    = {Smith, John},
  title     = {A History of Modern Analytics},
  publisher = {Academic Press},
  address   = {New York},
  year      = {2021}
}
```

### 期刊論文

`@article` 用於期刊論文。中文例子需加 `langid`；西文例子省略：

```bibtex
@article{huang2003zhongguo,
  author       = {黃一農},
  title        = {中國科技史研究的新挑戰},
  journaltitle = {新史學},
  volume       = {14},
  number       = {4},
  pages        = {157-176},
  year         = {2003},
  address      = {臺北},
  langid       = {zh}
}
```

西文期刊論文可用相同欄位，例如 `author = {Johnson, Mary}`、`journaltitle = {Journal of Business Analytics}`、`volume = {15}`、`number = {3}`。

### 古籍與叢書古籍

有版本資訊的專書可用 `note` 註明版本：

```bibtex
@book{wang1972shiqi,
  author    = {王鳴盛},
  title     = {十七史商榷},
  publisher = {樂天出版社},
  address   = {臺北},
  year      = {1972},
  note      = {景印廣雅書局本},
  langid    = {zh}
}
```

收錄於叢書的古籍可用 `@incollection`；`booktitle` 是叢書名，`volume` 是冊數：

```bibtex
@incollection{yuan1983mengzhai,
  author    = {袁甫},
  title     = {蒙齋集},
  booktitle = {景印文淵閣四庫全書},
  volume    = {第1175冊},
  publisher = {臺灣商務印書館},
  address   = {臺北},
  year      = {1983},
  note      = {據國立故宮博物院藏本影印},
  langid    = {zh-TW}
}
```

Pandoc 會將 `@incollection` 轉成 CSL `chapter` 類型。

### 報紙

使用 `@newsarticle`，不要用一般期刊論文的 `@article`。報紙版次放在 `chapter`，頁碼放在 `pages`：

```bibtex
@newsarticle{huazi1920aighu,
  title   = {挨戶勸填新規約},
  journal = {華字日報},
  address = {香港},
  year    = {1920},
  month   = {5},
  day     = {24},
  chapter = {3},
  pages   = {4},
  langid  = {zh}
}
```

Pandoc 會將 `@newsarticle` 轉成 CSL `article-newspaper`、`chapter` 轉成 `chapter-number`、`pages` 轉成 `page`。本樣式會將其排成「第 3 張第 4 頁」；若來源資料本身已是 CSL 格式，也可提供 `section` 與 `page`。

### 網路資料

使用 `@online`，`urldate` 是擷取日期：

```bibtex
@online{zhang2012yuanmingyuan,
  author  = {張恩蔭},
  title   = {《蓬壺春永》圓明園二十景彩繪圖源流考},
  url     = {http://www.yuanmingyuanpark.com/zy/yj4.htm},
  urldate = {2012-08-29},
  langid  = {zh}
}
```

英文機構作者需以雙層大括號保留為整體名稱；英文資料省略 `langid`：

```bibtex
@online{nypl2008history,
  author  = {{The New York Public Library}},
  title   = {History},
  url     = {http://www.nypl.org/pr/history.cfm},
  urldate = {2008-12-22}
}
```

## 2. CSL 基本概念

CSL（Citation Style Language）是描述引用與書目輸出的 XML 樣式格式：

- `<info>`：樣式名稱、識別碼與版本資訊。
- `<citation>`：文中引用的格式。本檔的 `class="note"` 表示採用註腳型引用。
- `<bibliography>`：文末書目格式與排序規則。
- `<macro>`：可重複使用的格式片段，例如作者、出版資訊與日期。
- `<choose>`、`<if>`、`<else-if>`：依文獻類型或欄位是否存在選擇格式。
- `<text>`、`<date>`、`<names>`：輸出欄位、日期與作者。

例如，`<text variable="title"/>` 讀取資料中的標題；`<text variable="title" prefix="《" suffix="》"/>` 則在標題外加上中文書名號。CSL 的 `type` 是文獻類型，例如 `book`、`article-journal`、`article-newspaper`、`webpage`；`variable` 是作者、標題、日期、期刊名等欄位。

## 3. 文獻分類與中西文格式切換

### 文獻類型格式

`new-history.csl` 以 `<choose>` 判斷 CSL `type`，分別處理專書、期刊論文、叢書章節、報紙與網路資料。每一類再依欄位組成相應的書目與註腳格式。書目排序由 `<bibliography><sort>` 設定。

這裡的「分類」是 CSL 依文獻類型選擇輸出格式，並不會自動產生「古籍」「專書」等分類標題。古籍與一般專書在 CSL 中都可能是 `book`，所以 CSL 也不會只靠文獻類型分辨兩者；`@incollection` 則會轉成 `chapter`。

若要在書目中另外顯示分類標題，必須由文件或額外的後處理器分組。`index.md` 目前仍設定了 `bibliography-groups.lua`，但該 filter 檔已不存在；因此分類標題不會由本 CSL 產生，且目前的測試文件可能因找不到 filter 而無法渲染。本說明僅描述 CSL 的文獻類型與語言判斷，並未恢復該 filter。

### 依語言切換

樣式透過 `variable="language"` 判斷是否採中文格式：有語言值時套用中文標點與書名／篇名括號，沒有時套用西文標點、斜體與引號。BibLaTeX 的 `langid` 會由 Pandoc 轉成 CSL 的 `language`：

- 中文、日文或韓文文獻：填入相應的 `langid`，例如 `zh`、`zh-TW`、`ja`。
- 西文文獻：省略 `langid`。若明確填入 `langid = {en}`，也會被目前的「有無 language」條件視為中文分支。

註腳中的頁碼通常使用引用位置提供的 locator，例如 `[@du1984qingdai, p. 38]`；書目中的頁碼則來自 Bib 欄位 `pages`。

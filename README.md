# webbiz-page-design｜做頁面流程

[![授權：MIT](https://img.shields.io/badge/%E6%8E%88%E6%AC%8A-MIT-yellow)](LICENSE) [![版本：0.1.0](https://img.shields.io/badge/%E7%89%88%E6%9C%AC-0.1.0-blue)](CHANGELOG.md) [![類型：Agent Skill](https://img.shields.io/badge/%E9%A1%9E%E5%9E%8B-Agent%20Skill-green)](https://agentskills.io/) ![語言：繁體中文](https://img.shields.io/badge/%E8%AA%9E%E8%A8%80-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-orange)

**讓 AI 照順序做網頁：先定這頁給誰看，再寫字、排版，最後才加動態效果。**

webbiz-page-design 是給 Claude Code 這類 AI 讀的 skill。首頁、著陸頁，還有文章頁這種套同一個樣子的套版頁，都可以照著做。

這是我用 AI 做自己網站的首頁、改到很煩之後，請 AI 回頭檢查整個過程，整理出來的。

裝了之後，AI 做頁面會照這幾件事走：

- **一關只定一種事**：任務單 → 全頁文案 → 排法 → 動態 → 整頁驗收 → 上線，一共 6 關。每一關你說好就鎖住，之後要翻前面的關，AI 會先跟你講要重做哪些。
- **同一塊改第二次還不行就停**：AI 不再一版一版猜，改做 2～3 種擺在一起讓你挑。我做首頁的時候，直接改的同一塊改了 4～9 輪；擺在一起挑的 6 次，都是一句話就挑定（其中 2 次後來還是換了做法）。
- **要跟別人拿的東西，第一天就去要**：照片、推薦詞不會等到版面做完才來，版面也就不用跟著重排。
- **先想好看的人會卡在哪**：他點進來之前看到哪一則廣告、搜了什麼字，第一屏的字要接得上；他會猶豫的事，後面每一件都要有一塊回答。
- **你只要在幾個點看**：首頁、著陸頁照 6 關走，預計你只要看 4 次；關於、聯絡這種一般頁 2 次；套版頁做一頁當樣板，看 1 次。

## 怎麼裝

```
npx skills add webbizben/webbiz-page-design
```

或是把 `skills/webbiz-page-design` 整個資料夾，複製到你的技能資料夾（Claude Code 是 `~/.claude/skills/`）。

## 怎麼用

裝好之後，跟 AI 說「做一頁著陸頁」「做首頁」「整站改版」，它會先讀這份再動手。也可以直接說「照 webbiz-page-design 做」。

## 裡面有什麼

- 6 關每一關做什麼、哪幾關要給你看
- 整站改版先做的兩件事：全站頁面清單、風格套件
- 你的意見怎麼分類處理：講字、講排法、講動態、其實在講立場，各回哪一關
- 任務單範本、頁面清單範本
- 交件前的檢查表（37 條）

## 先講清楚

- 這是第一版。實際跑過的只有一頁：我的首頁，從任務單做到整頁驗收。
- 風格套件、一般頁、套版頁、上線那一關還沒實際跑過，是照經驗先寫的，之後跑過會再改。
- 裡面的例子是中文網站、用 LINE 接詢問的小生意。別的情況可能要自己調整。

## 參考

「這頁會不會讓人想問」那幾條檢查，方法參考了三份公開的技能，都是 MIT 授權：

- [marketingskills](https://github.com/coreyhaines31/marketingskills)（cro、copywriting、copy-editing）
- [copy-that-sells](https://github.com/avectats7/copy-that-sells)
- [Sales-Page-Copywriting-Skill](https://github.com/yashaiguy-dev/Sales-Page-Copywriting-Skill)

## 作者

Ben。我在 webbiz.tw 寫自己經營網站、用 AI 做事的經過：

https://webbiz.tw/blog

## 授權

MIT，可以自由拿去用和改。

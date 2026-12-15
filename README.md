# webbiz-page-design｜做頁面流程

[![授權：MIT](https://img.shields.io/badge/%E6%8E%88%E6%AC%8A-MIT-yellow)](LICENSE) [![版本：0.1.0](https://img.shields.io/badge/%E7%89%88%E6%9C%AC-0.1.0-blue)](CHANGELOG.md) [![類型：Agent Skill](https://img.shields.io/badge/%E9%A1%9E%E5%9E%8B-Agent%20Skill-green)](https://agentskills.io/) ![語言：繁體中文](https://img.shields.io/badge/%E8%AA%9E%E8%A8%80-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-orange)

給 Claude Code 這類 AI 用的技能（skill）。它管的是做一頁網頁的順序：哪些事先決定，哪些事後決定。設計和文案怎麼做，可以搭配別的技能。

## 怎麼來的

我用 AI 做自己網站的首頁，3 天改了 49 輪。做完之後我請 AI 回頭把整個過程檢查一次，結果大部分的來回，其實是我決定事情的順序有問題：

- 字還沒定就開始排版，後來字一改，版面跟著重做。
- 照片和客人的見證太晚去要，版面做完東西才來。
- 我到很後面才講出「我不是廣告投手」，整頁的字重寫。
- 沒有先做幾種讓我挑，直接改，同一塊改了四到九輪。

後來就把這次的經過整理成這份流程，之後做別的頁面可以照著走。

## 裡面有什麼

- 整站改版先做的兩件事：全站頁面清單、風格套件
- 每一頁 6 關：任務單 → 全頁文案 → 排法 → 動態 → 整頁驗收 → 上線
- 留言怎麼分類處理，和三條規矩
- 任務單範本、頁面清單範本
- 交件前的檢查表（37 條）

## 怎麼裝

```
npx skills add webbizben/webbiz-page-design
```

或是把 `skills/webbiz-page-design` 整個資料夾，複製到你的技能資料夾（Claude Code 是 `~/.claude/skills/`）。

## 怎麼用

裝好之後，跟 AI 說「做一頁銷售頁」「做首頁」「整站改版」，它會先讀這份再動手。也可以直接說「照 webbiz-page-design 做」。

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

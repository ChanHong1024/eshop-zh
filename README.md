# eshop-zh

將唔同 eShop 嘅選單介面翻譯做香港繁體中文嘅 Tampermonkey userscript 合集（不翻譯商品名／品牌名／評價內容）。

## 而家支援

- **MUSINSA KR Menu Translator** — MUSINSA 韓國站專用：選單、分類、篩選、商品頁、購物車、我的帳戶等韓文 UI。
- **MUSINSA Global Menu Translator** — MUSINSA Global（香港）專用：選單、分類樹、排行榜篩選、減價活動、頁尾、帳戶、登入／註冊等英文 UI。

遲啲可以喺同一個 repo 加新 script，支援埋其他 eShop。

## 安裝

先裝 Tampermonkey，再開下面連結，㩒「安裝」：

- MUSINSA KR：https://raw.githubusercontent.com/ChanHong1024/eshop-zh/main/MUSINSA_KR_Menu_Translator.user.js
- MUSINSA Global：https://raw.githubusercontent.com/ChanHong1024/eshop-zh/main/MUSINSA_Global_Menu_Translator.user.js

## 自動更新

每份 script 都設咗 `@updateURL`／`@downloadURL`，Tampermonkey 會自動偵測新版本，㩒一下更新就得，唔使再手動匯入檔案。

+++
title = "CSS 自訂屬性值得認真對待"
date = 2024-08-19
description = "CSS Custom Properties 不只是變數，它們是動態的、可繼承的、可以在 JavaScript 裡讀寫的——這讓很多事情變得不一樣。"
[taxonomies]
tags = ["技術", "CSS"]
[extra]
category = "技術"
+++

CSS 自訂屬性（Custom Properties，也叫 CSS 變數）在很多專案裡只是被當作靜態常數用：把顏色和字級存進去，然後到處引用。這樣用當然沒問題，但它能做的不只如此。

## 它是活的

Sass 的變數是編譯期決定的，輸出的 CSS 裡已經不存在這個變數了。CSS 自訂屬性則不同——它真的存在於執行期的 DOM 裡，可以被繼承、被覆寫、被 JavaScript 讀取和修改。

```js
// 讀取
getComputedStyle(document.documentElement).getPropertyValue('--c-accent');

// 修改
document.documentElement.style.setProperty('--c-accent', '#e63946');
```

這讓深淺色切換、主題系統、動態調整字級等需求，變得幾乎不需要額外的 JavaScript 邏輯。

## 繼承的妙用

自訂屬性遵循 CSS 的繼承規則。在父元素設定的值，子元素可以直接使用；子元素也可以在自己的作用域裡覆寫，不影響外部。

```css
.card {
  --card-padding: 1.5rem;
  padding: var(--card-padding);
}

.card--compact {
  --card-padding: 0.75rem;
}
```

這比傳統的 BEM modifier 加一堆 property 覆寫，意圖清晰多了。

## 搭配 `@property` 更強

現代瀏覽器支援 `@property`，可以替自訂屬性宣告型別和初始值：

```css
@property --rotation {
  syntax: '<angle>';
  inherits: false;
  initial-value: 0deg;
}
```

宣告型別之後，瀏覽器才知道怎麼對這個屬性做 transition 和 animation——這是一般自訂屬性做不到的。

## 結語

不需要等到大型專案才考慮用設計 token 的思維。從第一個 `main.scss` 開始，把顏色、間距、字級整理成有意義的命名，之後調整起來會省很多力氣。

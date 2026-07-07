---
title: 用 CSS 打造炫酷动画效果
date: 2026-07-06 10:15:00
categories:
  - 前端开发
tags:
  - CSS
  - 动画
  - 前端
cover: https://picsum.photos/800/400/?random=2
description: CSS 动画可以给网页增添生命力。本文介绍几种使用纯 CSS 实现的炫酷动画效果。
---

现代网页设计中，动画效果已经成为提升用户体验的重要手段。CSS 提供了强大的动画能力，让我们不用 JavaScript 也能实现各种炫酷的效果。

## 1. 霓虹灯闪烁效果

```css
.neon-text {
  color: #fff;
  text-shadow:
    0 0 7px #fff,
    0 0 10px #fff,
    0 0 21px #fff,
    0 0 42px #0fa,
    0 0 82px #0fa,
    0 0 92px #0fa,
    0 0 102px #0fa,
    0 0 151px #0fa;
  animation: flicker 1.5s infinite alternate;
}

@keyframes flicker {
  0%, 18%, 22%, 25%, 53%, 57%, 100% {
    text-shadow:
      0 0 4px #fff,
      0 0 11px #fff,
      0 0 19px #fff,
      0 0 40px #0fa,
      0 0 80px #0fa,
      0 0 90px #0fa,
      0 0 100px #0fa,
      0 0 150px #0fa;
  }
  20%, 24%, 55% {
    text-shadow: none;
  }
}
```

## 2. 卡片悬浮效果

```css
.card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
}
```

## 3. 渐变背景动画

```css
.gradient-bg {
  background: linear-gradient(-45deg, #ee7752, #e73c7e, #23a6d5, #23d5ab);
  background-size: 400% 400%;
  animation: gradient 15s ease infinite;
}

@keyframes gradient {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}
```

## 4. 打字机效果

纯 CSS 也能实现打字机动画：

```css
.typewriter {
  overflow: hidden;
  border-right: 3px solid #333;
  white-space: nowrap;
  animation: typing 3.5s steps(40, end), blink 0.75s step-end infinite;
}

@keyframes typing {
  from { width: 0; }
  to { width: 100%; }
}

@keyframes blink {
  from, to { border-color: transparent; }
  50% { border-color: #333; }
}
```

## 总结

CSS 动画不仅性能好，而且优雅简洁。合理运用动画效果可以让你的网页更具吸引力和交互感。

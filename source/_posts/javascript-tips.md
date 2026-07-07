---
title: JavaScript 实用技巧大全
date: 2026-07-05 14:30:00
categories:
  - 前端开发
tags:
  - JavaScript
  - 编程技巧
  - 前端
cover: https://picsum.photos/800/400/?random=1
description: 分享一些实用的 JavaScript 开发技巧和最佳实践，让你的代码更简洁高效。
---

JavaScript 是现代 Web 开发中不可或缺的语言。掌握一些实用技巧可以让你的代码更简洁、更高效。本文分享一些我日常开发中常用的 JavaScript 技巧。

## 1. 数组去重的优雅写法

```javascript
// 使用 Set 去重
const arr = [1, 2, 2, 3, 3, 4, 5, 5];
const unique = [...new Set(arr)];
console.log(unique); // [1, 2, 3, 4, 5]
```

## 2. 可选链操作符

```javascript
// 告别冗长的 && 判断
const user = {
  profile: {
    name: 'Alice'
  }
};

// 旧写法
const name = user && user.profile && user.profile.name;

// 新写法 ✨
const name = user?.profile?.name;
```

## 3. 空值合并操作符

```javascript
// 只有左侧为 null 或 undefined 时才取右侧
const value = null ?? '默认值'; // '默认值'
const value2 = 0 ?? '默认值';   // 0
const value3 = '' ?? '默认值';  // ''
```

## 4. 使用解构简化代码

```javascript
// 对象解构
const { name, age, email } = user;

// 数组解构
const [first, second, ...rest] = [1, 2, 3, 4, 5];

// 函数参数解构
function greet({ name, age }) {
  console.log(`你好 ${name}，你今年 ${age} 岁了`);
}
```

## 5. 模板字符串

```javascript
const name = '小明';
const age = 25;

// 告别字符串拼接
const message = `你好，我是${name}，今年${age}岁`;

// 支持多行
const html = `
  <div>
    <h1>${name}</h1>
    <p>${age}</p>
  </div>
`;
```

## 总结

这些小技巧虽然简单，但能大大提升代码的可读性和开发效率。如果你有其他好用的技巧，欢迎分享！

---
title: Python 数据分析入门指南
date: 2026-07-04 09:00:00
categories:
  - 数据科学
tags:
  - Python
  - 数据分析
  - Pandas
cover: https://picsum.photos/800/400/?random=3
description: 使用 Python 进行数据分析，Pandas 是你最强大的武器。本文从零开始带你入门。
---

Python 是数据科学领域最流行的语言之一，而 Pandas 是数据分析的核心工具。本文带你快速入门。

## 环境准备

```bash
pip install pandas numpy matplotlib
```

## 加载数据

```python
import pandas as pd

# 读取 CSV 文件
df = pd.read_csv('data.csv')

# 查看前 5 行
print(df.head())

# 查看数据基本信息
print(df.info())

# 统计描述
print(df.describe())
```

## 数据清洗

```python
# 处理缺失值
df.dropna()           # 删除缺失值
df.fillna(0)          # 用 0 填充缺失值
df.fillna(method='ffill')  # 向前填充

# 删除重复行
df.drop_duplicates()

# 重命名列
df.rename(columns={'old_name': 'new_name'})
```

## 数据筛选与排序

```python
# 条件筛选
young_users = df[df['age'] < 30]
high_score = df[df['score'] > 90]

# 多条件筛选
result = df[(df['age'] > 20) & (df['city'] == '北京')]

# 排序
df.sort_values('score', ascending=False)
```

## 数据分组与聚合

```python
# 按城市分组计算平均分
df.groupby('city')['score'].mean()

# 多重聚合
df.groupby('city').agg({
    'score': ['mean', 'max', 'min', 'count'],
    'age': 'mean'
})
```

## 数据可视化

```python
import matplotlib.pyplot as plt

# 绘制柱状图
df['category'].value_counts().plot(kind='bar')
plt.title('分类统计')
plt.show()

# 绘制散点图
plt.scatter(df['age'], df['score'])
plt.xlabel('年龄')
plt.ylabel('分数')
plt.show()
```

## 总结

Pandas 功能强大，掌握了基本操作就能处理大部分数据分析场景。建议多动手练习，熟能生巧！

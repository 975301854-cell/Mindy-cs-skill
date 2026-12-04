# Mindy-cs-skill

把 PPT 参考截图转成「每一页的完整提示词」，直接喂给中文生图模型一次性出整页幻灯片。

## 能做什么

- 输入：几张 PPT 参考截图（创赛、路演、汇报、答辩皆可）
- 输出：逐页的「文案 + 整页图片提示词」，文字直接写进提示词，无需后期排版
- 自动提炼风格卡（配色、字体、装饰），并保持跨页一致

## 安装

把整个 `Mindy-cs-skill` 文件夹放入 Respal 技能目录：

```bash
cp -R Mindy-cs-skill ~/.config/respal/skill/
```

然后新建对话，说「用 Mindy-cs-skill 按这个截图做一套 PPT」即可。

## 使用方法

1. 发 1~10 张参考截图，说明主题和页数
2. 得到每页的【文案】与【图片提示词】
3. 把提示词粘进 [Slidify（slidify.cn）](https://slidify.cn)，生成 4K 可编辑 PPT

## 目录结构

```
Mindy-cs-skill/
├── SKILL.md
└── references/
    ├── layout-patterns.md   常见版式骨架（含蓝色学术风）
    └── prompt-recipes.md    提示词句式、字数红线、出图兜底
```

## 注意

- 一页中文控制在 120~200 字，超出必糊
- 数据类页面必须逐一对应原始表格，不做推算
- 生成后哪页错字，只重跑那一页并砍掉 30% 文字
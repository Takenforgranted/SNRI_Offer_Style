<p align="right"><sub><i>Katsuragi Lilja, with her Mom Katsuragi Misato, will return in Mobile Suit Gundam F91 (2030 TV Anime) Season 1</i></sub></p>

# SNRI 录用函 · LaTeX 模板

一份用 **XeLaTeX + TikZ 绝对定位** 复刻的 A4 录用函模板。版式、字号、行宽、纸纹、logo、签名位置与原 HTML 版逐像素对齐（实测墨迹偏差 ≤1px，行内墨量偏差 ≤4%），同时把可变信息全部收敛到 `main.tex` 顶部的宏里 —— 改名字、改职务、改日期，重新编译即可，不用碰版式代码。

## 效果预览

<img src="docs/preview.png" width="620" alt="SNRI offer letter preview">

| 产物 | 规格 |
| --- | --- |
| `main.pdf` | A4（595.28 × 841.89 pt），单页，文字全部为矢量、可选中、可检索 |
| `snri_offer_letter_1200dpi_latex.png` | 9922 × 14032 px，1200dpi，含 `pHYs` 元数据 |

## 目录结构

```
.
├── main.tex                            # 主文件：可自定义宏 + 调用版式
├── snri_offer.sty                      # 版式引擎：定位、贴合、资源拼装
├── assets/
│   ├── paper.jpg                       # 纸张底纹（含外框、刻度、分隔线、横线）
│   ├── wordmark.png                    # SNRI 字标 + 副标题
│   ├── emblem.png                      # 右上金色纹章
│   ├── badge.png                       # 左栏红色 SNRI 徽标
│   └── signature.png                   # 手写签名
├── docs/preview.png                    # README 预览图
├── main.pdf                            # 编译产物
├── snri_offer_letter_1200dpi_latex.png # 1200dpi 位图产物
├── snri_offer_letter.html              # 原 HTML 版（对照用）
└── snri_offer_letter_1200dpi_html.png  # HTML 版导出的 1200dpi 位图
```

## 环境

| 项目 | 版本 / 说明 |
| --- | --- |
| TeX 发行版 | TeX Live 2026（`xelatex`、`pdftoppm` 均已自带） |
| 编译引擎 | **XeLaTeX**（必须：用了 `fontspec` 直接调用系统 Arial） |
| 依赖宏包 | `fontspec`、`graphicx`、`tikz`、`xcolor`、`geometry` |
| 字体 | Windows 自带 **Arial** / **Arial Bold**；发行版自带的 Arial 亦可 |
| 位图导出 | `pdftoppm`（poppler）或 `magick -density 1200` |

> 换到没有 Arial 的机器（Linux / macOS）时，把 `snri_offer.sty` 里的 `Arial` 换成 `Liberation Sans`（度量兼容）或 `Helvetica` 即可，版式不受影响。

## 编译

```bash
# 1) 生成 PDF（跑两遍让 TikZ 的 remember picture 稳定）
xelatex main.tex
xelatex main.tex

# 2) 导出 1200dpi PNG（A4 在 1200dpi 下为 9922 × 14032 px）
pdftoppm -r 1200 -png -singlefile main.pdf snri_offer_letter_1200dpi_latex
```

## 自定义

只改 `main.tex` 顶部这一段就够了：

| 宏 | 默认值 | 出现位置 |
| --- | --- | --- |
| `\OfferCode` | `U.C.0114` | 左栏编号、正文第二段开头 |
| `\RecipientName` | `Katsuragi Lilja` | 左栏第 1 行 |
| `\RecipientTitle` | `Pilot` | 左栏第 2 行；正文第一段自动转小写（`as a pilot`） |
| `\RecipientCity` | `Stockholm, Sweden` | 左栏第 3 行；正文第二段 `You will be based in …` |
| `\RecipientPostal` | `Postal Code: 114514` | 左栏第 4 行 |
| `\RecipientRegion` | `Earth Sphere` | 左栏第 5 行 |
| `\Salutation` | `Miss. Lilja` | 抬头称呼 |
| `\Greeting` | `Dear \Salutation` | 正文开头整句 |
| `\ReportDate` | `18 January 2027` | 正文 `report for duty on …` |
| `\ReplyDate` | `21 December` | 正文 `attendance before …` |
| `\Headquarters` | `Frontier I Colony` | 正文 `headquarters at …, L4` |
| `\FrontierOne` | `Frontier1` | 页脚 `SNRI Headquarters,…` |
| `\OrgTel` / `\OrgEmail` | `UC-001-7892` / `admin@snri-f91.uc` | 页脚 |

改完直接重新编译，**不用调整任何坐标**：文字长度变化由贴合逻辑自动吸收（见下）。

## 实现说明

**1. 为什么用 TikZ 绝对定位而不是常规排版**

原稿是一张设计好的信纸：外框、刻度线、双竖分隔线、每条信息下方的横线，位置都不可由流式排版推出。因此整页用一个 `tikzpicture[remember picture, overlay]` 覆盖在 A4 上，坐标系原点设在纸张左上角、单位 mm、y 轴向下，所有元素按原稿测量值直接落点。

**2. 两种文字落位方式**

- `\Stext{x}{y}{字号}{目标宽度}{内容}` —— 先把内容装进盒子量出自然宽度，再 `\scalebox` 横向缩放到目标宽度。这正是 HTML 版 `scaleX` 贴合的做法，作用是：**换词后行宽不变、版心不被撑破**。
- `\StextN{x}{y}{字号}{内容}` —— 不做横向缩放，按自然字宽排版，用于称呼、姓名、职务、城市这些长度差异大的行，避免被压扁或拉宽。

**3. 字重怎么还原的**

原稿有三档字重：粗体（Tel / Email / 抬头）、粗体加描边（`U.C.0114`、`APPOINTMENT LETTER`）、常规加细描边（左栏信息行、页脚机构名）。LaTeX 里用 `fontspec` 的 `FakeBold`（即 XeTeX 的 `embolden`）实现后两档，`snri_offer.sty` 中：

```latex
\newfontfamily\snriheavy{Arial}[BoldFont=Arial Bold, FakeBold=2.5]  % 粗 + 描边
\newfontfamily\snrimed{Arial}[FakeBold=0.3]                         % 常规 + 细描边
```

实测这三档与原 HTML 版的墨量误差分别约 +3.7%、+0.5%、+3%，肉眼几乎不可辨。

**4. 底纹与图形**

外框、刻度、所有横线与分隔线都保留在 `assets/paper.jpg` 里（与原 HTML 版同一张纸纹，1696 × 2400 等比铺满 A4），以保证「扫描件」的质感与线宽完全一致；4 枚 logo/签名以 PNG 按原坐标缩放放置。文字则是真正的矢量排版，因此 PDF 里的正文在任意缩放下都锐利、可复制。

> 若想要纯粹矢量、不依赖位图的版本，可把纸纹换成 TikZ 画的 `\draw` 线框（外框、19 条横向刻度、双竖线、各条横线位置都在 `snri_offer.sty` 的坐标体系里可以直接写出来），代价是会丢失原稿线上的轻微抖动。

## 与 HTML 版的对应关系

| HTML | LaTeX |
| --- | --- |
| `.page` 1696×2400 px 画布 + `zoom:.468` | A4 页面 + mm 坐标系（1 px ≈ 0.1238 mm） |
| 每个 `.t` 的 `data-x0/x1/y0/y1` | `\Stext` 的 `x` / `目标宽度` / `y`（基线） |
| `data-nat` | `\StextN` |
| `data-fs` | `\Stext` 的字号参数 |
| `-webkit-text-stroke` | `FakeBold`（embolden） |
| base64 内嵌图片 | `assets/` 下的独立文件 |

## 致谢

最后，向传奇**偶研彗星**——**噶斯巴尔·扎维·乌昂**以及传奇**高槻马士文**——**博多徽太郎**致敬：U149，启动！

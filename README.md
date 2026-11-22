# h5-stash

四个单文件、零外部依赖的 H5 作品，暂存在这里。

| 目录 | 作品 | 首屏 |
|---|---|---|
| [`peppa-family/`](peppa-family/) | 小猪佩奇 · 我们这一家 | ![佩奇](peppa-family/preview-hero.jpg) |
| [`bluey-family/`](bluey-family/) | 布鲁伊 · 一家四口（二年级八班 刘欣宁） | ![布鲁伊](bluey-family/preview-hero.jpg) |
| [`past-tense-lesson/`](past-tense-lesson/) | 英语语法 · 一般过去时 × 过去进行时（带朗读） | ![语法课](past-tense-lesson/preview-hero.jpg) |
| [`math-99/`](math-99/) | 数学 · 九九乘法大冒险（闯关 / 挑战 / 口诀地图 / 语音快答） | — |

## 预览

```bash
cd h5-stash
python3 -m http.server 8000
```

- 佩奇：http://localhost:8000/peppa-family/
- 布鲁伊：http://localhost:8000/bluey-family/
- 语法课：http://localhost:8000/past-tense-lesson/
- 乘法：http://localhost:8000/math-99/

也可以直接双击各目录下的 `index.html`（`file://` 下分享/返回按钮行为可能不完整）。

## 说明

- `peppa-family/`、`bluey-family/` 各自保留了原始 README 与首屏/长图预览。
- 已用 GitHub Actions 发布到 GitHub Pages：https://taotao1101012.github.io/h5-stash/

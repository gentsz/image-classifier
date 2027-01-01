# 看图识物 · 浏览器本地图像识别

一个纯静态单页网站：上传或拖入图片，浏览器本地加载 MobileNet 神经网络模型，判断图片最可能属于什么，并给出前五名预测与置信度。

图片不会上传到任何服务器，全部计算在访问者的浏览器里完成。

## 技术说明

- 模型：MobileNet v2（ImageNet 1000 类），通过 TensorFlow.js 在浏览器端推理
- 依赖来源：jsDelivr CDN（`@tensorflow/tfjs` + `@tensorflow-models/mobilenet`），带备用镜像
- 页面：单文件 `index.html`，CSS 与 JS 全部内联，无构建步骤
- 适配：桌面与手机均可使用，支持点击选择和拖拽上传

## 部署

仓库根目录即 GitHub Pages 站点根目录（`main` 分支 `/`），修改 `index.html` 后推送到 `main` 即可自动发布。

## 旧版说明

本仓库此前为 QuantScope ETF 看板，旧版代码已打标签 `etf-panel-final-20270101` 备份；需要找回时可执行：

```bash
git checkout etf-panel-final-20270101 -- .
```

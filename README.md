# Conjugueur PWA

支持法语（FR）与西班牙语（ES）的动词变位圆盘与盲测 PWA，支持离线使用与词库热更新。

## 目录结构

- `index.html`：主应用（启动自动拉取 `data/*.json`，并合并本地自定义词库）
- `data/verbs-fr.json`：法语词库
- `data/verbs-es.json`：西班牙语词库
- `sw.js`：Network-First 离线缓存（联网自动更新，断网自动回退缓存）
- `manifest.webmanifest` & `icons/`：iOS / Android 桌面图标与独立应用配置

## 日常更新词库

### 方式 A：编辑 JSON + 自动部署（推荐）
1. 将本目录推至 GitHub 仓库，并在 Cloudflare Pages 或 GitHub Pages 开启自动部署。
2. 需要加词时，直接编辑 `data/verbs-fr.json` 或 `data/verbs-es.json` 并提交即可。
3. 手机再次打开桌面图标会自动加载新词库（新加入 `"level": "B1"` 等级别会自动出现在筛选栏中）。

### 方式 B：手机 App 内临时导入
点击左下词库卡 → 右上角 `+` → 粘贴单条或多条动词 JSON → 点击「导入」即时生效，也可点击「导出」复制完整 JSON 贴回仓库。

## 动词 JSON 字段格式

法语示例（`verbs-fr.json`）：
```json
{
  "id": "comprendre",
  "inf": "comprendre",
  "zh": "理解",
  "level": "A2",
  "aux": "avoir",
  "pp": "compris",
  "femThird": false,
  "pres": ["comprends", "comprends", "comprend", "comprenons", "comprenez", "comprennent"],
  "imp": ["comprenais", "comprenais", "comprenait", "comprenions", "compreniez", "comprenaient"],
  "ex": {
    "present": ["la question.", "听懂了这个问题。"],
    "passe": ["tout de suite.", "马上就明白了。"],
    "imparfait": ["très bien.", "当时理解得很清楚。"]
  }
}
```

西语示例（`verbs-es.json`）：
```json
{
  "id": "entender",
  "inf": "entender",
  "zh": "理解",
  "level": "A2",
  "femThird": false,
  "pres": ["entiendo", "entiendes", "entiende", "entendemos", "entendéis", "entienden"],
  "past": ["entendí", "entendiste", "entendió", "entendimos", "entendisteis", "entendieron"],
  "imp": ["entendía", "entendías", "entendía", "entendíamos", "entendíais", "entendían"],
  "ex": {
    "present": ["la idea.", "理解这个想法。"],
    "passe": ["todo muy bien.", "全都听明白了。"],
    "imparfait": ["el problema.", "当时明白问题所在。"]
  }
}
```

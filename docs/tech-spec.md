# 技术规格说明 — 理想时钟

## 一、技术选型

| 项目 | 选择 | 原因 |
|------|------|------|
| 应用形式 | PWA（Progressive Web App） | 无需应用商店，通过浏览器安装到桌面 |
| 前端技术 | 纯 HTML + CSS + JS | 零依赖，单文件部署 |
| 数据存储 | localStorage | 与 Android SharedPreferences 等价 |
| 离线支持 | Service Worker | PWA 标准离线方案 |
| 构建工具 | 无 | 不引入任何构建流程 |

---

## 二、数据模型

### localStorage key: `ideal-clock-data`

```json
{
  "idealWakeH": 7,
  "idealWakeM": 0,
  "idealSleepH": 23,
  "idealSleepM": 0,
  "todayWakeTS": null,
  "idealFormatIdx": 0,
  "elapsedFormatIdx": 0
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| idealWakeH | number | 理想起床时 (0-23) |
| idealWakeM | number | 理想起床分 (0-59) |
| idealSleepH | number | 理想睡觉时 (0-23) |
| idealSleepM | number | 理想睡觉分 (0-59) |
| todayWakeTS | number\|null | 实际起床时间戳(ms)，null=等待起床 |
| idealFormatIdx | number | 理想时长的格式索引 (0/1/2) |
| elapsedFormatIdx | number | 已过时间的格式索引 (0/1/2) |

### 默认值

```json
{
  "idealWakeH": 7,
  "idealWakeM": 0,
  "idealSleepH": 23,
  "idealSleepM": 0,
  "todayWakeTS": null,
  "idealFormatIdx": 0,
  "elapsedFormatIdx": 0
}
```

---

## 三、核心算法

### 3.1 计算 T_ideal（理想一天总时长，单位分钟）

```
T_ideal = (idealSleepMinutes − idealWakeMinutes + 1440) % 1440
若结果 = 0，则取 1440

其中：
idealWakeMinutes = idealWakeH × 60 + idealWakeM
idealSleepMinutes = idealSleepH × 60 + idealSleepM
```

### 3.2 计算理想时钟时间

```
now = Date.now()
actualWakeTS = 存储的起床时间戳

// 构造与 actualWakeTS 同一天的理想起床时间戳
wakeDate = new Date(actualWakeTS)
idealWakeToday = new Date(wakeDate.getFullYear(), wakeDate.getMonth(), wakeDate.getDate(), idealWakeH, idealWakeM)

offset = actualWakeTS − idealWakeToday.getTime()   // 用户晚起/早起的偏移量(ms)
idealClock = new Date(now − offset)                  // 当前理想时钟时间

显示：idealClock.getHours():idealClock.getMinutes()（补零两位）
```

### 3.3 计算进度百分比

```
elapsed = now − actualWakeTS
total = T_ideal × 60 × 1000
progress = Math.min(100, elapsed / total × 100)
```

### 3.4 判断一天是否结束

```
now >= actualWakeTS + T_ideal × 60 × 1000
```

---

## 四、状态机

```
┌──────────────┐    点击【我起床了】    ┌──────────────┐
│  等待起床     │ ──────────────────→  │  正常计时     │
│  todayWakeTS  │                      │  todayWakeTS  │
│  = null       │ ←────────────────── │  = 时间戳     │
└──────────────┘   自动到期 / 手动睡觉  └──────────────┘
```

---

## 五、刷新机制

- `setInterval(updateUI, 60000)` — 每 60 秒刷新
- `document.addEventListener('visibilitychange', ...)` — 页面切回前台立即刷新
- 页面在后台时 `setInterval` 自然降频（浏览器行为）

---

## 六、PWA 配置

### manifest.json 关键字段

```json
{
  "name": "理想时钟",
  "short_name": "理想时钟",
  "start_url": "./index.html",
  "display": "standalone",
  "background_color": "#E8F4FD",
  "theme_color": "#7EC8E3"
}
```

### Service Worker

- 缓存策略：安装时缓存 index.html、manifest.json、图标
- 网络优先策略（Network First），网络失败时使用缓存

---

## 七、浏览器兼容

- 目标：Android 7.0+ Chrome（支持 Service Worker、localStorage、CSS Grid、CSS 变量）
- 不使用：ES Module、Optional Chaining、Nullish Coalescing（Android 7 的 Chrome 可能不支持）

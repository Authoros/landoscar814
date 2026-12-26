# 81/4 Vintage Cinema Scrapbook · 自动化演示与录制接口手册（Playwright + Remotion）

本文档整理了手账网站预留的自动化控制能力、稳定元素标识（`data-testid` / `data-demo-id`）、生命周期事件、动画参数与分层媒体资源清单，可直接配合 **Playwright** 录制高帧率交互画面，并在 **Remotion** 中进行分轨混音与局部放大剪辑。

> 本适配仅作用于底层接口与属性标注，不影响正常用户的视觉设计与交互体验，页面内无任何可见开发者控制面板。

## 1. URL 演示模式参数

通过 URL 查询参数即可进入干净可控的录制模式（不带参数访问时保持默认用户体验）：

| 参数 | 可选值 | 说明 | 
| ----- | ----- | ----- | 
| `demo` | `true` / `1` | 开启演示模式：挂载 `body.demo-mode`，自动屏蔽首屏启动提示浮窗 | 
| `year` | `2023` / `2024` / `2025` / `2026` | 指定首屏直达年份，跳过初始翻页动画 | 
| `hideHud` | `true`（或 `hud=false`） | 挂载 `body.demo-hide-hud`，隐藏左下角悬浮按钮、彩蛋说明与提示条 | 
| `mute` | `true`（或 `muted=true`） | 以静音状态启动，方便 Remotion 后期单独导入高码率音轨混音 | 
| `darkroom` | `true` | 以深夜暗房模式启动 | 
| `timeScale` | 正数（默认 `1`，别名 `speed`） | 全局缩放动画时长（例如 `0.5` 慢放、`2` 倍速） | 

**推荐录制启动 URL 示例：**

```
index.html?demo=true&year=2025&hideHud=true&mute=true

```

## 2. 核心可编程接口（`window.ScrapbookDemo`）

同时暴露别名 `window.__SCRAPBOOK_API__`。所有带过渡动画的方法均返回 `Promise`，可直接用 `await` 精准对齐时间轴。

### 2.1 翻页与全局状态

| 方法 | 参数 | 返回值 | 说明 | 
| ----- | ----- | ----- | ----- | 
| `turnPage(year, opts)` / `goToYear(year, opts)` | `year: '2023'|'2024'|'2025'|'2026'`，`opts?: { instant?: boolean, force?: boolean }` | `Promise<string>` | 翻至目标年份；`instant: true` 立即切换 | 
| `resetState(opts)` | `opts?: { year?, darkroom?, hideHud?, muted? }` | `Promise<boolean>` | 一键清空播放器、无线电、彩蛋与拖拽态并复位至目标年份 | 
| `setDarkroom(on)` | `on: boolean` | `void` | 切换深夜暗房氛围模式 | 
| `setAudioMuted(muted)` | `muted: boolean` | `boolean` | 静音/恢复页面音效与无线电 | 
| `setHudVisible(visible)` | `visible: boolean` | `boolean` | 动态显示或隐藏左下角控件栏 | 
| `setTimeScale(scale)` | `scale: number` | `number` | 动态调整全局动画倍速 | 
| `waitForEvent(name, timeoutMs)` | `name: string`，`timeoutMs?: number`（默认 `15000`） | `Promise<object>` | 等待指定自定义事件触发并返回 `event.detail` | 

### 2.2 照片、35mm 胶片与放映机

| 方法 | 参数 | 返回值 | 说明 | 
| ----- | ----- | ----- | ----- | 
| `pickupPhoto(reelKey)` | `reelKey: string`（如 `'reel25_01'`、`'reel25_05'`） | `boolean` | 拿起并浮起指定照片或胶片 | 
| `releasePhoto(reelKey?)` | `reelKey?: string` | `boolean` | 放下当前拿起的照片/胶片 | 
| `dragToProjector(reelKey, opts)` | `opts?: { durationMs?: number, autoPlay?: boolean }` | `Promise<boolean>` | 将照片/胶片化作 35mm 幻灯片沿贝塞尔弧线拖入放映机槽位；`autoPlay` 默认为 `true` | 
| `startProjector(reelKey)` | `reelKey: string` | `Promise<boolean>` | 直接将指定胶片插入放映机、点燃钨丝灯并弹出观片灯箱 | 
| `stopProjector()` / `closeVideoPlayer()` | 无 | `Promise<boolean>` | 熄灯并收起放映机与视频播放器 | 

### 2.3 Team Radio 与彩蛋

| 方法 | 参数 | 返回值 | 说明 | 
| ----- | ----- | ----- | ----- | 
| `playTeamRadio(id)` | `'2023-lando' | '2023-oscar' | '2024-lando' | '2024-oscar' | '2025-lando' | '2025-oscar'` | `boolean` | 播放对应年份与车手的真实 Team Radio 音频及动效 | 
| `stopTeamRadio()` | 无 | `void` | 停止所有正在播放的 Team Radio | 
| `triggerEasterEgg(id)` | `'2023-mcl60' | '2023-champagne' | '2024-fireworks' | '2024-confetti' | '2024-mcl38' | '2025-helmets' | '2025-podiums' | '2025-papaya-rules' | '2025-rivalry-trace'` | `boolean` | 触发指定彩蛋动画或 2025 十三站双领奖台复古展馆 | 
| `clearEasterEggs()` | 无 | `void` | 收起所有正在运行或展开的彩蛋层 | 

### 2.4 只读状态快照（`window.ScrapbookDemo.state`）

```
{
  demoMode: boolean;        // 是否处于 ?demo=true
  assetsReady: boolean;     // 所有图片与字体是否加载完成
  activeYear: string;       // 当前年份 ('2023' | '2024' | '2025' | '2026')
  darkroom: boolean;        // 是否开启暗房
  audioEnabled: boolean;    // 音效是否开启
  hudVisible: boolean;      // 左下角控件是否可见
  isTransitioning: boolean; // 是否处于翻页/放映机过渡中
  activeReel: string | null;// 当前正在放映的 reelKey
  projectorState: 'idle' | 'starting' | 'playing' | 'closing';
  activeRadio: string | null;
  timeScale: number;
}

```

## 3. 生命周期事件清单（`window` `CustomEvent`）

所有事件均通过 `window.addEventListener(eventName, handler)` 监听，且 `detail` 中自动附带 `timestamp`：

| 事件名 | 触发时机 | `event.detail` 字段 | 
| ----- | ----- | ----- | 
| `scrapbook:assets-ready` | 所有 `<img>` 与网页字体加载完成（同时写入 `html[data-assets-ready="true"]`） | `{ year, demoMode, imageCount }` | 
| `scrapbook:page-turn-start` | 翻页动作开始 | `{ from, to }` | 
| `scrapbook:page-turn-complete` | 翻页过渡完成、新跨页就绪 | `{ year, from, instant }` | 
| `scrapbook:photo-pickup` | 照片或胶片被拿起 | `{ reelKey, testId }` | 
| `scrapbook:photo-release` | 照片或胶片被放下 | `{ reelKey }` | 
| `scrapbook:drag-complete` | 35mm 幻灯片抵达放映机亮槽 | `{ reelKey }` | 
| `scrapbook:projector-start` | 放映机开始进片与点火 | `{ reelKey }` | 
| `scrapbook:projector-ready` | 放映机启动完毕、光束稳定 | `{ reelKey, embedUrl }` | 
| `scrapbook:video-play` | 视频播放器挂载并开始放映 | `{ reelKey, embedUrl, title }` | 
| `scrapbook:video-iframe-loaded` | 视频 `iframe` 加载完成 | `{ reelKey, embedUrl }` | 
| `scrapbook:video-close` | 放映机熄灯、视频播放器关闭完毕 | `{ reelKey }` | 
| `scrapbook:radio-play` | Team Radio 开始播放 | `{ id, year, driver, assetPath }` | 
| `scrapbook:radio-end` | Team Radio 播放结束或被停止 | `{ id }` | 
| `scrapbook:easter-egg` | 彩蛋或领奖台展板被触发 | `{ id, active }` | 
| `scrapbook:state-reset` | `resetState()` 完成复位 | `{ year }` | 

## 4. 集中动画配置与分离媒体资源表

### 4.1 动画参数（`window.SCRAPBOOK_MOTION` 与 `:root` CSS 变量）

| 配置项 | 默认值 | 对应 CSS 变量 | 用途 | 
| ----- | ----- | ----- | ----- | 
| `durations.pageFlipMs` | `520` ms | `--dur-page-flip` | 完整翻页动画时长 | 
| `durations.pageSwapMs` | `240` ms | `--dur-page-swap` | 翻页中点切换跨页 DOM 的时机 | 
| `durations.photoLiftMs` | `340` ms | `--dur-photo-lift` | 照片拿起/悬停浮起时长 | 
| `durations.dragFlightMs` | `680` ms | `--dur-drag-flight` | 幻灯片飞入放映机槽位的弧线飞行时长 | 
| `durations.slideAlignMs` | `230` ms | `--dur-slide-align` | 幻灯片对准铜槽口时长 | 
| `durations.slideDropMs` | `260` ms | `--dur-slide-drop` | 幻灯片落入槽内时长 | 
| `durations.lampIgnitionMs` | `300` ms | `--dur-lamp-ignition` | 钨丝灯点燃光晕时长 | 
| `durations.lampShutdownMs` | `380` ms | `--dur-lamp-shutdown` | 熄灯收起播放器主体时长 | 
| `durations.lampCooldownMs` | `560` ms | `--dur-lamp-cooldown` | 熄灯收尾冷却完成时长 | 
| `easing.editorial` | `cubic-bezier(0.22, 1, 0.36, 1)` | `--ease-editorial` | 主视觉缓动曲线 | 

### 4.2 媒体资源分层索引（`window.SCRAPBOOK_ASSETS`）

为方便 Remotion 后期单独混音与局部放大，媒体资源按四类独立索引，并保留高分辨率原始素材引用：

* `SCRAPBOOK_ASSETS.sfx`：F1 引擎声（`audio/f1_roar_opt.mp3`）及全部 Web Audio 合成音效函数索引（翻页、纸张、放映机卡扣、熄灯、开香槟、烟花、头盔碰撞、领奖台印章）。

* `SCRAPBOOK_ASSETS.teamRadio`：2023 / 2024 / 2025 共 6 条车手原声无线电路径、对应 `<audio>` 元素 ID、触发按钮 `testId` 及 2025 原始未压缩音轨引用（`hiResSource`）。

* `SCRAPBOOK_ASSETS.videos`：全站 18 条 `REELS` 的编号、标题、横竖屏方向与独立视频嵌入地址。

* `SCRAPBOOK_ASSETS.images`：放映机、幻灯片框、2025 全部高清人物抠图/底图/火漆印/电台贴纸，以及 13 站双领奖台贴纸目录与高分辨率原图目录索引。

## 5. 稳定元素标识清单（`data-testid` / `data-demo-id`）

页面内共 61 个核心结构与可交互节点均已同时标注 `data-testid` 与 `data-demo-id`，可直接通过 Playwright `page.getByTestId('...')` 定位：

### 5.1 书本主体、年份标签与翻页区

| `data-testid` | 说明 | 
| ----- | ----- | 
| `book-cover` | 书本主舞台容器（`#book-stage`） | 
| `page-turn-layer` | 3D 翻页过渡层（`#page-flip-sheet`） | 
| `spread-2023` / `spread-2024` / `spread-2025` / `spread-2026` | 四年跨页容器 | 
| `year-tab-2023` / `year-tab-2024` / `year-tab-2025` / `year-tab-2026` | 右侧 4 枚布面年份耳标 | 
| `page-turn-prev-2024` | 2024 页返回 2023 的翻页按钮 | 

### 5.2 可交互照片与电影胶片（共 18 组）

| 年份 | `data-testid` | 对应 `reelKey` | 内容 | 
| ----- | ----- | ----- | ----- | 
| 2023 | `photo-2023-01` \~ `photo-2023-04` | `reel01` \~ `reel04` | 2023 跨页 4 组可交互照片 | 
| 2023 | `film-2023-05` | `reel05` | 2023 电影胶片条 | 
| 2024 | `photo-2024-01` \~ `photo-2024-06` | `reel24_01` \~ `reel24_06` | 2024 跨页 6 组可交互照片 | 
| 2025 | `photo-2025-01` | `reel25_01` | 2025 阿布扎比中央拥抱主视觉 | 
| 2025 | `photo-2025-02` | `reel25_02` | 2025 巴林发布会双人 | 
| 2025 | `photo-2025-03` | `reel25_03` | 2025 摩纳哥露台双人 | 
| 2025 | `photo-2025-04` | `reel25_04` | 2025 巴塞罗那坐姿双人 | 
| 2025 | `film-2025-05` | `reel25_05` | 2025 单格 35mm 黑白胶片底片 | 
| 2025 | `photo-2025-06` | `reel25_06` | 2025 卡塔尔夜赛握手 | 
| 2025 | `photo-2025-07` | `reel25_07` | 2025 年终颁奖典礼西装合照 | 

### 5.3 Team Radio 人物贴纸 / 头盔

| `data-testid` | 说明 | 
| ----- | ----- | 
| `radio-2023-lando` / `radio-2023-oscar` | 2023 铃鹿 `#4` / `#81` 头盔无线电 | 
| `radio-2024-lando` / `radio-2024-oscar` | 2024 阿布扎比 WCC `#4` / `#81` 人物贴纸无线电 | 
| `radio-2025-lando` / `radio-2025-oscar` | 2025 阿布扎比赛后 `#4` / `#81` 水彩人物贴纸无线电 | 

### 5.4 放映机、幻灯片与视频播放器

| `data-testid` | 说明 | 
| ----- | ----- | 
| `drag-film-slide` | 拖拽中的 35mm 复古纸框幻灯片 | 
| `projector` | 右下角 1960s 深绿黄铜 35mm 放映机主体 | 
| `projector-dropzone` | 放映机顶部亮槽投放感应区 | 
| `video-player` | 观片灯箱 / 投影幕布主容器 | 
| `video-player-viewport` | 视频播放器内容视口 | 
| `video-player-iframe` | 动态挂载的视频 `<iframe>` | 
| `video-close-btn` | 「熄灯收起」关闭按钮 | 
| `video-backdrop` | 暗房遮罩背景（点击亦可熄灯收起） | 

### 5.5 彩蛋、展馆与悬浮控件

| 分类 | `data-testid` | 
| ----- | ----- | 
| 2023 彩蛋 | `easter-2023-mcl60`、`easter-2023-wax` | 
| 2024 彩蛋 | `easter-2024-fireworks`、`easter-2024-confetti`、`easter-2024-mcl38`、`easter-2024-wax` | 
| 2025 彩蛋与展馆 | `easter-2025-helmets`、`easter-2025-podium-stamp`、`exhibition-2025-podiums`、`exhibition-2025-close-btn`、`easter-2025-papaya-rules`、`easter-2025-rivalry-trace`、`easter-2025-wax` | 
| 左下角控件 | `hud-controls`、`hud-audio-toggle`、`hud-darkroom-toggle`、`hud-guide-toggle`、`hud-guide-popover`、`hud-toast` | 

## 6. Playwright 自动化分镜示例

```
import { test } from '@playwright/test';

test('record 81/4 scrapbook promo sequence', async ({ page }) => {
  await page.setViewportSize({ width: 1920, height: 1080 });
  await page.goto('http://localhost:4173/index.html?demo=true&year=2023&hideHud=true&mute=true');

  // 1. 等待所有高清图与字体完全就绪
  await page.waitForSelector('html[data-assets-ready="true"]');

  // 2. 翻页至 2025 跨页并等待翻页完成
  await page.evaluate(() => window.ScrapbookDemo.turnPage('2025'));

  // 3. 播放 2025 #81 Team Radio 贴纸动效
  await page.evaluate(() => window.ScrapbookDemo.playTeamRadio('2025-oscar'));
  await page.waitForTimeout(2200);
  await page.evaluate(() => window.ScrapbookDemo.stopTeamRadio());

  // 4. 拿起 35mm 黑白胶片并拖入放映机启动放映
  await page.evaluate(() => window.ScrapbookDemo.dragToProjector('reel25_05'));
  await page.waitForTimeout(3000);

  // 5. 熄灯收起播放器并展开 13 站双领奖台展馆
  await page.evaluate(() => window.ScrapbookDemo.closeVideoPlayer());
  await page.evaluate(() => window.ScrapbookDemo.triggerEasterEgg('2025-podiums'));
});

```
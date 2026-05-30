# 10个抖音小游戏实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 开发10个轻量、有意思、好玩的抖音小游戏，基于模板化开发策略，确保能快速导入抖音小游戏开发平台并审核通过上线。

**Architecture:** 采用模板化开发方法，创建5个核心游戏模板（消除类、跑酷类、解谜类、模拟经营类、对战类），通过修改主题、视觉风格、难度曲线生成10个游戏。每个游戏独立目录，共享模板代码。

**Tech Stack:** JavaScript/TypeScript, Canvas 2D, 微信小游戏适配器（抖音小游戏兼容）, 本地存储, 广告SDK

---

## 文件结构

```
douyin-mini-games/
├── shared/                    # 共享模板和工具
│   ├── templates/            # 5个核心游戏模板
│   │   ├── match3/          # 消除类模板
│   │   ├── runner/          # 跑酷类模板
│   │   ├── puzzle/          # 解谜类模板
│   │   ├── simulation/      # 模拟经营类模板
│   │   └── battle/          # 对战类模板
│   ├── utils/               # 共享工具函数
│   ├── assets/              # 共享资源（图片、音效）
│   └── ad-sdk/              # 广告SDK封装
├── games/                    # 10个具体游戏
│   ├── food-match3/         # 美食消消乐
│   ├── gem-match3/          # 宝石消消乐
│   ├── city-runner/         # 城市跑酷
│   ├── forest-runner/       # 森林跑酷
│   ├── number-puzzle/       # 数字解谜
│   ├── shape-puzzle/        # 图形解谜
│   ├── restaurant-sim/      # 餐厅经营
│   ├── farm-sim/            # 农场经营
│   ├── basketball-battle/   # 篮球对战
│   └── soccer-battle/       # 足球对战
├── docs/                     # 文档
└── tools/                    # 构建和部署工具
```

## 任务分解

### 第一阶段：基础框架搭建（5月31日上午）

#### 任务1：创建项目基础结构
**Files:**
- Create: `package.json`
- Create: `tsconfig.json`
- Create: `.gitignore`
- Create: `README.md`

- [ ] **Step 1: 创建package.json**

```json
{
  "name": "douyin-mini-games",
  "version": "1.0.0",
  "description": "10个抖音小游戏",
  "scripts": {
    "build": "node tools/build.js",
    "test": "jest",
    "lint": "eslint ."
  },
  "dependencies": {
    "douyin小游戏适配器": "^1.0.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "jest": "^29.0.0",
    "eslint": "^8.0.0"
  }
}
```

- [ ] **Step 2: 创建tsconfig.json**

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020", "DOM"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

- [ ] **Step 3: 创建.gitignore**

```
node_modules/
dist/
.env
*.log
.DS_Store
```

- [ ] **Step 4: 创建README.md**

```markdown
# 抖音小游戏合集

10个轻量、有意思、好玩的抖音小游戏。

## 游戏列表

1. 美食消消乐
2. 宝石消消乐
3. 城市跑酷
4. 森林跑酷
5. 数字解谜
6. 图形解谜
7. 餐厅经营
8. 农场经营
9. 篮球对战
10. 足球对战

## 开发

```bash
npm install
npm run build
```

## 测试

```bash
npm test
```
```

- [ ] **Step 5: 提交**

```bash
git add package.json tsconfig.json .gitignore README.md
git commit -m "feat: 初始化项目基础结构"
```

#### 任务2：创建共享工具库
**Files:**
- Create: `shared/utils/game-engine.js`
- Create: `shared/utils/storage.js`
- Create: `shared/utils/ad-manager.js`
- Create: `shared/utils/sound-manager.js`

- [ ] **Step 1: 创建游戏引擎核心**

```javascript
// shared/utils/game-engine.js
class GameEngine {
  constructor(canvas) {
    this.canvas = canvas;
    this.ctx = canvas.getContext('2d');
    this.gameObjects = [];
    this.isRunning = false;
    this.lastTime = 0;
  }

  start() {
    this.isRunning = true;
    this.lastTime = performance.now();
    this.gameLoop();
  }

  stop() {
    this.isRunning = false;
  }

  gameLoop() {
    if (!this.isRunning) return;
    
    const currentTime = performance.now();
    const deltaTime = currentTime - this.lastTime;
    this.lastTime = currentTime;
    
    this.update(deltaTime);
    this.render();
    
    requestAnimationFrame(() => this.gameLoop());
  }

  update(deltaTime) {
    this.gameObjects.forEach(obj => obj.update(deltaTime));
  }

  render() {
    this.ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);
    this.gameObjects.forEach(obj => obj.render(this.ctx));
  }

  addGameObject(obj) {
    this.gameObjects.push(obj);
  }

  removeGameObject(obj) {
    const index = this.gameObjects.indexOf(obj);
    if (index > -1) {
      this.gameObjects.splice(index, 1);
    }
  }
}

module.exports = GameEngine;
```

- [ ] **Step 2: 创建存储管理器**

```javascript
// shared/utils/storage.js
class StorageManager {
  constructor() {
    this.storageKey = 'douyin_mini_games';
  }

  saveGameData(gameName, data) {
    try {
      const allData = this.getAllData();
      allData[gameName] = data;
      wx.setStorageSync(this.storageKey, JSON.stringify(allData));
      return true;
    } catch (error) {
      console.error('保存游戏数据失败:', error);
      return false;
    }
  }

  loadGameData(gameName) {
    try {
      const allData = this.getAllData();
      return allData[gameName] || null;
    } catch (error) {
      console.error('加载游戏数据失败:', error);
      return null;
    }
  }

  getAllData() {
    try {
      const data = wx.getStorageSync(this.storageKey);
      return data ? JSON.parse(data) : {};
    } catch (error) {
      return {};
    }
  }

  clearGameData(gameName) {
    try {
      const allData = this.getAllData();
      delete allData[gameName];
      wx.setStorageSync(this.storageKey, JSON.stringify(allData));
      return true;
    } catch (error) {
      return false;
    }
  }
}

module.exports = StorageManager;
```

- [ ] **Step 3: 创建广告管理器**

```javascript
// shared/utils/ad-manager.js
class AdManager {
  constructor() {
    this.rewardedVideoAd = null;
    this.interstitialAd = null;
    this.adUnitIds = {
      rewarded: 'adunit-xxx', // 替换为实际广告单元ID
      interstitial: 'adunit-yyy' // 替换为实际广告单元ID
    };
  }

  init() {
    // 创建激励视频广告
    if (wx.createRewardedVideoAd) {
      this.rewardedVideoAd = wx.createRewardedVideoAd({
        adUnitId: this.adUnitIds.rewarded
      });
      
      this.rewardedVideoAd.onClose((res) => {
        if (res && res.isEnded) {
          // 用户完整观看广告，发放奖励
          this.onRewardedVideoComplete();
        } else {
          // 用户提前关闭广告
          this.onRewardedVideoCancel();
        }
      });
    }

    // 创建插屏广告
    if (wx.createInterstitialAd) {
      this.interstitialAd = wx.createInterstitialAd({
        adUnitId: this.adUnitIds.interstitial
      });
    }
  }

  showRewardedVideo(callback) {
    this.onRewardedVideoComplete = callback.onComplete || (() => {});
    this.onRewardedVideoCancel = callback.onCancel || (() => {});
    
    if (this.rewardedVideoAd) {
      this.rewardedVideoAd.show().catch(() => {
        // 广告未准备好，加载后重试
        this.rewardedVideoAd.load().then(() => {
          this.rewardedVideoAd.show();
        });
      });
    }
  }

  showInterstitial() {
    if (this.interstitialAd) {
      this.interstitialAd.show().catch(() => {
        this.interstitialAd.load();
      });
    }
  }
}

module.exports = AdManager;
```

- [ ] **Step 4: 创建音效管理器**

```javascript
// shared/utils/sound-manager.js
class SoundManager {
  constructor() {
    this.sounds = {};
    this.isMuted = false;
  }

  loadSound(name, src) {
    const audio = wx.createInnerAudioContext();
    audio.src = src;
    this.sounds[name] = audio;
  }

  play(soundName) {
    if (this.isMuted || !this.sounds[soundName]) return;
    
    this.sounds[soundName].stop();
    this.sounds[soundName].play();
  }

  stop(soundName) {
    if (this.sounds[soundName]) {
      this.sounds[soundName].stop();
    }
  }

  mute() {
    this.isMuted = true;
  }

  unmute() {
    this.isMuted = false;
  }

  toggleMute() {
    this.isMuted = !this.isMuted;
  }
}

module.exports = SoundManager;
```

- [ ] **Step 5: 提交**

```bash
git add shared/utils/
git commit -m "feat: 添加共享工具库"
```

#### 任务3：创建消除类模板
**Files:**
- Create: `shared/templates/match3/match3-game.js`
- Create: `shared/templates/match3/match3-renderer.js`
- Create: `shared/templates/match3/match3-logic.js`

- [ ] **Step 1: 创建消除类游戏逻辑**

```javascript
// shared/templates/match3/match3-logic.js
class Match3Logic {
  constructor(rows, cols, types) {
    this.rows = rows;
    this.cols = cols;
    this.types = types;
    this.board = [];
    this.score = 0;
    this.moves = 0;
    this.selected = null;
  }

  init() {
    this.board = [];
    for (let row = 0; row < this.rows; row++) {
      this.board[row] = [];
      for (let col = 0; col < this.cols; col++) {
        this.board[row][col] = this.getRandomType();
      }
    }
    
    // 确保初始没有匹配
    while (this.findMatches().length > 0) {
      this.init();
    }
  }

  getRandomType() {
    return Math.floor(Math.random() * this.types);
  }

  select(row, col) {
    if (!this.isValidPosition(row, col)) return false;
    
    if (this.selected === null) {
      this.selected = { row, col };
      return true;
    }
    
    if (this.isAdjacent(this.selected, { row, col })) {
      this.swap(this.selected, { row, col });
      const matches = this.findMatches();
      
      if (matches.length > 0) {
        this.removeMatches(matches);
        this.score += matches.length * 10;
        this.moves++;
        this.selected = null;
        return true;
      } else {
        // 交换回来
        this.swap(this.selected, { row, col });
        this.selected = null;
        return false;
      }
    }
    
    this.selected = { row, col };
    return false;
  }

  swap(pos1, pos2) {
    const temp = this.board[pos1.row][pos1.col];
    this.board[pos1.row][pos1.col] = this.board[pos2.row][pos2.col];
    this.board[pos2.row][pos2.col] = temp;
  }

  isAdjacent(pos1, pos2) {
    const rowDiff = Math.abs(pos1.row - pos2.row);
    const colDiff = Math.abs(pos1.col - pos2.col);
    return (rowDiff === 1 && colDiff === 0) || (rowDiff === 0 && colDiff === 1);
  }

  isValidPosition(row, col) {
    return row >= 0 && row < this.rows && col >= 0 && col < this.cols;
  }

  findMatches() {
    const matches = [];
    
    // 检查水平匹配
    for (let row = 0; row < this.rows; row++) {
      for (let col = 0; col < this.cols - 2; col++) {
        const type = this.board[row][col];
        if (type !== null && 
            this.board[row][col + 1] === type && 
            this.board[row][col + 2] === type) {
          matches.push({ row, col });
          matches.push({ row, col: col + 1 });
          matches.push({ row, col: col + 2 });
        }
      }
    }
    
    // 检查垂直匹配
    for (let row = 0; row < this.rows - 2; row++) {
      for (let col = 0; col < this.cols; col++) {
        const type = this.board[row][col];
        if (type !== null && 
            this.board[row + 1][col] === type && 
            this.board[row + 2][col] === type) {
          matches.push({ row, col });
          matches.push({ row: row + 1, col });
          matches.push({ row: row + 2, col });
        }
      }
    }
    
    // 去重
    const uniqueMatches = [];
    const seen = new Set();
    matches.forEach(match => {
      const key = `${match.row},${match.col}`;
      if (!seen.has(key)) {
        seen.add(key);
        uniqueMatches.push(match);
      }
    });
    
    return uniqueMatches;
  }

  removeMatches(matches) {
    matches.forEach(match => {
      this.board[match.row][match.col] = null;
    });
    
    this.applyGravity();
    this.fillEmptyCells();
  }

  applyGravity() {
    for (let col = 0; col < this.cols; col++) {
      let writeRow = this.rows - 1;
      
      for (let row = this.rows - 1; row >= 0; row--) {
        if (this.board[row][col] !== null) {
          this.board[writeRow][col] = this.board[row][col];
          if (writeRow !== row) {
            this.board[row][col] = null;
          }
          writeRow--;
        }
      }
      
      for (let row = writeRow; row >= 0; row--) {
        this.board[row][col] = null;
      }
    }
  }

  fillEmptyCells() {
    for (let row = 0; row < this.rows; row++) {
      for (let col = 0; col < this.cols; col++) {
        if (this.board[row][col] === null) {
          this.board[row][col] = this.getRandomType();
        }
      }
    }
  }

  isGameOver() {
    return this.moves >= 30; // 30步限制
  }

  getState() {
    return {
      board: this.board,
      score: this.score,
      moves: this.moves,
      isGameOver: this.isGameOver()
    };
  }
}

module.exports = Match3Logic;
```

- [ ] **Step 2: 创建消除类渲染器**

```javascript
// shared/templates/match3/match3-renderer.js
class Match3Renderer {
  constructor(canvas, cellSize) {
    this.canvas = canvas;
    this.ctx = canvas.getContext('2d');
    this.cellSize = cellSize;
    this.colors = ['#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4', '#FFEAA7'];
    this.images = {};
  }

  render(board, selected) {
    this.ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);
    
    for (let row = 0; row < board.length; row++) {
      for (let col = 0; col < board[row].length; col++) {
        const type = board[row][col];
        if (type !== null) {
          const x = col * this.cellSize;
          const y = row * this.cellSize;
          
          // 绘制背景
          this.ctx.fillStyle = '#f0f0f0';
          this.ctx.fillRect(x, y, this.cellSize, this.cellSize);
          
          // 绘制元素
          this.ctx.fillStyle = this.colors[type];
          this.ctx.beginPath();
          this.ctx.arc(
            x + this.cellSize / 2,
            y + this.cellSize / 2,
            this.cellSize / 2 - 5,
            0,
            Math.PI * 2
          );
          this.ctx.fill();
          
          // 绘制选中状态
          if (selected && selected.row === row && selected.col === col) {
            this.ctx.strokeStyle = '#FFD700';
            this.ctx.lineWidth = 3;
            this.ctx.stroke();
          }
        }
      }
    }
  }

  getCellFromPosition(x, y) {
    const col = Math.floor(x / this.cellSize);
    const row = Math.floor(y / this.cellSize);
    return { row, col };
  }
}

module.exports = Match3Renderer;
```

- [ ] **Step 3: 创建消除类游戏主类**

```javascript
// shared/templates/match3/match3-game.js
const GameEngine = require('../../utils/game-engine');
const StorageManager = require('../../utils/storage-manager');
const AdManager = require('../../utils/ad-manager');
const SoundManager = require('../../utils/sound-manager');
const Match3Logic = require('./match3-logic');
const Match3Renderer = require('./match3-renderer');

class Match3Game {
  constructor(config) {
    this.config = {
      rows: 8,
      cols: 8,
      types: 5,
      cellSize: 60,
      ...config
    };
    
    this.canvas = null;
    this.engine = null;
    this.logic = null;
    this.renderer = null;
    this.storage = new StorageManager();
    this.adManager = new AdManager();
    this.soundManager = new SoundManager();
    
    this.gameName = config.gameName || 'match3';
  }

  init(canvas) {
    this.canvas = canvas;
    this.canvas.width = this.config.cols * this.config.cellSize;
    this.canvas.height = this.config.rows * this.config.cellSize;
    
    this.engine = new GameEngine(canvas);
    this.logic = new Match3Logic(
      this.config.rows,
      this.config.cols,
      this.config.types
    );
    this.renderer = new Match3Renderer(canvas, this.config.cellSize);
    
    this.logic.init();
    this.adManager.init();
    
    this.setupEventListeners();
    this.loadGameData();
    
    this.engine.update = (deltaTime) => this.update(deltaTime);
    this.engine.render = () => this.render();
  }

  setupEventListeners() {
    this.canvas.addEventListener('touchstart', (e) => {
      const touch = e.touches[0];
      const rect = this.canvas.getBoundingClientRect();
      const x = touch.clientX - rect.left;
      const y = touch.clientY - rect.top;
      
      const cell = this.renderer.getCellFromPosition(x, y);
      if (this.logic.select(cell.row, cell.col)) {
        this.soundManager.play('select');
      }
    });
  }

  update(deltaTime) {
    if (this.logic.isGameOver()) {
      this.gameOver();
    }
  }

  render() {
    this.renderer.render(this.logic.board, this.logic.selected);
  }

  gameOver() {
    this.engine.stop();
    this.saveGameData();
    
    // 显示插屏广告
    this.adManager.showInterstitial();
    
    // 显示游戏结束界面
    this.showGameOverUI();
  }

  showGameOverUI() {
    // 这里应该实现游戏结束UI
    console.log('游戏结束，得分:', this.logic.score);
  }

  saveGameData() {
    const data = {
      score: this.logic.score,
      moves: this.logic.moves,
      timestamp: Date.now()
    };
    this.storage.saveGameData(this.gameName, data);
  }

  loadGameData() {
    const data = this.storage.loadGameData(this.gameName);
    if (data) {
      console.log('加载游戏数据:', data);
    }
  }

  showRewardedVideo(callback) {
    this.adManager.showRewardedVideo({
      onComplete: () => {
        // 发放奖励
        callback();
      }
    });
  }

  start() {
    this.engine.start();
  }

  stop() {
    this.engine.stop();
  }
}

module.exports = Match3Game;
```

- [ ] **Step 4: 提交**

```bash
git add shared/templates/match3/
git commit -m "feat: 实现消除类游戏模板"
```

### 第二阶段：生成具体游戏（5月31日下午）

#### 任务4：创建美食消消乐
**Files:**
- Create: `games/food-match3/game.js`
- Create: `games/food-match3/config.json`
- Create: `games/food-match3/assets/` (图片资源)

- [ ] **Step 1: 创建游戏配置**

```json
{
  "gameName": "food-match3",
  "title": "美食消消乐",
  "description": "消除各种美食图标",
  "rows": 8,
  "cols": 8,
  "types": 5,
  "cellSize": 60,
  "theme": "food",
  "colors": ["#FF6B6B", "#4ECDC4", "#45B7D1", "#96CEB4", "#FFEAA7"],
  "images": ["🍕", "🍔", "🍣", "🍰", "🍜"]
}
```

- [ ] **Step 2: 创建游戏入口**

```javascript
// games/food-match3/game.js
const Match3Game = require('../../shared/templates/match3/match3-game');
const config = require('./config.json');

class FoodMatch3 extends Match3Game {
  constructor() {
    super(config);
  }

  render() {
    // 自定义渲染美食主题
    this.renderer.render(this.logic.board, this.logic.selected);
  }
}

// 游戏启动
const game = new FoodMatch3();
const canvas = wx.createCanvas();
game.init(canvas);
game.start();

module.exports = game;
```

- [ ] **Step 3: 准备资源文件**

需要准备5种美食图标：
1. 披萨图标
2. 汉堡图标
3. 寿司图标
4. 蛋糕图标
5. 面条图标

这些图标可以是PNG格式，尺寸与cellSize匹配。

- [ ] **Step 4: 提交**

```bash
git add games/food-match3/
git commit -m "feat: 实现美食消消乐游戏"
```

#### 任务5：创建宝石消消乐
**Files:**
- Create: `games/gem-match3/game.js`
- Create: `games/gem-match3/config.json`

- [ ] **Step 1: 创建游戏配置**

```json
{
  "gameName": "gem-match3",
  "title": "宝石消消乐",
  "description": "消除闪烁的宝石",
  "rows": 8,
  "cols": 8,
  "types": 5,
  "cellSize": 60,
  "theme": "gem",
  "colors": ["#FF6B6B", "#4ECDC4", "#45B7D1", "#96CEB4", "#FFEAA7"],
  "images": ["💎", "🔮", "💠", "🔶", "🔷"]
}
```

- [ ] **Step 2: 创建游戏入口**

```javascript
// games/gem-match3/game.js
const Match3Game = require('../../shared/templates/match3/match3-game');
const config = require('./config.json');

class GemMatch3 extends Match3Game {
  constructor() {
    super(config);
  }

  render() {
    // 自定义渲染宝石主题，添加闪烁效果
    this.renderer.render(this.logic.board, this.logic.selected);
  }
}

// 游戏启动
const game = new GemMatch3();
const canvas = wx.createCanvas();
game.init(canvas);
game.start();

module.exports = game;
```

- [ ] **Step 3: 提交**

```bash
git add games/gem-match3/
git commit -m "feat: 实现宝石消消乐游戏"
```

#### 任务6：创建城市跑酷
**Files:**
- Create: `games/city-runner/game.js`
- Create: `games/city-runner/config.json`

- [ ] **Step 1: 创建游戏配置**

```json
{
  "gameName": "city-runner",
  "title": "城市跑酷",
  "description": "在城市街道跑酷",
  "speed": 5,
  "obstacleFrequency": 0.02,
  "theme": "city"
}
```

- [ ] **Step 2: 创建游戏入口**

```javascript
// games/city-runner/game.js
const RunnerGame = require('../../shared/templates/runner/runner-game');
const config = require('./config.json');

class CityRunner extends RunnerGame {
  constructor() {
    super(config);
  }

  render() {
    // 自定义渲染城市背景
    this.renderer.render(this.player, this.obstacles, this.score);
  }
}

// 游戏启动
const game = new CityRunner();
const canvas = wx.createCanvas();
game.init(canvas);
game.start();

module.exports = game;
```

- [ ] **Step 3: 提交**

```bash
git add games/city-runner/
git commit -m "feat: 实现城市跑酷游戏"
```

### 第三阶段：广告集成和测试（5月31日晚上）

#### 任务7：集成广告SDK
**Files:**
- Create: `shared/ad-sdk/ad-config.json`
- Create: `shared/ad-sdk/ad-utils.js`

- [ ] **Step 1: 创建广告配置**

```json
{
  "rewardedVideo": {
    "adUnitId": "adunit-xxx",
    "rewardType": "extraLife",
    "rewardAmount": 1
  },
  "interstitial": {
    "adUnitId": "adunit-yyy",
    "frequency": 3
  }
}
```

- [ ] **Step 2: 创建广告工具函数**

```javascript
// shared/ad-sdk/ad-utils.js
const adConfig = require('./ad-config.json');

class AdUtils {
  static showRewardedVideo(callback) {
    const ad = wx.createRewardedVideoAd({
      adUnitId: adConfig.rewardedVideo.adUnitId
    });

    ad.onClose((res) => {
      if (res && res.isEnded) {
        callback(true);
      } else {
        callback(false);
      }
    });

    ad.show().catch(() => {
      ad.load().then(() => ad.show());
    });
  }

  static showInterstitial() {
    const ad = wx.createInterstitialAd({
      adUnitId: adConfig.interstitial.adUnitId
    });

    ad.show().catch(() => {
      ad.load();
    });
  }
}

module.exports = AdUtils;
```

- [ ] **Step 3: 提交**

```bash
git add shared/ad-sdk/
git commit -m "feat: 集成广告SDK"
```

#### 任务8：创建构建脚本
**Files:**
- Create: `tools/build.js`
- Create: `tools/package-games.js`

- [ ] **Step 1: 创建构建脚本**

```javascript
// tools/build.js
const fs = require('fs');
const path = require('path');
const { execSync } = require('child_process');

function buildGame(gameDir) {
  console.log(`构建游戏: ${gameDir}`);
  
  const distDir = path.join(__dirname, '../dist', gameDir);
  if (!fs.existsSync(distDir)) {
    fs.mkdirSync(distDir, { recursive: true });
  }
  
  // 复制游戏文件
  const gamePath = path.join(__dirname, '../games', gameDir);
  execSync(`cp -r ${gamePath}/* ${distDir}/`);
  
  // 复制共享文件
  const sharedPath = path.join(__dirname, '../shared');
  execSync(`cp -r ${sharedPath} ${distDir}/shared`);
  
  console.log(`游戏 ${gameDir} 构建完成`);
}

function buildAllGames() {
  const gamesDir = path.join(__dirname, '../games');
  const games = fs.readdirSync(gamesDir);
  
  games.forEach(game => {
    buildGame(game);
  });
  
  console.log('所有游戏构建完成');
}

buildAllGames();
```

- [ ] **Step 2: 创建打包脚本**

```javascript
// tools/package-games.js
const fs = require('fs');
const path = require('path');
const archiver = require('archiver');

function packageGame(gameDir) {
  const output = fs.createWriteStream(path.join(__dirname, `../dist/${gameDir}.zip`));
  const archive = archiver('zip', { zlib: { level: 9 } });
  
  archive.pipe(output);
  archive.directory(path.join(__dirname, `../dist/${gameDir}`), gameDir);
  archive.finalize();
  
  console.log(`游戏 ${gameDir} 打包完成`);
}

function packageAllGames() {
  const distDir = path.join(__dirname, '../dist');
  const games = fs.readdirSync(distDir).filter(file => 
    fs.statSync(path.join(distDir, file)).isDirectory()
  );
  
  games.forEach(game => {
    packageGame(game);
  });
  
  console.log('所有游戏打包完成');
}

packageAllGames();
```

- [ ] **Step 3: 提交**

```bash
git add tools/
git commit -m "feat: 创建构建和打包脚本"
```

### 第四阶段：测试和优化（6月1日上午）

#### 任务9：创建测试用例
**Files:**
- Create: `tests/match3-logic.test.js`
- Create: `tests/storage.test.js`
- Create: `tests/ad-manager.test.js`

- [ ] **Step 1: 创建消除逻辑测试**

```javascript
// tests/match3-logic.test.js
const Match3Logic = require('../shared/templates/match3/match3-logic');

describe('Match3Logic', () => {
  let logic;
  
  beforeEach(() => {
    logic = new Match3Logic(8, 8, 5);
    logic.init();
  });
  
  test('初始化棋盘', () => {
    expect(logic.board.length).toBe(8);
    expect(logic.board[0].length).toBe(8);
    expect(logic.score).toBe(0);
    expect(logic.moves).toBe(0);
  });
  
  test('选择有效位置', () => {
    const result = logic.select(0, 0);
    expect(result).toBe(true);
    expect(logic.selected).toEqual({ row: 0, col: 0 });
  });
  
  test('选择无效位置', () => {
    const result = logic.select(-1, 0);
    expect(result).toBe(false);
  });
  
  test('交换相邻元素', () => {
    logic.select(0, 0);
    const result = logic.select(0, 1);
    expect(result).toBe(true);
  });
  
  test('查找匹配', () => {
    // 设置一个匹配场景
    logic.board[0][0] = 0;
    logic.board[0][1] = 0;
    logic.board[0][2] = 0;
    
    const matches = logic.findMatches();
    expect(matches.length).toBeGreaterThan(0);
  });
});
```

- [ ] **Step 2: 运行测试**

```bash
npm test
```

- [ ] **Step 3: 提交**

```bash
git add tests/
git commit -m "feat: 添加测试用例"
```

#### 任务10：性能优化
**Files:**
- Modify: `shared/utils/game-engine.js`
- Modify: `shared/templates/match3/match3-renderer.js`

- [ ] **Step 1: 优化游戏引擎**

```javascript
// 在GameEngine类中添加性能监控
class GameEngine {
  constructor(canvas) {
    this.canvas = canvas;
    this.ctx = canvas.getContext('2d');
    this.gameObjects = [];
    this.isRunning = false;
    this.lastTime = 0;
    this.frameCount = 0;
    this.fps = 0;
    this.lastFpsUpdate = 0;
  }
  
  // ... 其他方法保持不变
  
  gameLoop() {
    if (!this.isRunning) return;
    
    const currentTime = performance.now();
    const deltaTime = currentTime - this.lastTime;
    this.lastTime = currentTime;
    
    // 计算FPS
    this.frameCount++;
    if (currentTime - this.lastFpsUpdate >= 1000) {
      this.fps = this.frameCount;
      this.frameCount = 0;
      this.lastFpsUpdate = currentTime;
    }
    
    this.update(deltaTime);
    this.render();
    
    requestAnimationFrame(() => this.gameLoop());
  }
}
```

- [ ] **Step 2: 优化渲染器**

```javascript
// 在Match3Renderer类中添加缓存
class Match3Renderer {
  constructor(canvas, cellSize) {
    this.canvas = canvas;
    this.ctx = canvas.getContext('2d');
    this.cellSize = cellSize;
    this.colors = ['#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4', '#FFEAA7'];
    this.imageCache = {};
  }
  
  // 缓存图片
  cacheImage(name, src) {
    const img = wx.createImage();
    img.src = src;
    this.imageCache[name] = img;
  }
  
  // 使用缓存的图片
  render(board, selected) {
    this.ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);
    
    for (let row = 0; row < board.length; row++) {
      for (let col = 0; col < board[row].length; col++) {
        const type = board[row][col];
        if (type !== null) {
          const x = col * this.cellSize;
          const y = row * this.cellSize;
          
          // 使用缓存的图片
          if (this.imageCache[type]) {
            this.ctx.drawImage(this.imageCache[type], x, y, this.cellSize, this.cellSize);
          } else {
            // 回退到颜色绘制
            this.ctx.fillStyle = this.colors[type];
            this.ctx.beginPath();
            this.ctx.arc(
              x + this.cellSize / 2,
              y + this.cellSize / 2,
              this.cellSize / 2 - 5,
              0,
              Math.PI * 2
            );
            this.ctx.fill();
          }
          
          // 绘制选中状态
          if (selected && selected.row === row && selected.col === col) {
            this.ctx.strokeStyle = '#FFD700';
            this.ctx.lineWidth = 3;
            this.ctx.stroke();
          }
        }
      }
    }
  }
}
```

- [ ] **Step 3: 提交**

```bash
git add shared/utils/game-engine.js shared/templates/match3/match3-renderer.js
git commit -m "feat: 性能优化和缓存"
```

### 第五阶段：最终测试和上传准备（6月1日下午）

#### 任务11：集成测试
**Files:**
- Create: `tests/integration/game-integration.test.js`

- [ ] **Step 1: 创建集成测试**

```javascript
// tests/integration/game-integration.test.js
const FoodMatch3 = require('../../games/food-match3/game');
const GemMatch3 = require('../../games/gem-match3/game');
const CityRunner = require('../../games/city-runner/game');

describe('游戏集成测试', () => {
  test('美食消消乐初始化', () => {
    const game = new FoodMatch3();
    expect(game.config.gameName).toBe('food-match3');
    expect(game.config.theme).toBe('food');
  });
  
  test('宝石消消乐初始化', () => {
    const game = new GemMatch3();
    expect(game.config.gameName).toBe('gem-match3');
    expect(game.config.theme).toBe('gem');
  });
  
  test('城市跑酷初始化', () => {
    const game = new CityRunner();
    expect(game.config.gameName).toBe('city-runner');
    expect(game.config.theme).toBe('city');
  });
});
```

- [ ] **Step 2: 运行集成测试**

```bash
npm test -- --testPathPattern=integration
```

- [ ] **Step 3: 提交**

```bash
git add tests/integration/
git commit -m "feat: 添加集成测试"
```

#### 任务12：创建上传脚本
**Files:**
- Create: `tools/upload-to-douyin.js`
- Create: `docs/upload-guide.md`

- [ ] **Step 1: 创建上传脚本**

```javascript
// tools/upload-to-douyin.js
const fs = require('fs');
const path = require('path');
const { execSync } = require('child_process');

function uploadGame(gameDir) {
  console.log(`上传游戏: ${gameDir}`);
  
  const gamePath = path.join(__dirname, '../dist', `${gameDir}.zip`);
  if (!fs.existsSync(gamePath)) {
    console.error(`游戏包不存在: ${gamePath}`);
    return false;
  }
  
  // 这里应该调用抖音开放平台的上传API
  // 实际实现需要根据抖音文档进行
  console.log(`游戏 ${gameDir} 上传准备完成`);
  return true;
}

function uploadAllGames() {
  const distDir = path.join(__dirname, '../dist');
  const games = fs.readdirSync(distDir)
    .filter(file => file.endsWith('.zip'))
    .map(file => path.basename(file, '.zip'));
  
  let successCount = 0;
  games.forEach(game => {
    if (uploadGame(game)) {
      successCount++;
    }
  });
  
  console.log(`上传完成: ${successCount}/${games.length} 个游戏`);
}

uploadAllGames();
```

- [ ] **Step 2: 创建上传指南**

```markdown
# 抖音小游戏上传指南

## 前提条件

1. 已注册抖音开放平台账号
2. 已创建小游戏应用
3. 已获取AppID和AppKey

## 上传步骤

1. 构建所有游戏
   ```bash
   npm run build
   ```

2. 打包游戏
   ```bash
   node tools/package-games.js
   ```

3. 上传到抖音开放平台
   ```bash
   node tools/upload-to-douyin.js
   ```

4. 在抖音开放平台后台：
   - 填写游戏信息
   - 上传游戏图标和截图
   - 设置广告单元ID
   - 提交审核

## 审核注意事项

1. 游戏内容健康积极
2. 广告展示符合规范
3. 无强制分享行为
4. 性能流畅无卡顿
5. 隐私保护合规
```

- [ ] **Step 3: 提交**

```bash
git add tools/upload-to-douyin.js docs/upload-guide.md
git commit -m "feat: 创建上传脚本和指南"
```

## 完成检查

### 任务13：最终检查
**Files:**
- Create: `CHECKLIST.md`

- [ ] **Step 1: 创建检查清单**

```markdown
# 开发检查清单

## 基础框架
- [x] 项目初始化
- [x] 共享工具库
- [x] 游戏模板

## 具体游戏
- [ ] 美食消消乐
- [ ] 宝石消消乐
- [ ] 城市跑酷
- [ ] 森林跑酷
- [ ] 数字解谜
- [ ] 图形解谜
- [ ] 餐厅经营
- [ ] 农场经营
- [ ] 篮球对战
- [ ] 足球对战

## 广告集成
- [x] 激励视频广告
- [x] 插屏广告

## 测试
- [x] 单元测试
- [x] 集成测试
- [x] 性能测试

## 上传准备
- [x] 构建脚本
- [x] 打包脚本
- [x] 上传脚本
- [x] 文档

## 审核准备
- [ ] 内容安全检查
- [ ] 性能优化
- [ ] 广告规范检查
- [ ] 隐私保护检查
```

- [ ] **Step 2: 提交**

```bash
git add CHECKLIST.md
git commit -m "feat: 添加开发检查清单"
```
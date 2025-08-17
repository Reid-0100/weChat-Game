# 数独滑块游戏 - 后端API接口文档（小程序版）

## 项目概述
这是一个简单的数独滑块小程序游戏的后端API接口文档，专注于核心游戏功能，无需用户注册登录，支持游戏进度存储。使用设备唯一标识来区分不同玩家。

---

## 1. 设备管理模块

### 1.1 初始化设备
```
POST /api/device/init
```

**请求参数：**
```json
{
  "deviceId": "string",    // 设备唯一标识（微信openid或设备UUID）
  "platform": "miniprogram", // 平台类型：miniprogram/h5/app
  "version": "1.0.0"       // 游戏版本号
}
```

**响应数据：**
```json
{
  "code": 200,
  "message": "设备初始化成功",
  "data": {
    "deviceId": "string",
    "isNewDevice": true,
    "gameData": {
      "currentLevel": 1,
      "maxLevel": 1,
      "totalPlayTime": 0,
      "gamesPlayed": 0,
      "gamesCompleted": 0,
      "bestTimes": {},
      "settings": {
        "soundEnabled": true,
        "musicEnabled": true,
        "vibrationEnabled": true
      }
    }
  }
}
```

### 1.2 获取设备游戏数据
```
GET /api/device/{deviceId}/data
```

**路径参数：**
- deviceId: 设备唯一标识

**响应数据：**
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "deviceId": "string",
    "currentLevel": 5,
    "maxLevel": 8,
    "totalPlayTime": 3600,
    "gamesPlayed": 25,
    "gamesCompleted": 18,
    "bestTimes": {
      "1": 145,
      "2": 189,
      "3": 234
    },
    "settings": {
      "soundEnabled": true,
      "musicEnabled": true,
      "vibrationEnabled": true
    },
    "lastPlayTime": "2024-01-15T10:30:00Z"
  }
}
```

---

## 2. 关卡数据模块

### 2.1 获取关卡列表
```
GET /api/levels
```

**查询参数：**
- page: int（可选）- 页码，默认1
- limit: int（可选）- 每页数量，默认20
- difficulty: string（可选）- 难度筛选：easy/medium/hard

**响应数据：**
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "levels": [
      {
        "levelId": 1,
        "name": "新手入门",
        "difficulty": "easy",
        "size": "9x9",
        "timeLimit": 600,
        "preview": {
          "filledCells": 15,
          "totalCells": 81,
          "difficulty": "简单"
        }
      },
      {
        "levelId": 2,
        "name": "初级挑战",
        "difficulty": "easy",
        "size": "9x9",
        "timeLimit": 480,
        "preview": {
          "filledCells": 12,
          "totalCells": 81,
          "difficulty": "简单"
        }
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 100,
      "totalPages": 5
    }
  }
}
```

### 2.2 获取具体关卡数据
```
GET /api/levels/{levelId}
```

**路径参数：**
- levelId: 关卡ID（1-999）

**响应数据：**
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "levelId": 1,
    "name": "新手入门",
    "difficulty": "easy",
    "size": "9x9",
    "timeLimit": 600,
    "columnHints": [
      ["2"],
      ["1", "5"],
      ["8", "1"],
      ["3", "2"],
      ["1", "1", "1"],
      ["4", "2"],
      ["2", "3"],
      ["6"],
      ["1", "2"]
    ],
    "rowHints": [
      ["2"],
      ["1", "2"],
      ["1", "4"],
      ["3", "2"],
      ["1", "1", "1"],
      ["4", "2"],
      ["2", "3"],
      ["5"],
      ["1", "1"]
    ],
    "initialBoard": [
      [0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0],
      [0,0,0,0,0,0,0,0,0]
    ],
    "solution": [
      [0,0,0,0,1,1,0,0,0],
      [0,1,0,1,1,0,0,1,1],
      [1,0,1,1,1,1,0,0,0],
      [1,1,1,0,0,1,1,0,0],
      [0,0,0,0,1,0,0,0,1],
      [1,1,1,1,0,0,1,1,0],
      [0,0,1,1,1,0,0,0,1],
      [1,1,1,1,1,0,0,0,0],
      [0,0,0,0,1,0,0,0,1]
    ]
  }
}
```

---

## 3. 游戏进度模块

### 3.1 保存游戏进度
```
POST /api/game/save-progress
```

**请求参数：**
```json
{
  "deviceId": "string",
  "levelId": 1,
  "gameBoard": [
    [0,0,0,0,1,1,0,0,0],
    [0,1,0,1,1,0,0,1,1],
    // ... 当前游戏状态（9x9数组）
  ],
  "timeUsed": 245,
  "moves": 56,
  "hintsUsed": 2,
  "gameStatus": "playing"  // playing/paused/completed/failed
}
```

**响应数据：**
```json
{
  "code": 200,
  "message": "进度保存成功",
  "data": {
    "saved": true,
    "saveTime": "2024-01-15T10:30:00Z"
  }
}
```

### 3.2 加载游戏进度
```
GET /api/game/load-progress/{deviceId}/{levelId}
```

**路径参数：**
- deviceId: 设备唯一标识
- levelId: 关卡ID

**响应数据：**
```json
{
  "code": 200,
  "message": "进度加载成功",
  "data": {
    "hasProgress": true,
    "levelId": 1,
    "gameBoard": [
      [0,0,0,0,1,1,0,0,0],
      [0,1,0,1,1,0,0,1,1],
      // ... 保存的游戏状态
    ],
    "timeUsed": 245,
    "moves": 56,
    "hintsUsed": 2,
    "gameStatus": "playing",
    "saveTime": "2024-01-15T10:30:00Z"
  }
}
```

### 3.3 提交游戏结果
```
POST /api/game/submit-result
```

**请求参数：**
```json
{
  "deviceId": "string",
  "levelId": 1,
  "completed": true,
  "timeUsed": 245,
  "moves": 56,
  "hintsUsed": 2,
  "finalBoard": [
    [0,0,0,0,1,1,0,0,0],
    [0,1,0,1,1,0,0,1,1],
    // ... 最终游戏状态
  ]
}
```

**响应数据：**
```json
{
  "code": 200,
  "message": "结果提交成功",
  "data": {
    "success": true,
    "isCorrect": true,
    "score": 8520,
    "newRecord": {
      "bestTime": true,
      "fewestMoves": false
    },
    "nextLevelUnlocked": true,
    "statistics": {
      "currentLevel": 2,
      "maxLevel": 2,
      "totalPlayTime": 3845,
      "gamesCompleted": 19
    }
  }
}
```

---

## 4. 游戏统计模块

### 4.1 获取游戏统计
```
GET /api/game/statistics/{deviceId}
```

**路径参数：**
- deviceId: 设备唯一标识

**响应数据：**
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "deviceId": "string",
    "totalStats": {
      "gamesPlayed": 25,
      "gamesCompleted": 18,
      "completionRate": 0.72,
      "totalPlayTime": 3600,
      "averageTime": 200,
      "currentStreak": 3,
      "bestStreak": 8
    },
    "levelStats": [
      {
        "levelId": 1,
        "attempts": 2,
        "completed": true,
        "bestTime": 145,
        "bestMoves": 45,
        "firstCompletedAt": "2024-01-15T09:30:00Z"
      },
      {
        "levelId": 2,
        "attempts": 3,
        "completed": true,
        "bestTime": 189,
        "bestMoves": 52,
        "firstCompletedAt": "2024-01-15T10:15:00Z"
      }
    ]
  }
}
```

---

## 5. 设置管理模块

### 5.1 更新游戏设置
```
PUT /api/settings/{deviceId}
```

**路径参数：**
- deviceId: 设备唯一标识

**请求参数：**
```json
{
  "soundEnabled": true,
  "musicEnabled": false,
  "vibrationEnabled": true,
  "theme": "default",
  "difficulty": "medium"
}
```

**响应数据：**
```json
{
  "code": 200,
  "message": "设置更新成功",
  "data": {
    "settings": {
      "soundEnabled": true,
      "musicEnabled": false,
      "vibrationEnabled": true,
      "theme": "default",
      "difficulty": "medium"
    },
    "updatedAt": "2024-01-15T10:30:00Z"
  }
}
```

---

## 6. 游戏提示模块

### 6.1 获取游戏提示
```
POST /api/game/hint
```

**请求参数：**
```json
{
  "deviceId": "string",
  "levelId": 1,
  "currentBoard": [
    [0,0,0,0,1,1,0,0,0],
    [0,1,0,1,1,0,0,1,1],
    // ... 当前游戏状态
  ]
}
```

**响应数据：**
```json
{
  "code": 200,
  "message": "提示获取成功",
  "data": {
    "hintType": "cell",
    "position": {
      "row": 2,
      "col": 3
    },
    "action": "fill",  // fill/clear
    "message": "这个位置应该填充"
  }
}
```

---

## 7. 系统配置模块

### 7.1 获取系统配置
```
GET /api/system/config
```

**响应数据：**
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "gameConfig": {
      "maxLevel": 100,
      "defaultTimeLimit": 600,
      "hintCooldown": 30,
      "maxHintsPerLevel": 3
    },
    "themes": [
      {
        "id": "default",
        "name": "默认主题",
        "colors": {
          "background": "#7c3aed",
          "board": "#ffffff",
          "filled": "#3b82f6",
          "hint": "#22c55e"
        }
      },
      {
        "id": "dark",
        "name": "暗色主题",
        "colors": {
          "background": "#1f2937",
          "board": "#374151",
          "filled": "#60a5fa",
          "hint": "#34d399"
        }
      }
    ],
    "version": "1.0.0",
    "updateInfo": {
      "hasUpdate": false,
      "latestVersion": "1.0.0",
      "updateUrl": ""
    }
  }
}
```

---

## 8. 简单排行榜模块（可选）

### 8.1 获取今日排行榜
```
GET /api/leaderboard/daily
```

**查询参数：**
- limit: int（可选）- 返回数量，默认10

**响应数据：**
```json
{
  "code": 200,
  "message": "获取成功",
  "data": {
    "rankings": [
      {
        "rank": 1,
        "deviceId": "anonymous_001",
        "nickname": "玩家001",
        "score": 12500,
        "levelsCompleted": 15,
        "totalTime": 1800
      },
      {
        "rank": 2,
        "deviceId": "anonymous_002", 
        "nickname": "玩家002",
        "score": 11200,
        "levelsCompleted": 12,
        "totalTime": 2100
      }
    ],
    "myRank": {
      "rank": 156,
      "score": 3400,
      "levelsCompleted": 5
    },
    "total": 1000
  }
}
```

---

## 9. 错误码说明

```json
{
  "200": "成功",
  "400": "请求参数错误",
  "404": "资源不存在",
  "422": "请求参数验证失败",
  "429": "请求过于频繁",
  "500": "服务器内部错误",
  
  // 业务错误码
  "1001": "设备ID无效",
  "1002": "关卡不存在",
  "1003": "关卡未解锁",
  "1004": "游戏数据验证失败",
  "1005": "进度保存失败",
  "1006": "提示次数已用完",
  "1007": "游戏已结束"
}
```

---

## 10. 通用请求头

所有接口都需要携带以下请求头：

```
Content-Type: application/json
Accept: application/json
User-Agent: SudokuGame/1.0.0
Device-ID: <设备唯一标识>
Platform: miniprogram
```

---

## 11. 接口调用示例

### JavaScript示例（小程序）：
```javascript
// 初始化设备
const initDevice = async () => {
  try {
    const deviceId = wx.getStorageSync('deviceId') || generateDeviceId();
    
    const response = await wx.request({
      url: 'https://your-api.com/api/device/init',
      method: 'POST',
      header: {
        'Content-Type': 'application/json',
        'Device-ID': deviceId,
        'Platform': 'miniprogram'
      },
      data: {
        deviceId: deviceId,
        platform: 'miniprogram',
        version: '1.0.0'
      }
    });
    
    if (response.data.code === 200) {
      wx.setStorageSync('deviceId', deviceId);
      wx.setStorageSync('gameData', response.data.data.gameData);
      return response.data.data;
    } else {
      throw new Error(response.data.message);
    }
  } catch (error) {
    console.error('设备初始化失败:', error);
    wx.showToast({
      title: '初始化失败',
      icon: 'none'
    });
  }
};

// 获取关卡数据
const getLevelData = async (levelId) => {
  try {
    const deviceId = wx.getStorageSync('deviceId');
    
    const response = await wx.request({
      url: `https://your-api.com/api/levels/${levelId}`,
      method: 'GET',
      header: {
        'Content-Type': 'application/json',
        'Device-ID': deviceId,
        'Platform': 'miniprogram'
      }
    });
    
    if (response.data.code === 200) {
      return response.data.data;
    } else {
      throw new Error(response.data.message);
    }
  } catch (error) {
    console.error('获取关卡数据失败:', error);
    wx.showToast({
      title: '加载失败',
      icon: 'none'
    });
  }
};

// 保存游戏进度
const saveGameProgress = async (levelId, gameData) => {
  try {
    const deviceId = wx.getStorageSync('deviceId');
    
    const response = await wx.request({
      url: 'https://your-api.com/api/game/save-progress',
      method: 'POST',
      header: {
        'Content-Type': 'application/json',
        'Device-ID': deviceId,
        'Platform': 'miniprogram'
      },
      data: {
        deviceId: deviceId,
        levelId: levelId,
        gameBoard: gameData.board,
        timeUsed: gameData.timeUsed,
        moves: gameData.moves,
        hintsUsed: gameData.hintsUsed,
        gameStatus: gameData.status
      }
    });
    
    if (response.data.code === 200) {
      console.log('进度保存成功');
      return true;
    } else {
      throw new Error(response.data.message);
    }
  } catch (error) {
    console.error('保存进度失败:', error);
    return false;
  }
};

// 生成设备ID的辅助函数
const generateDeviceId = () => {
  return 'device_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9);
};
```

---

## 12. 数据库设计建议

### 设备表 (devices)
```sql
CREATE TABLE devices (
  device_id VARCHAR(100) PRIMARY KEY,
  platform VARCHAR(20) NOT NULL,
  version VARCHAR(20),
  current_level INT DEFAULT 1,
  max_level INT DEFAULT 1,
  total_play_time INT DEFAULT 0,
  games_played INT DEFAULT 0,
  games_completed INT DEFAULT 0,
  best_times JSON,
  settings JSON,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_play_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 关卡表 (levels)
```sql
CREATE TABLE levels (
  level_id INT PRIMARY KEY,
  name VARCHAR(100),
  difficulty ENUM('easy', 'medium', 'hard'),
  size VARCHAR(10) DEFAULT '9x9',
  time_limit INT DEFAULT 600,
  column_hints JSON,
  row_hints JSON,
  initial_board JSON,
  solution JSON,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 游戏进度表 (game_progress)
```sql
CREATE TABLE game_progress (
  id INT AUTO_INCREMENT PRIMARY KEY,
  device_id VARCHAR(100),
  level_id INT,
  game_board JSON,
  time_used INT,
  moves INT,
  hints_used INT,
  game_status ENUM('playing', 'paused', 'completed', 'failed'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE KEY unique_device_level (device_id, level_id),
  FOREIGN KEY (device_id) REFERENCES devices(device_id),
  FOREIGN KEY (level_id) REFERENCES levels(level_id)
);
```

### 游戏记录表 (game_records)
```sql
CREATE TABLE game_records (
  id INT AUTO_INCREMENT PRIMARY KEY,
  device_id VARCHAR(100),
  level_id INT,
  completed BOOLEAN,
  time_used INT,
  moves INT,
  hints_used INT,
  score INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (device_id) REFERENCES devices(device_id),
  FOREIGN KEY (level_id) REFERENCES levels(level_id)
);
```

---

## 13. 部署建议

### 技术栈推荐：
- **后端框架**：Node.js/Express、Python/FastAPI、Go/Gin
- **数据库**：MySQL/PostgreSQL + Redis（缓存）
- **部署**：Docker + Nginx
- **CDN**：静态资源加速

### 性能优化：
- 关卡数据可以静态化存储
- 使用Redis缓存热门关卡
- 定期清理过期的游戏进度
- 压缩API响应数据

---

这份简化的API文档专注于核心游戏功能，去除了复杂的用户系统和商业化功能，更适合小程序的轻量化需求。总共只需要13个核心接口，开发和维护都更加简单！
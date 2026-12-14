# 校园猫迹 · 流浪猫社群小程序

> 面向本校学生的校园流浪猫社群平台，微信云开发（CloudBase）实现。
> **核心源码私有**，本仓库展示：整体架构、数据模型设计与关键实现片段。
> 已上线运行：注册用户 **1300+**，日活 **数十人**（主要来自投喂打卡与猫咪动态浏览）。

## 立即体验

<p align="center">
  <img src="./assets/cat-miniprogram-code.jpg" alt="校园猫迹 小程序码" width="220">
  <br>
  <sub>微信扫码打开「校园猫迹」小程序（已上线运行）</sub>
</p>

## 一、技术栈

`微信小程序（原生）` · `云开发 CloudBase` · `云函数 10 个` · `云数据库 15 个集合` · `云存储`

## 二、整体架构

```
┌──────────────────────────┐
│   小程序端（原生 WXML/JS）  │
│  pages / components / services │
└────────────┬─────────────┘
             │ wx.cloud.callFunction
┌────────────▼─────────────────────────────┐
│              云函数层（10 个）             │
│  cat  feeding  vaccine  announcement     │
│  interaction  message  feedback          │
│  admin  user  security                   │
└────────────┬─────────────────────────────┘
             │ 云数据库 / 云存储
┌────────────▼─────────────────────────────┐
│           云数据库（15 个集合）             │
│  主表 cats / users · 流水 status_history  │
│  feeding_logs · vaccine_logs · counters   │
└──────────────────────────────────────────┘
```

**云函数按领域拆分**：`cat`（猫档案与时间线）、`feeding`（投喂）、`vaccine`（疫苗）、`announcement`（公告）、`interaction`（互动）、`message`（消息）、`feedback`（反馈）、`admin`（审核与管理）、`user`（用户）、`security`（安全校验）。

## 三、数据模型

### 3.1 集合清单（15 个）

| 分类 | 集合 | 说明 |
|---|---|---|
| 主体 | `cats` | 猫咪主表，含当前状态、名称、性别、位置 |
| 主体 | `users` | 用户信息、角色（普通用户 / 志愿者 / 管理员） |
| 流水 | `status_history` | 状态变更流水，每次变更追加一条 |
| 流水 | `feeding_logs` | 投喂记录 |
| 流水 | `vaccine_logs` | 疫苗接种记录 |
| 流水 | `location_history` | 位置变更记录 |
| 辅助 | `counters` | 各计数器的原子自增源 |
| 互动 | `cat_messages` / `board_messages` | 猫咪留言板 / 公共留言板 |
| 互动 | `notifications` | 站内通知 |
| 运营 | `announcements` / `global_notice` | 公告 / 全局通知 |
| 运营 | `cat_reports` | 猫咪上报（走失、受伤） |
| 运营 | `volunteer_applications` | 志愿者申请 |
| 运营 | `feedbacks` | 用户反馈 |

### 3.2 三个关键设计

**① 主表 + 流水表分离**
`cats.status` 只保留"当前值"，每次变更向 `status_history` 追加一条不可变记录。好处：既能快速读当前状态，又能完整回答"这只猫什么时候从什么状态变成什么状态、谁改的"。

**② 删除流水时回滚主表**
删除一条状态流水后，主表的 `status` 会回滚到上一条流水（没有则回到初始状态），避免"流水被删了但主表还停在旧值"的历史与现状不一致。

**③ 计数原子自增**
统计类字段（投喂次数、浏览数等）不读-改-写，而是用云数据库的原子自增 `inc()`，避免并发下相互覆盖。

## 四、关键实现（代码节选，已脱敏）

### 4.1 三级角色 + 三重权限判定

```js
// 角色读取
const role = await getUserRole(openid);   // 'admin' | 'volunteer' | 'user'

// 编辑权限：创建者 或 志愿者 或 管理员，其余返回 40004
if (!isCreator && role !== 'volunteer' && role !== 'admin') {
  return { code: 40004, message: '无权限操作' };
}
```

### 4.2 时间线聚合：并行查询 + 批量补全

单次调用要同时拿到投喂记录、状态记录及其作者昵称。朴素写法是逐条查用户，往返次数多；这里用 `Promise.all` 并行取两个列表与两个计数，再把两批 `openid` 去重合并成**一次** `users` 查询：

```js
const [feedCount, statusCount, feeds, statuses] = await Promise.all([
  db.collection('feeding_logs').where({ catId }).count(),
  db.collection('status_history').where({ catId }).count(),
  db.collection('feeding_logs').where({ catId }).orderBy('feedTime', 'desc').limit(N).get(),
  db.collection('status_history').where({ catId }).orderBy('recordTime', 'desc').limit(N).get(),
]);

const oids = [...new Set([...feeds.data.map(f => f._openid),
                          ...statuses.data.map(s => s._openid)])];
// 一次批量查 users 补齐昵称/头像
```

### 4.3 名称 / 性别采用投票

每次提交累加 `stats`，得票最高的值自动成为 `cats` 的当前 `name` / `gender`，避免单个用户随意改名。

### 4.4 状态写入不拦截重复

传入合法状态就**无条件**追加一条 `status_history` 并同步 `cats.status`，即使与当前状态相同也照写。原因是"删除某条状态后再添加同一状态"必须能成功，若按当前值去重，这个场景会被误拦。

## 五、其他工程细节

- **统一错误码**：所有云函数返回 `{ code, message, data }`，业务异常用错误码区分（如 `40004` 无权限、`50000` 服务端异常），前端集中处理。
- **列表分页**：所有列表接口统一 `skip + limit`，配合索引字段过滤。
- **缓存版本化**：小程序端缓存键携带数据版本号（`homeCacheV2` 形式），数据结构变更时递增版本号，旧缓存自然失效，无需逐个清理。

## 六、说明

源码为私有仓库，如需了解具体实现，可在面试/面谈时提供演示与代码走读。

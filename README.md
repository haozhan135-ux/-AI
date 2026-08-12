# -AI
内置自我博弈小型神经网络AI，较为完整的用户管理机制
========================================================
 弈境(Go Realm)在线围棋对战平台
 维护更新说明(完整版)
========================================================
(适用于 node 开发模式与 exe 部署模式)

目录
  1. 项目概览
  2. 目录结构与文件职责
  3. 运行方式(开发 / 部署)
  4. 系统架构
  5. 数据存储与格式
  6. API 接口清单
  7. WebSocket 消息协议
  8. AI 系统(神经网络训练与陪练)
  9. 常见修改任务示例
  10. 打包与发布(exe)
  11. 测试与验证清单
  12. 故障排查
  13. 更新历史记录规范


========================================================
1. 项目概览
========================================================
本项目是一个零第三方运行时依赖的局域网在线围棋对战平台:
- 单文件后端 server.js(HTTP 服务器 + WebSocket + AI + 数据持久化)
- 单页前端 public/index.html(含全部 HTML/CSS/JS,无框架)
- 多语言 public/i18n.js(7 种语言)
- 离线 AI:自对弈进化训练(train.js)+ 服务端神经网络陪练

核心特性:
- 注册/登录(密码加盐 scrypt 哈希,AES-256-GCM 整体加密凭据)
- 匹配对战(9/13/19 路)、AI 陪练、好友挑战
- 段位系统(K 级 18 至 9 段,胜负积分升降)
- 好友系统(搜索、申请、私聊、在线状态)
- 全服聊天、局内聊天、局内语音(WebRTC 信令转发)
- 对局回放、历史战绩、管理员(广播/封禁/查回放)
- 后台 AI 训练(匹配等待超时后自动运行,约 10 场/5 分钟)
- 热更新模式(node server.js --watch):改前端文件不重启,改后端自动重启

技术要点:
- Node.js 18+(项目用 node18 打包 exe)
- 无 npm 依赖(运行时零依赖,打包 exe 时才临时安装 pkg)
- 单进程、同步文件读写(量小,局域网规模足够)


========================================================
2. 目录结构与文件职责
========================================================
<项目根目录>
├─ server.js            后端唯一入口(HTTP + WS + AI + 数据,约 1600 行)
├─ train.js             离线 AI 训练脚本(自对弈进化,可选)
├─ public/
│  ├─ index.html        前端单页(HTML+CSS+JS 全部内嵌,约 1470 行)
│  └─ i18n.js           多语言词典(7 语言,由 index.html 加载)
├─ data/                (运行时自动生成)所有用户数据
│  ├─ users.json        用户游戏资料(不含密码)
│  ├─ users.json.bak    自动备份(启动时若主文件损坏则恢复)
│  ├─ credentials.json  用户名+密码哈希(AES-256-GCM 加密)
│  ├─ credentials.json.bak
│  ├─ secret.key        加密密钥(32 字节随机,首次启动生成,勿删!)
│  ├─ chatlog.json      全服聊天记录(最近 200 条)
│  ├─ dms.json          好友私聊记录
│  ├─ games.json        对局记录(战绩/回放)
│  ├─ games.json.bak
│  ├─ diag.log          诊断日志(登录失败等,维护用)
│  └─ last-url.txt      上次启动地址(排查用)
├─ best_ai_9.json       9 路 AI 最优权重(go-ai-v2 格式)
├─ best_ai_13.json      13 路 AI 最优权重
├─ best_ai_19.json      19 路 AI 最优权重
├─ games_9/13/19.json   离线训练棋谱(仅训练时生成,可删除)
├─ 弈境一键启动.exe      发布成品(pkg 打包,双击即用)
├─ 启动-热更新.bat       开发模式启动器(带热更新)
├─ README.md            面向使用者的说明
├─ package.json         pkg 打包配置
└─ reasonix.toml        开发工具配置(不影响运行)

注意:
- data/ 目录在 exe 模式下位于 exe 同目录;node 模式下位于项目根。
- public/ 在 exe 内是打包快照,改 public/ 下的文件对 exe 无效,
  必须重新打包(见第 10 节)。
- 备份建议:备份整个 data/ 目录即可(所有用户数据都在里面)。


========================================================
3. 运行方式
========================================================
【开发模式(node,热更新)】
  双击 启动-热更新.bat,或命令行:
    cd <项目目录>
    node server.js --watch
  效果:
  - 修改 server.js -> 服务器自动重启(端口不变,约 3 秒)
  - 修改 public/index.html 或 i18n.js -> 不重启,浏览器刷新即可
  访问: http://127.0.0.1:8000 (端口被占自动递增)

【开发模式(不带热更新)】
  node server.js
  或指定端口:PORT=9000 node server.js
  浏览器:http://127.0.0.1:9000

【部署模式(exe)】
  双击 弈境一键启动.exe,自动打开浏览器。
  局域网其他设备访问:http://<本机IP>:8000
  (本机 IP 见启动窗口横幅,或 data/last-url.txt)

【常用环境变量】
  PORT        端口,默认 8000
  DATA_DIR    数据目录(默认 exe 同目录/data 或项目/data)
  ADMIN_PW    管理员密码,默认 admin888888
  AI_INTERVAL AI 训练批间隔 ms,默认 30000
  AI_START_DELAY 匹配等待多久(ms)后启动后台训练,默认 20000
  --no-open   启动后不自动打开浏览器(测试用)

【管理员账号】
  内置管理员:弈境管理员 / admin888888
  登录后导航栏出现「管理」按钮:全服广播、封禁/解封、查看回放。
  管理员不会出现在普通搜索结果中。


========================================================
4. 系统架构
========================================================
单进程事件驱动。所有状态在内存中,同步写入磁盘。

启动流程:
  1) 读取环境变量,定义路径常量
  2) 若带 --watch:父进程轮询文件变化,子进程跑服务器(见热更新段)
  3) loadData():读取并解密 data/ 下所有 JSON,损坏时从 .bak 恢复
  4) ensureAdmin():确保管理员账号存在
  5) 创建 http server(路由见第 6 节)
  6) 端口被占用则自动 +1 重试;启动后自动打开浏览器

核心内存状态(server.js 中定义):
  users        { name: {created,wins,losses,draws,friends,requests,rank,...} }
  auth         { name: {salt,hash} }  凭据,磁盘上整体加密
  sessions     Map<token, username>
  online       Set<username>
  rooms        Map<roomId, {id,size,grid,ko,turn,passes,black,white,...}>
  aiRooms      Map<roomId, {...AI 陪练对局}>
  matchQueue   Map<size, [username...]>
  challenges   Map<target, {from,size,ts}>
  wsByUser     Map<username, ws>
  aiTrains     Map<size, {weights 种群, games, gen, timer,...}>
  gamesRecord  [{id,size,black,white,winner,reason,resultText,...}]
  globalChatLog / dmLog

WS 消息入口 handleWs():收到 JSON 后按 type 分发给
  handleGameMsg / handleAiMsg / handleChat / handleVoiceSignal 等。

前端(index.html)结构:
  <div class="view" id="loginView">  登录/注册页
  <div class="view" id="lobbyView">  大厅(匹配/好友/聊天/历史/管理)
  <div class="view" id="gameView">   对局页(棋盘/语音/聊天)
  <div class="overlay">              各种弹窗(挑战/私聊/管理/认输确认)
  <script> 内联 JS:状态、渲染、WS、WebRTC 语音、i18n
  语言切换:nav 里 langSel -> I18N.setLang() 即时替换 data-i18n


========================================================
5. 数据存储与格式
========================================================
【写入策略】
  atomicWrite():先写 <file>.tmp 再 rename,避免写一半损坏。
  saveData() 一次写 users.json + credentials.json。
  每次写入同时更新同名 .bak 备份。
  加载时:主文件解析失败 -> 尝试 .bak;仍失败 -> 该文件置空并记 diag.log。

【users.json】
  {
    "用户名": {
      "created": 毫秒时间戳,
      "wins": 0, "losses": 0, "draws": 0,
      "friends": ["好友名", ...],
      "requests": ["申请者", ...],
      "rankIdx": 12,            // 段位索引(见 server.js RANK_*)
      "isAdmin": true/false,    // 仅管理员
      "banned": true/false
    }, ...
  }

【credentials.json】
  整体 AES-256-GCM 加密的 JSON 字符串:
    {"用户名": {"salt": hex, "hash": hex}}
  hash = scrypt(密码, salt) 的十六进制。
  密钥来自 data/secret.key(32 字节 hex)。此文件损坏会丢失全部密码,
  所以 secret.key 与 credentials.json 必须一起备份。

【games.json】
  [{"id":1001,"size":9,"black":"名","white":"名","winner":"黑|白|平",
    "reason":"resign|timeout|pass|giveup|ai-resign|..." ,
    "resultText":"黑胜(对手超时)", "blackScore":7.5,"whiteScore":0,
    "ts":毫秒,"moves":[{"x":4,"y":4,"color":1,"captured":[..]}]}, ...]

【best_ai_N.json(go-ai-v2 格式)】
  {"format":"go-ai-v2","size":9,"weights":[194 个浮点数],
   "stats":{"games":20000,"vsRandomWinRate":0.986,"elapsedSec":97},
   "savedAt":"ISO 时间"}
  194 参数 = 输入9×隐层16 + 隐层16 + 隐层16×输出2 + 输出2。
  结构由 AI_NIN/AI_NH/AI_NOUT/AI_PARAMS 常量定义。

【加新字段的兼容做法】
  1) loadData() 里给旧数据补默认值(如 users[name].rank ?? RANK_INIT)
  2) 写回时天然带上新字段,旧数据自动升级
  3) 不要改变已存在字段的语义(如 friends 由数组改成对象会破坏旧数据)


========================================================
6. API 接口清单(HTTP)
========================================================
全部 POST/GET,JSON 请求体。鉴权:除注册/登录/ping 外,
均需 body 里带 token(或查询参数 ?token=)。

  POST /api/register        {username, password} -> {token, username}
  POST /api/login           {username, password} -> {token, username}
  GET  /api/ping            -> {ok:true, time}
  GET  /api/me              ?token -> 当前用户信息
  POST /api/logout          {token}
  GET  /api/friends         ?token -> 好友列表(含在线状态)
  POST /api/friends/request {token, username}    发送好友申请
  GET  /api/friends/requests?token -> 收到的申请列表
  POST /api/friends/accept  {token, username}    同意
  POST /api/friends/decline {token, username}    拒绝
  POST /api/friends/remove  {token, username}    删除好友
  GET  /api/search          ?token&q= -> 用户搜索(排除管理员/自己/已好友)
  POST /api/challenge       {token, username, size}  发起好友挑战
  POST /api/challenge/accept {token, username}
  POST /api/challenge/decline {token, username}
  GET  /api/history         ?token -> 自己的历史对局
  GET  /api/chatlog         ?token -> 全服聊天(最近 200 条)
  GET  /api/dms             ?token&peer= -> 与某好友的私聊记录
  GET  /api/game            ?id= -> 对局详情(含棋谱,供回放)
  POST /api/match           {token, size}  进入匹配队列
  POST /api/cancel-match    {token}        取消匹配
  (管理员,需 isAdmin)
  POST /api/admin/broadcast {token, msg}
  GET  /api/admin/users     ?token
  POST /api/admin/ban       {token, username, ban:true|false}

  GET / 及静态资源:public/ 下的 index.html / i18n.js。
  新增 API 的位置:server.js 的 handle() 路由区(约 1139 行起),
  按现有 if (method==='POST' && p==='/api/xxx') 模式追加。


========================================================
7. WebSocket 消息协议
========================================================
连接:ws://<host>/ws?token=<token>
所有消息为 JSON 文本帧。服务器主动推送与客户端发送共用格式。

【服务器 -> 客户端】
  {type:"hello", username}
  {type:"matched", roomId, size, color:1|2, opponent, opponentRank, seq, blackScore, whiteScore}
  {type:"ai-matched", roomId, size, color, opponent:"AI·弈境"}
  {type:"move", x, y, color, captured:[{x,y}...], turn}
  {type:"pass", color, turn}
  {type:"over", winner:"黑|白", resultText, reason, gameId, blackScore, whiteScore, black, white}
  {type:"train", size, games, gen}              // AI 后台训练进度
  {type:"chat", scope:"global"|"room"|"friend", from, msg, ts, target?}
  {type:"announce", msg}                        // 管理员广播
  {type:"friend-request", from}                 // 收到好友申请
  {type:"friend-added", username, online}       // 成为好友
  {type:"friend-status", username, online}      // 好友上下线
  {type:"voice", action:"offer"|"answer"|"ice"|"hangup", sdp?, candidate?}  // 语音信令转发
  {type:"challenge", from, size}                // 收到挑战
  {type:"challenge-declined", from}             // 挑战被拒
  {type:"error", msg}

【客户端 -> 服务器】
  {type:"ai-match", size}                       // 与 AI 陪练
  {type:"move", x, y}
  {type:"pass"}
  {type:"resign"}
  {type:"chat", scope:"global"|"room"|"friend", msg, target?}
  {type:"voice", action:"offer"|"answer"|"ice"|"hangup", sdp?, candidate?}

【语音说明】WebRTC 信令仅由服务器转发,媒体流走 P2P。
  开麦前检查 isSecureContext(localhost 或 HTTPS;局域网 IP 的 HTTP
  会被浏览器禁止使用麦克风,前端会给出友好提示)。

【新增 WS 消息的步骤】
  1) 前端 handleMsg() 加 else-if 分支(约 570 行起)
  2) 后端 handleWs() 加 type 分发(约 999 行起),写处理函数
  3) 双向约定 type 名一致、大小写敏感


========================================================
8. AI 系统(神经网络训练与陪练)
========================================================
【在线陪练】
  - 每个尺寸加载 best_ai_N.json 的 194 维权重(aiLoadBest)
  - 走子:aiChooseMove() 提取 9 维特征 -> MLP 前向(aiMlpForward)
    -> 对每个合法点打分,取最高;连续不杀子/不占地则 Pass
  - 黑贴 3.75 子(countScore)
  - AI 陪练对局不计入战绩,结果显示"(AI 练习赛,不计战绩)"

【后台训练(匹配等待时)】
  流程:玩家进入匹配队列 -> 队列为空、等待超过 AI_START_DELAY(20s)
  -> aiStart(size) 启动该尺寸的训练循环。
  每 AI_INTERVAL(30s)跑一批:
     9 路 5 场 / 13 路 3 场 / 19 路 1 场
  累计 AI_GEN_GAMES(30)场后进化一代:
     按胜负积分排序 -> 保留前 5 名 -> 复制 + 高斯变异 -> 淘汰其余
  匹配成功/取消匹配 -> aiStopIfIdle() 停止该尺寸训练。
  进度经 {type:"train"} 推送给等待中的玩家,前端显示
  "AI 正在后台训练:第 X 代,累计 Y 场"并出现「与 AI 陪练」按钮。

【离线训练(train.js)】
  用法见文件头部注释:
    node train.js                          # 9 路 1 万场
    BOARD=19 GAMES=2000 node train.js      # 19 路(慢)
    LOAD=best_ai_9.json node train.js      # 从已有权重继续
    SAVE_GAMES=0 node train.js             # 不存棋谱
  产出:best_ai_N.json 与 games_N.json(棋谱)。
  训练完的 best_ai_*.json 需重新打包 exe 才生效(见第 10 节)。

【修改 AI 网络结构的注意事项】
  AI_NIN/AI_NH/AI_NOUT 与 AI_PARAMS 必须保持:
    AI_PARAMS = NIN*NH + NH + NH*NOUT + NOUT
  改结构后,旧 best_ai_*.json(194 维)无法加载,必须重新训练;
  train.js 与 server.js 的 aiMlpForward 前向逻辑必须同步改。


========================================================
9. 常见修改任务示例
========================================================
【改首页标题/品牌名】
  public/index.html 里 <title> 与 nav .brand 文本;
  同时 i18n.js 的 brand 词条(若已抽取)。

【新增一个段位/调整胜负分】
  server.js RANK_* 常量(约 1512 行):
    RANK_K1=29 表示从 29 级开始是 1 段;RANK_STEP 每级分数;
    RANK_WIN/RANK_LOSS 胜负积分。改完重启即生效。

【加一个比赛规则(如让子棋)】
  在 startRoom()/handleGameMsg() 里增加开局设置字段,棋盘状态
  grid 相应预置;前端棋盘渲染处同步处理。注意旧对局回放兼容。

【新增一种聊天频道】
  handleChat() 的 scope 判断加一个分支;前端 chat scope 同步;
  若需持久化,新增/复用 data 文件并走 atomicWrite。

【改 AI 训练节奏】
  改 AI_TICK_GAMES / AI_INTERVAL / AI_GEN_GAMES / AI_START_DELAY
  (server.js 约 342-346 行)。注意后台训练与对局共用进程,
  训练过重会卡匹配/对局,建议保持"轻量"。

【新增管理功能】
  1) server.js 加 /api/admin/xxx 路由(先校验 isAdminName)
  2) 前端 adminOverlay 面板加对应控件与 fetch 调用
  3) 需要时加 WS 推送(如新的广播类型)

【数据库结构升级(给用户加字段)】
  例:给 users.json 加 "avatar": "default"
  - loadData() 中: users[name].avatar = users[name].avatar || 'default'
  - 后端读写时带上 avatar;前端渲染时读取
  - 无需迁移脚本,旧数据自动补默认值


========================================================
10. 打包与发布(exe)
========================================================
前置:安装 Node.js 18+(开发机)。

首次或重装:
  npm install --no-save pkg     # 临时安装打包器,用完即删

打包:
  node node_modules/pkg/lib-es5/bin.js . --targets node18-win-x64 --output "弈境一键启动.exe"

清理:
  rm -rf node_modules package-lock.json

发布检查清单:
  □ server.js 语法通过 (node --check server.js)
  □ 本地起服务,注册/登录/匹配/AI 陪练各跑一遍
  □ public/index.html JS 语法(见第 11 节)
  □ best_ai_*.json 是最新训练的(如需)
  □ 打包后 exe 在空目录试运行一次(确认 data/ 自动生成、端口正常)
  □ 数据备份:发布新 exe 不影响已有 data/(exe 目录下的 data 保留)

注意事项:
  - pkg 会把 public/ 与 best_ai_*.json 打进 exe 快照,
    之后改这些文件必须重新打包。
  - 切勿把 data/ 打包进 exe(数据目录在 exe 旁动态生成)。
  - 旧版 exe 的用户数据不受新版 exe 影响(同一 data 目录)。
  - exe 用 node18 目标,升级 Node 大版本后需回归测试。


========================================================
11. 测试与验证清单
========================================================
【每次改动后的冒烟测试】
  node --check server.js                 # 后端语法
  前端 JS 语法(从 index.html 抽 <script> 后 new Function 校验)
  node server.js 启动,浏览器 http://127.0.0.1:8000:
    注册两个账号 -> 登录 -> 互加好友 -> 匹配 9 路对局
    -> 走几手 -> 认输 -> 查历史/回放
    -> 与 AI 陪练开一局 -> 后台训练进度可见(train 消息)
    -> 管理员登录 -> 广播/封禁
    -> 多语言切换正常

【WebSocket 信令自动测试(可选)】
  用 Node 裸写 ws 客户端(不依赖第三方库):
    握手:HTTP Upgrade + Sec-WebSocket-Key/Sec-WebSocket-Accept
    帧:0x81 + 长度 + 明文 JSON
  覆盖:hello、matched、move、over、train、voice 转发。

【数据安全回归】
  1) 启动时删除 users.json -> 应从 .bak 恢复
  2) 删除 secret.key -> 凭据无法解密(密码丢失,属预期),重启动
     会生成新 key 并清空凭据——务必先备份再测试
  3) 热更新:改 index.html 只提示不重启;改 server.js 自动重启

【性能提示】
  数据文件是同步读写,量级很小(局域网数十用户)无压力;
  若未来用户量增长,优先考虑:异步写、节流落盘、分片存储。


========================================================
12. 故障排查
========================================================
现象:浏览器报「网络错误」/连不上
  检查:服务器窗口是否打开、端口是否被占用(自动换端口后要
  用新端口访问)、防火墙是否放行。查 data/last-url.txt 的地址。
  登录失败会写 data/diag.log,查看其中 [凭据] 日志。

现象:所有用户都登录失败「用户名或密码错误」
  原因:credentials.json 与 secret.key 不匹配(如 data 被部分
  复制/恢复)。解决:使用完整的 data/ 备份;或接受重置——
  删除 credentials.json(需同时告知用户重新注册/管理员重置)。
  新版 server 启动时会打印诊断日志提示凭据不可解。

现象:局域网设备打不开
  检查:Windows 防火墙是否放行端口(首次启动有提示);
  手机与电脑是否同一网段;用 192.168.x.x 而非 localhost。

现象:AI 陪练按钮不出现/不训练
  检查:是否在匹配队列且等待超过 AI_START_DELAY;
  训练进度走 WS train 消息,刷新页面可看前端 aiTrainInfo。

现象:exe 改了 public 不生效
  原因:exe 内是打包快照。必须重新打包(第 10 节)。

现象:语音没声音
  检查:是否 HTTPS 或 localhost(HTTP 的局域网 IP 被浏览器禁麦);
  浏览器麦克风权限是否授予;音量/静音;同一局域网。
  (服务器只转发信令,媒体是 P2P,与服务器无关)


========================================================
13. 更新历史记录规范
========================================================
每次发布新版本,建议在 README.md 或单独 CHANGELOG 追加:

  ## vX.Y.Z(日期)
  ### 新增
  - ...
  ### 修改
  - ...
  ### 修复
  - ...
  ### 数据兼容
  - 是否影响 data/(无影响则写"无,直接覆盖 exe 即可")

版本号建议:
  功能新增 X 加 1,小改/修复 Y 加 1,补丁 Z 加 1。

发布三步:
  1) 改代码 -> 冒烟测试(第 11 节)
  2) 更新 README(特性/接口如有变化)
  3) 重新打包 exe -> 替换旧 exe(data 保留在旁,勿删)


========================================================
附录 A:开发环境速查
========================================================
  node --check server.js             # 后端语法
  node --check train.js
  node server.js --watch             # 热更新开发
  PORT=8123 node server.js --no-open # 指定端口,不开浏览器
  DATA_DIR=/tmp/d1 node server.js    # 隔离数据目录测试

附录 B:前端 i18n 新增词条
  i18n.js 里每个 key 必须给齐 7 种语言:
    keyName: { 'zh-CN':..., 'zh-TW':..., 'zh-HK':..., 'zh-MO':...,
               en:..., ja:..., ko:... }
  页面里静态文本用 data-i18n="keyName",
  动态文本用 I18N.t('keyName') / I18N.fmt('keyName', {变量})。
  漏语言时 I18N.t 返回空串,前端会空白——务必 7 语言补全。

附录 C:安全备忘
  - 密码只存加盐 scrypt 哈希,明文绝不出现在任何文件
  - 管理接口全部校验 isAdminName + token
  - 语音/聊天无跨域风险(CORS 已放开,但无鉴权逻辑外泄)
  - 若部署到公网,务必:改默认管理员密码、加 HTTPS 反代、
    限制注册、关注 diag.log 异常登录
========================================================
(文档结束)

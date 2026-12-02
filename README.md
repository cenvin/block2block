# 砖了个砖 · 图案消消消

一个**纯前端、零依赖**的消除类小游戏。全部逻辑用原生 JavaScript + Canvas 实现，不使用任何贴图素材或第三方库，双击 `index.html` 即可在浏览器运行。

> 玩法来自微信小游戏《砖了个砖》，规则经反复校正后实现如下。棋盘 10 列 × 14 行，开局 140 格全部铺满。

![游戏截图](screenshot.png)

---

## 一、游戏规则

游戏在一个满盘棋盘上进行，核心是**成对消除 + 推箱子式推动**：

1. **成对消除**：任何消除都必须是**两块同款砖**配对，单次消除恰好两块，不存在消三块的情况。
2. **主动砖参与**：按住拖动的砖（主动砖）推动后，必须**自己**参与新的消除；被顺带推动的其它砖对齐不算数。
3. **推箱子式推动**：只能推动**紧邻的连续砖链**，不能隔空推。链尾前方必须留出空格，且路径上不能撞到其它砖。
4. **消除条件**：被推砖移动后，需与同款砖**同行或同列且中间无阻挡**才算对齐。
5. **新消除限制**：本身已经具备消除条件的砖**不允许再滑动**，除非滑动能产生"推动前不存在的新消除"（否则本就该直接点击消掉）。
6. **点击直消**：已对齐的同款砖点一下直接消除，带相向滑动 + 淡出动画。
7. **多选消除**：若一次推动/点击产生多个消除对，弹出带编号的选择，由玩家决定消哪一对。
8. **死局处理**：无可消走法时终止，提供「刷新位置 / 重新铺满 / 撤销一步」选项。刷新只重排剩余砖的位置，**款式数量与已消空格不变**。

交互上：点砖让同款抖动提示；按住拖动跟手推动；提示只给下一步并圈出一对；支持撤销、求解器通关。

---

## 二、数据结构

棋盘用**一维字典**表示，键为 `"行,列"`，值为图案名：

```js
const MR = 14, MC = 10;               // 14 行 × 10 列
board[K(r,c)] = 图案名;               // K(r,c) = r + ',' + c
```

- 空位直接不存键，查询某格是否有砖是 O(1)。
- 图案库 `PAT` 收集 37 种图案；图标用 Twemoji 矢量 SVG 以 base64 内嵌，离线可用、跨设备一致。
- 撤销栈 `hist` 每次走法前压入 `{state: cloneB(board), steps}`。

---

## 三、核心算法

### 3.1 对齐判定 `aligned(T, a, b)`

判断两块砖能否消除：仅当同行或同列，且**两者之间所有格子都为空**（无阻挡）。

```js
function aligned(T, a, b){
  const [r1,c1]=a,[r2,c2]=b;
  if(r1===r2){ for(let c=min+1;c<max;c++) if(K(r1,c) in T) return false; return true; }
  if(c1===c2){ for(let r=min+1;r<max;r++) if(K(r,c1) in T) return false; return true; }
  return false;
}
```

### 3.2 推箱子模型 `chain` / `pushAt`

- `chain(B, A, d)`：从主动砖 A 沿方向 d 收集**紧邻连续砖链**（遇空格停止）。
- `pushAt(B, A, d, k)`：把整条链平移 k 格，做三项合法性检查：
  1. 目标格不越界；
  2. 目标位置不能与**非链内**的砖重叠；
  3. 链尾前方 k 格内不能撞到其它砖（防止隔空推）。

返回推动后的棋盘 `T` 和所有被移动格集合 `moved`。

### 3.3 新消除判定 `pairExistedBefore`（关键）

判断某个消除对在推动前是否已存在。核心技巧是**把推动后的坐标反推回去**：

```js
function pairExistedBefore(pair, res, B, d, k){
  const inv = p => res.moved.has(K(p...)) ? [p[0]-d[0]*k, p[1]-d[1]*k] : p;
  const a=inv(pair[0]), b=inv(pair[1]);
  // 推动前：同款吗？对齐吗？都成立 => 是旧消除，不算新消除
  return (ka in B)&&(kb in B)&&B[ka]===B[kb]&&aligned(B,a,b);
}
```

被推动的砖整体平移了 `d*k`，反推回原坐标即可复用推动前的棋盘判断。这是实现"规则 5（新消除限制）"的基础。

### 3.4 推动走法的唯一入口 `pushMoves`

所有推动走法都经过这个函数，保证规则一致（提示、求解器、拖拽共用）：

```js
function pushMoves(B, A, d, k){
  const res = pushAt(B, A, d, k);          // 1. 模拟推动
  if(!res) return [];
  const A2 = [A[0]+d[0]*k, A[1]+d[1]*k];   // 主动砖推动后的新位置
  const pairs = allPairs(res.T);           // 2. 找推动后所有对齐同款对
  // 3. 只保留【主动砖 A2 参与】且【推动前不存在】的新消除对
  const fresh = pairs.filter(p =>
    (samePos(p[0],A2)||samePos(p[1],A2)) && !pairExistedBefore(p,res,B,d,k));
  // 4. 每个新对生成一个独立变体，记录目标砖 target，供玩家多选
  return fresh.map(p => ({ A, d, k, T:res.T, hit:[p],
                           target: samePos(p[0],A2)?p[1]:p[0], A2 }));
}
```

两个要点：
- **主动砖约束**：消除对必须包含 A2，杜绝"链上被动砖对齐"被误判为有效。
- **目标砖是静止砖**：链上同款推动前就已对齐，会被 `pairExistedBefore` 排除，所以新消除的目标砖位置推动前后不变，可以直接在当前棋盘上高亮供点选。

### 3.5 消除对去重 `pickPairs`

一次推动可能形成多个候选对且互相重叠（共享同一块砖）。`pickPairs` 用贪心 + 使用集保证**每块砖最多用一次**：

```js
function pickPairs(pairs, moved){
  // 优先"两块都在被推链里"的对（score 高），再依次取不冲突的
  const cand = pairs.slice().sort((a,b)=>score(b)-score(a));
  const used = new Set(), out=[];
  for(const p of cand){
    if(used.has(k1)||used.has(k2)) continue;  // 冲突则跳过
    used.add(k1); used.add(k2); out.push(p);
  }
  return out;
}
```

这解决了早期"一次消掉三块""牵连空格旁砖块"的 bug。

### 3.6 合法走法枚举 `legalMoves` / 拖拽 `movesForTile`

- `legalMoves(B)` 枚举两类走法：① 所有已对齐同款对的**点击消除**（`adj:true`）；② 每块砖 × 4 方向 × 所有距离调用 `pushMoves` 的**推动消除**。最后按结果棋盘 + 图案 + 方向 + 距离 + 目标签名去重。
- `movesForTile(B, A)` 供拖拽实时计算某块砖的合法走法，**与 `legalMoves` 共用 `pushMoves` 判定**，避免两套逻辑不一致。

### 3.7 DFS + 记忆化求解器 `makeSolver`

```js
function makeSolver(limit){
  const memo = new Map(); let nodes=0;
  function dfs(B){
    if(空盘) return [];                       // 通关
    const k = boardKey(B);                    // 棋盘序列化做状态键
    if(memo.has(k)) return memo.get(k);       // 记忆化剪枝
    for(const m of legalMoves(B)){
      const r = dfs(step(B,m));               // 递归尝试每种走法
      if(r) return [m, ...r];
    }
    memo.set(k, null); return null;           // 死局
  }
  return dfs;
}
```

- 状态键 `boardKey` 把棋盘序列化为字符串，记忆化避免重复搜索。
- 满盘棋盘（140 格）搜索空间巨大，提示功能**只取单步可行走法**不做完整求解，防止卡顿；稀疏关卡才用完整 DFS。
- 实测：关卡 1 / 关卡 2 均可在 **18 步**内通关，死局演示关卡正确判定为不可解。

### 3.8 动画与死局刷新

- 动画分四相：`push`（推动滑动）、`adj`（点击消除相向滑到中点）、`clear`（缩小淡出）、`snapback`（无效拖动弹回）。松手时从手指当前位置平滑落位，实现跟手。
- `finishTurn()` 每步后检查 `legalMoves(board).length === 0`，触发死局弹窗。
- `refreshBoard()` 只在当前有砖的格子里重排图案，重试最多 80 次以避开"和原来一样"及"刷完仍无解"的布局，保证款式数量与空格位置不变。

---

## 四、文件说明

| 文件 | 说明 |
|---|---|
| `index.html` | 游戏全部代码（HTML / CSS / JS / Canvas 单文件） |
| `screenshot.png` | 游戏界面截图 |
| `README.md` | 本文档 |

## 五、运行与验证

直接用浏览器打开 `index.html`。已通过以下验证：

- 语法校验（`node --check`）通过；
- 规则单测 5/5、多消除变体单测 6/6；
- 求解器：正常关卡 18 步通关、死局关卡正确判定不可解；
- 浏览器交互回归：提示圈一对、点击消除动画、推动多选、刷新位置保持款式与空格、撤销恢复均正常。

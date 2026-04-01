# openim-sdk-electron：构建与发布产物同步（v3.8.3-patch.10）

用于换 agent 会话时，快速复现“从源码重建 JS/TS 产物 + 替换原生 assets -> 同步到公司 release -> 校验导出符号”的步骤。

> **Git 约定**：自 `https://github.com` 拉取的本仓库副本用于**本地定制**；**只需 `git commit` 记录修改，不要向 GitHub `origin` push**。发布与内网同步见下文 **D** 节及 `release/` 子仓库。

> 基线：所有工作以 `v3.8.3-patch.10` 为准；Electron 支持“单条消息已读”必须依赖 `openim-sdk-cpp` 导出符号。

## A. 依赖指向公司 WASM SDK（必须确保）

1. 修改/确认 `openim-sdk-electron/package.json` 中的 `@openim/wasm-client-sdk`：
- `devDependencies["@openim/wasm-client-sdk"]`
- `peerDependencies["@openim/wasm-client-sdk"]`

建议指向（基于你们公司 release 的 `main`）：
`git+http://qdtg.com:43000/FeiZhou/openim-sdk-js-wasm.git#main`

### A.1 刚重编 `openim-sdk-js-wasm` 后：必须单独强制更新 `@openim/wasm-client-sdk`

`package-lock.json` 会把 Git 依赖**解析并锁定到某一 commit**。仅执行 `npm install` 往往**不会**拉取远端 `main` 上的新提交，导致 Electron 构建仍使用**旧的** wasm 包内容。

在**每次**内网 wasm 仓库有新提交（重编 `openIM.wasm`、发布 `lib` 等）之后，在构建本仓库前**务必**执行其一：

```bash
cd /Users/wood/IdeaProjects/openim-sdk-electron

# 推荐：显式重装该 Git 依赖并刷新 lock 中的 resolved commit
npm install @openim/wasm-client-sdk@git+http://qdtg.com:43000/FeiZhou/openim-sdk-js-wasm.git#main --save-dev --force

# 等价做法（二选一即可）：删掉已安装副本后再装，仍会按 package.json 解析
# rm -rf node_modules/@openim/wasm-client-sdk
# npm install
```

然后可检查 `package-lock.json` 里 `node_modules/@openim/wasm-client-sdk` 的 `resolved` 是否已指向**最新** commit。

> **不要**为更新这一个包而删掉整个 `package-lock.json`；只更新上述依赖即可，避免其它间接依赖被整体解析到不兼容版本。

## B. 构建 Electron JS/TS 产物（生成 `lib/`）

在源码目录执行：
```bash
cd /Users/wood/IdeaProjects/openim-sdk-electron

rm -rf node_modules/.cache/rollup-plugin-typescript2
npm install
npm run build
```

若上一步已做过 **A.1**，这里的 `npm install` 可与 A.1 合并为一次；若未重编 wasm，按原流程即可。

构建产物：
- `lib/*`
-（原生库由 `assets/` 提供，不在本仓库 rebuild）

## C. 原生二进制 assets（关键：符号必须包含）

Electron 运行依赖：
- `assets/<platform>/libopenimsdk.*`

为了支持 “单条消息已读 API（按 msgID）”，二进制必须导出：
- `mark_messages_as_read_by_msg_id`

在 mac 上验证（release/assets）：
```bash
nm -gU ./release/assets/mac_arm64/libopenimsdk.dylib | awk '/mark_messages_as_read_by_msg_id/ {print; found=1} END {if(!found) print "NO_MATCH"}'
nm -gU ./release/assets/mac_x64/libopenimsdk.dylib   | awk '/mark_messages_as_read_by_msg_id/ {print; found=1} END {if(!found) print "NO_MATCH"}'
```

在 windows 上验证（release/assets）：
```bash
x86_64-w64-mingw32-objdump -p ./release/assets/win_x64/libopenimsdk.dll  | awk '/mark_messages_as_read_by_msg_id/ {print; found=1} END {if(!found) print "NO_MATCH"}'
x86_64-w64-mingw32-objdump -p ./release/assets/win_ia32/libopenimsdk.dll | awk '/mark_messages_as_read_by_msg_id/ {print; found=1} END {if(!found) print "NO_MATCH"}'
```

> 若没有导出符号，需要回到 `openim-sdk-cpp` 增补 `go/export.go` 的 `//export mark_messages_as_read_by_msg_id` 并重新交叉编译替换 assets。

## D. 同步到公司 release 目录

公司仓库目录为：
- `openim-sdk-electron/release`

执行：
```bash
cd /Users/wood/IdeaProjects/openim-sdk-electron

rsync -a --delete --exclude='.git' --exclude='.DS_Store' ./lib/ ./release/lib/
cp package.json ./release/package.json
cp README.md ./release/README.md
cp LICENSE ./release/LICENSE

# assets 在 release 中应已是你替换过的“带符号版本”
# 如确实需要同步 assets：
# rsync -a --delete --exclude='.git' --exclude='.DS_Store' ./assets/ ./release/assets/
```

## E. release 版本/元信息校验

1. 版本一致性
```bash
node -p "require('./release/package.json').version"
cat ./release/assets/version
```

2. README 简短引用与 `package.json.repository/bugs/homepage` 指向公司仓库
建议确保以下字段都为公司地址：
- `repository.url`
- `bugs.url`
- `homepage`

## F. 复用约束（避免下次忘）

发布到内网 release 前必须确认：
1. `release/assets` 的动态库导出符号包含 `mark_messages_as_read_by_msg_id`
2. `release/package.json` 的 `repository/bugs/homepage` 指向公司仓库
3. `release/README.md` 为你们约定的简短引用格式
  - `@openim/electron-client-sdk`: `git+http://qdtg.com:43000/FeiZhou/openim-sdk-electron.git#main`  
    版本：`3.8.3-patch.10`
    说明：Electron 客户端 SDK


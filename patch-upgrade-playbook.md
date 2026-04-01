# Patch 升级与发布 Playbook（v3.8.3-patch.10，单条消息已读 API）

本文档用于在上游打新 tag（例如 `v3.8.3-patch.11`）时，把四个仓库的改动与发布产物稳定对齐到同一版本，并确保 Electron 端“单条消息已读”不会因为动态库缺符号而报错。

## 0. 仓库与角色

1. `openim-sdk-core`（Go，核心能力）
   - 实现 IM 的业务能力（会话、消息、已读、同步等）。
   - 在 `v3.8.3-patch.10` 中包含 `MarkMessagesAsReadByMsgID`。

2. `openim-sdk-cpp`（Go + cgo 导出层，产出 dll/dylib/so）
   - 把 `openim-sdk-core` 以 C ABI 形式导出为动态库。
   - 动态库最终是否导出某函数，取决于 `go/export.go` 里是否存在对应 `//export xxx`。

3. `openim-sdk-js-wasm`（WASM/JS SDK，Web 端封装）
   - Web 端直接走 WASM 导出的 JS 全局方法，不依赖 `openim-sdk-cpp` 的 dll/dylib。

4. `openim-sdk-electron`（Electron SDK，FFI 调用 dll/dylib）
   - Electron 端通过 `koffi` 加载 `assets/*/libopenimsdk.*` 并调用其导出符号。
   - 如果资产里的动态库不包含期望符号，调用会直接报错（找不到符号/入口点）。
   - `devDependencies` / `peerDependencies` 中的 `@openim/wasm-client-sdk` 指向内网 Git（`openim-sdk-js-wasm#main`）。**每当 wasm 仓库重编并推送新提交后**，在构建 Electron 前必须**单独强制更新**该依赖（刷新 `package-lock.json` 中解析到的 commit），否则 TS 构建与类型仍可能绑定旧 wasm 包。详见 `build-and-release.md` 章节 **A.1**。

## 1. 强制基线（本 Playbook 针对 v3.8.3-patch.10）

- `openim-sdk-core`：`v3.8.3-patch.10`
- `openim-sdk-cpp`：`v3.8.3-patch.10`
- `openim-sdk-js-wasm`：`v3.8.3-patch.10`
- `openim-sdk-electron`：`v3.8.3-patch.10`

后续 patch（例如 patch11）只需要把 tag 号替换掉并重复相同流程。

## 2. 通用校验点（所有步骤结束后必须过）

### 2.1 JS/WASM 层

- `openim-sdk-js-wasm/release/lib` 中包含 `markMessagesAsReadByMsgID`（JS 与 d.ts）。
- `openim-sdk-js-wasm/release/assets/version` 与 tag 对齐（例如写入 `v3.8.3-patch.10`）。

### 2.2 Electron 原生二进制层（最关键）

- mac（`assets/mac_arm64`、`assets/mac_x64`）
  - `nm -gU libopenimsdk.dylib | grep -E "_mark_messages_as_read_by_msg_id"` 必须命中。
- Windows（`assets/win_x64`、`assets/win_ia32`）
  - `x86_64-w64-mingw32-objdump -p libopenimsdk.dll | grep mark_messages_as_read_by_msg_id` 必须命中。

### 2.3 版本一致性

- 两个 release 公司仓库的 `package.json.version` 与 `assets/version` 必须一致。

## 3. v3.8.3-patch 升级工作线（建议）

建议让每个源码仓库的 `main` 都基于 tag checkout，然后只叠加定制提交，后续再升级 tag 时会更线性，便于同步与复用。

示例（以 js-wasm 为例，其他仓库同理）：

```bash
cd /Users/wood/IdeaProjects/openim-sdk-js-wasm
git fetch --tags
git checkout -B main v3.8.3-patch.10
git status
```

再把定制的提交（暴露 API、补 `.gitignore`、补 `.cursorrules` 等）叠加到新 `main` 上。

## 4. 必做修改：Electron 所需“按 msgID 标记已读”导出符号

### 4.1 关键原因

- `openim-sdk-core` 已支持 `MarkMessagesAsReadByMsgID`。
- 但 Electron 真实调用的是 `openim-sdk-cpp` 生成的动态库（`assets/*/libopenimsdk.*`）。
- 若 `openim-sdk-cpp/go/export.go` 没有导出 `mark_messages_as_read_by_msg_id` 对应 C ABI 符号，动态库导出表里就不会存在该函数，Electron 调用必报错。

### 4.2 在 `openim-sdk-cpp@v3.8.3-patch.10` 修改

修改文件：`openim-sdk-cpp/go/export.go`

目标：新增 `//export mark_messages_as_read_by_msg_id` 并调用 core 的 `open_im_sdk.MarkMessagesAsReadByMsgID`。

新增逻辑参考（按实际文件上下文定位到 `mark_conversation_message_as_read` 附近即可）：

```go
//export mark_messages_as_read_by_msg_id
func mark_messages_as_read_by_msg_id(cCallback C.CB_S_I_S_S cCallback, operationID *C.char, conversationID *C.char, clientMsgIDList *C.char) {
    baseCallback := NewBaseCallback(cCallback, operationID)
    open_im_sdk.MarkMessagesAsReadByMsgID(
        baseCallback,
        C.GoString(operationID),
        C.GoString(conversationID),
        C.GoString(clientMsgIDList),
    )
}
```

注：参数类型/签名必须与 Electron 侧 `koffi` 绑定保持一致（`operationID`、`conversationID`、`clientMsgIDList` 的传参方式）。

### 4.3 重新构建 `openim-sdk-cpp` 动态库（交叉编译）

macOS 生成 dylib（arm64 + x64）：

```bash
cd /Users/wood/IdeaProjects/openim-sdk-cpp

rm -rf shared/ios
mkdir -p shared/ios

GOARCH=arm64 mage buildIOS
cp -f shared/ios/libopenimsdk.dylib /Users/wood/IdeaProjects/<temp>/mac_arm64/libopenimsdk.dylib

rm -f shared/ios/libopenimsdk.dylib
GOARCH=amd64 mage buildIOS
cp -f shared/ios/libopenimsdk.dylib /Users/wood/IdeaProjects/<temp>/mac_x64/libopenimsdk.dylib
```

Windows 生成 dll（用本机 mingw 交叉编译：amd64 + 386）：

```bash
cd /Users/wood/IdeaProjects/openim-sdk-cpp

rm -rf shared/windows
mkdir -p shared/windows

GOARCH=amd64 CC=/opt/homebrew/bin/x86_64-w64-mingw32-gcc CXX=/opt/homebrew/bin/x86_64-w64-mingw32-g++ mage buildWindows
cp -f shared/windows/libopenimsdk.dll /Users/wood/IdeaProjects/<temp>/win_x64/libopenimsdk.dll

GOARCH=386 CC=/opt/homebrew/bin/i686-w64-mingw32-gcc CXX=/opt/homebrew/bin/i686-w64-mingw32-g++ mage buildWindows
cp -f shared/windows/libopenimsdk.dll /Users/wood/IdeaProjects/<temp>/win_ia32/libopenimsdk.dll
```

## 5. 二进制符号验证（构建后必须做）

### 5.1 mac 验证

```bash
nm -gU /path/to/libopenimsdk.dylib | awk '/mark_messages_as_read_by_msg_id/ {print; found=1} END {if(!found) print "NO_MATCH"}'
```

预期：必须出现 `_mark_messages_as_read_by_msg_id`。

### 5.2 Windows 验证

```bash
x86_64-w64-mingw32-objdump -p /path/to/libopenimsdk.dll | awk '/mark_messages_as_read_by_msg_id/ {print; found=1} END {if(!found) print "NO_MATCH"}'
```

预期：必须命中 `mark_messages_as_read_by_msg_id`。

## 6. 替换 `openim-sdk-electron/release` 的 assets（并再次验证）

把新编译产物覆盖到：

- `openim-sdk-electron/release/assets/mac_arm64/libopenimsdk.dylib`
- `openim-sdk-electron/release/assets/mac_x64/libopenimsdk.dylib`
- `openim-sdk-electron/release/assets/win_x64/libopenimsdk.dll`
- `openim-sdk-electron/release/assets/win_ia32/libopenimsdk.dll`

覆盖完，再做一次第 5 节的符号验证，避免复制到错目录/错文件。

## 7. JS/WASM 与 Electron JS/TS 层（定制 API 暴露）

这部分你已经完成，但 Playbook 保留为“升级复用检查点”：

1. `openim-sdk-js-wasm`
   - 确保 SDK 暴露：`markMessagesAsReadByMsgID`
   - 确保对应类型在 d.ts 中也存在

2. `openim-sdk-electron`
   - 确保 MessageModuleApi 暴露 `markMessagesAsReadByMsgID`
   - 确保 `koffi` 绑定到 `mark_messages_as_read_by_msg_id`
   - 只要 assets 的 dylib/dll 导出符号正确，这个层调用就能成功

## 8. 发布与版本对齐（release 目录）

你当前采用的结构（公司仓库只放产物）：

- `openim-sdk-js-wasm/release`
- `openim-sdk-electron/release`

必须做的版本对齐：

- `openim-sdk-js-wasm/release/package.json`：`version = <tag>`
- `openim-sdk-js-wasm/release/assets/version`：写入 `<tag>`（例如 `v3.8.3-patch.10`）
- `openim-sdk-electron/release/package.json`：需要与 `<tag>` 保持一致的策略（按你公司仓库要求）

## 9. 提交时的“禁止 AI 痕迹”规则

为了避免提交信息里出现 `Made-with: Cursor` 等尾注：

- commit message 必须纯业务/纯技术，不带任何 AI/工具署名。
- 如果你本地环境会自动追加尾注，建议使用 git plumbing（例如 `git commit-tree`）生成无尾注提交。

## 10. 升级到 patch11/patch12 的复用方式

当上游出现新 tag（例如 `v3.8.3-patch.11`）：

1. 四个源码仓库都 checkout 基线为新 tag
2. 重复第 4 节的“cpp 导出补符号”检查与合并（如果上游新 tag 里已经导出了该符号，可跳过第 4 节）
3. 重复第 5 节的符号验证，确认 dylib/dll 确实导出了目标符号
4. 重新构建 js-wasm 与 electron release（按你公司的产物目录规则）
5. 更新 `assets/version` 与 `package.json.version` 到新 tag
6. 通过第 2 节的验收清单

## 11. 发布前统一 package.json 元信息

发布到内网公司仓库前，检查并确保四个字段指向公司仓库地址（避免仍指向 GitHub 上游）：

- `repository.url`
- `bugs.url`
- `homepage`


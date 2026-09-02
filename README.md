## 引用（v3.8.3-patch.14-24-g3b940ad0）

- `@openim/electron-client-sdk`: `git+http://qdtg.com:43000/FeiZhou/openim-sdk-electron.git#main`  
  版本：`3.8.3-patch.14-24-g3b940ad0`
  说明：sendMessage/sendMessageNotOss 未传 offlinePushInfo 时不再注入英文兜底文案，改为不推送离线通知（对齐 App 语义）；peer 指向 wasm release `6f83041`。
- 2026-09-02 更新：四平台原生库（mac_arm64/mac_x64 dylib、win_x64/win_ia32 dll）重编，纳入 openim-sdk-cpp 回调内存安全修复（移除共享 CString 全局 use-after-free，cpp `438f9c7`）。JS 无改动。
- **本提交仅推送 GitHub 镜像**（`github.com/itqdtgcom/openim-sdk-electron`），未推内网 origin；内网 main 停留在 `1d942eb`（含 JS 兜底修复、不含本次原生库重编）。拉取请以 GitHub main 为准。

## 引用（v3.8.3-patch.14-24-g3b940ad0）

- `@openim/electron-client-sdk`: `git+http://qdtg.com:43000/FeiZhou/openim-sdk-electron.git#main`  
  版本：`3.8.3-patch.14-24-g3b940ad0`
  说明：sendMessage/sendMessageNotOss 未传 offlinePushInfo 时不再注入英文兜底文案，改为不推送离线通知（对齐 App 语义）；peer 指向 wasm release `6f83041`。原生 dylib/dll 未重编。

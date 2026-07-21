# openim-sdk-electron — 构建与 release

完整流程（上游升级 / 全链路重编 / PC 双路径）：
[`../openim-upgrade-guide.md`](../openim-upgrade-guide.md)

一键重编（含 cpp → assets、wasm、本仓 build、release 同步）：

```bash
/Volumes/LexarSSD/IdeaProjects/scripts/openim-sdk-rebuild-all.sh
```

---

## 本仓仅做 electron 时

```bash
cd /Volumes/LexarSSD/IdeaProjects/openim-sdk-electron

# 若刚重编并推送了 js-wasm，须用已验证的 commit 刷新 lock；合并后再切回 main：
npm install @openim/wasm-client-sdk@git+http://qdtg.com:43000/FeiZhou/openim-sdk-js-wasm.git#371e03f --save-dev --force

npm run build

rsync -a --delete --exclude='.git' --exclude='.DS_Store' ./lib/ ./release/lib/
rsync -a --delete --exclude='.git' --exclude='.DS_Store' ./assets/ ./release/assets/
cp package.json LICENSE ./release/
```

发布前检查：见升级指南 **§5**。

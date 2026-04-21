# openim-sdk-electron：构建与同步 `release/`

完整校验清单与 README 模板见 **`~/IdeaProjects/openim-upgrade-guide.md` §8**。

## 约定

- 不向 GitHub `origin` push；内网发布用 `release/` 子目录（公司 Git）。
- 提交信息禁止 AI 尾注。

## 1. WASM 依赖（重编 wasm 后必做）

`package-lock.json` 会锁死 Git 依赖的 commit。重编并推送内网 `openim-sdk-js-wasm` 后，在本仓库执行：

```bash
cd /Users/wood/IdeaProjects/openim-sdk-electron
npm install @openim/wasm-client-sdk@git+http://qdtg.com:43000/FeiZhou/openim-sdk-js-wasm.git#main --save-dev --force
npm install
npm run build
```

## 2. 同步到 `release/`

```bash
cd /Users/wood/IdeaProjects/openim-sdk-electron
rsync -a --delete --exclude='.git' --exclude='.DS_Store' ./lib/ ./release/lib/
cp package.json LICENSE ./release/
# 需要时同步原生库：
# rsync -a --delete --exclude='.git' --exclude='.DS_Store' ./assets/ ./release/assets/
```

## 3. 发布前

按 **`openim-upgrade-guide.md` §8.2–§8.3** 逐项手工自检并记录结果。

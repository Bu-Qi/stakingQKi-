# QKI 质押提取前端（StakingQKI）

合约：`0x7678699126B9c3f1eC7ecc70C1Df0f1d2C26c8AE`（QKI 链，chainId 20181205）
RPC：`https://rpc1.qkirpc.org`　区块浏览器：`https://scan.qki.dev`

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 页面本体（连接钱包 + 状态 + 取消质押 / 提取 / 领收益）|
| `ethers.umd.min.js` | ethers v6（本地化，不依赖 CDN）|
| `start_ui.bat` | Windows 双击启动本地服务器并打开页面 |

## 本地运行

```bash
cd stake_ui
python -m http.server 8080
# 浏览器打开 http://localhost:8080
```

或者直接双击 `start_ui.bat`。

> 也可以直接双击 `index.html` 打开（file://）；但部分钱包扩展要求在 http(s) 下注入，推荐用上面的方式。

## 部署到阿里云

```bash
# 上传
scp -r stake_ui root@你的服务器IP:/var/www/stake_ui

# 装 nginx（如果还没有）
dnf install -y nginx     # 或 apt install -y nginx
# 配置：把 /var/www/stake_ui 作为静态目录（见下方示例）
```

最小 nginx 配置：

```nginx
server {
    listen 80;
    server_name _;
    root /var/www/stake_ui;
    index index.html;
    location / { try_files $uri $uri/ /index.html; }
}
```

```bash
systemctl enable --now nginx
systemctl reload nginx
```

## 使用流程

1. 点 **连接钱包**（MetaMask 等 EIP-1193 钱包）→ 会自动添加/切换到 QKI 网络
2. 看「当前状态」：已质押、待提取、解锁时间、倒计时
3. **第 1 步**：输入数量 → **取消质押 unstake**（进入 30 天锁定期）
4. **第 2 步**：倒计时归零后 → 输入数量 → **提取 withdraw**
5. 「领取收益 reward」是附加按钮（每 120 秒可领一次）

## 合约行为提醒（从源码读出来的）

- `unstake(amount)`：把 `stakedOf` 转成 `unstakeOf`，**并把 `unstakeAt` 重置为当前时间** —— 意味着如果你分批取消质押，**之前取消的部分也要重新等 30 天**。建议一次全取消。
- `withdraw(amount)`：要求 `unstakeAt + 2592000 < block.timestamp`（严格小于），且提取数量 ≤ `unstakeOf`。
- `reward()`：要求 `stakedOf > 0` 且距上次领取超过 120 秒。
- 合约用 `payable(msg.sender).transfer(amount)` 发 QKI，所以收款方如果是合约，gas 可能不够——用普通钱包没问题。

## 不连钱包

页面顶部有「不连钱包，按地址查询」——输入任意地址即可看它的质押/待提取/解锁时间（只读）。

---

## 部署到 GitHub Pages

1. 在 GitHub 新建一个空仓库（不要勾选 README），比如 `qki-stake-ui`
2. 在本目录执行：

```bash
git remote add origin https://github.com/你的用户名/qki-stake-ui.git
git push -u origin main
```

3. GitHub 仓库页 → **Settings → Pages** → Source 选 **Deploy from a branch** → Branch 选 `main` + `/ (root)` → Save
4. 等 1 分钟，访问：

```
https://你的用户名.github.io/qki-stake-ui/
```

仓库已预置 `.nojekyll`，静态文件会原样发布。

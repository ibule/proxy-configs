# Shadowrocket 配置文件

## 配置文件说明

### main.conf（主配置文件）

**这是唯一需要手动维护的配置文件。**

用于家庭 Wi-Fi 场景，包含完整的代理规则、策略组和分流设置。

### main-away.conf（外出配置文件）

**此文件由 GitHub Actions 自动生成，请勿直接编辑。**

用于蜂窝网络/外出场景，支持 Tailscale 配置。从 `main.conf` 自动生成，具有以下差异：

1. **skip-proxy**：添加了 Tailscale 相关范围
   - `100.64.0.0/10`
   - `*.tailscale.com`
   - `*.tailscale.io`
   - `*.ts.net`

2. **tun-excluded-routes**：移除了 `192.168.0.0/16`
   - 允许家庭局域网流量进入 TUN 接口

3. **always-real-ip**：设置为 Tailscale 域名
   - `*.tailscale.com,*.tailscale.io,*.ts.net`

4. **[Rule] 部分顶部添加了 Tailscale 路由规则**：
   ```
   IP-CIDR,192.168.50.0/24,TAILSCALE,no-resolve
   IP-CIDR,100.64.0.0/10,TAILSCALE,no-resolve
   DOMAIN-SUFFIX,ts.net,TAILSCALE
   ```

## 使用场景切换

在 Shadowrocket 中使用场景（Scene）功能：

- **家庭 Wi-Fi**：使用 `main.conf`
- **蜂窝网络/外出**：使用 `main-away.conf`

## 维护说明

### 如何更新配置

1. **仅编辑 `main.conf`** 进行配置更改
2. 将更改推送到 `main` 分支
3. GitHub Actions 会自动从 `main.conf` 生成并提交 `main-away.conf`
4. 无需手动维护 `main-away.conf`

### 本地生成

如需本地测试生成器：

```bash
python3 scripts/generate-main-away.py
```

此脚本是幂等的，可以安全地重复运行。

### 自动化流程

当 `main.conf` 发生变化时：

1. GitHub Actions 工作流自动触发
2. 运行生成器脚本
3. 如果 `main-away.conf` 有变化，自动提交并推送
4. 提交消息包含 `[skip ci]` 以避免无限循环

也可以在 GitHub Actions 页面手动触发工作流。

## 其他配置

### main-dev.conf

开发/测试配置，手动维护。

# DMIT 测试全攻略：Looking Glass + 测速 IP 完整收录，附各地区套餐对比与最新优惠码

买 VPS 之前，谁不想先摸一摸底？

特别是 DMIT 这种主打中国大陆优化线路的服务商——CN2 GIA、CMIN2、CMI、AS9929，名字一堆，但线路到底快不快、稳不稳，数据说话最直接。本文把 DMIT 各地区的测试地址、测速 IP、Looking Glass 工具全部整理出来，再配上套餐对比和现有优惠码，帮你在下单前把功课做足。

---

## 什么是 DMIT，为什么要先测试

DMIT 是一家成立于 2018 年、专注高端网络线路的 VPS 服务商，核心卖点是对中国大陆的路由优化。旗下产品线按线路质量分为三档：

- **Premium（高级）**：CN2 GIA 回程，延迟最低，稳定性最强，适合对速度敏感的业务
- **Eyeball（眼球）**：CMIN2/CMI 回程，性价比更高，适合流量需求较大的场景
- **Tier 1（基础）**：国际标准线路，价格最亲民，适合非大陆用户或海外项目

问题在于，同一个机房，不同运营商、不同时段、不同地区的体验差异很大。电信用户用 CN2 GIA 爽飞，联通用户未必感受同样明显。所以"测试先行"是选 DMIT 套餐的基本原则。

---

## DMIT 各地区 Looking Glass 测试地址汇总

Looking Glass 是服务器端的网络诊断工具，可以从 DMIT 机房的视角向你的 IP 发起 ping 和 traceroute，看清楚回程路由走哪条线。

| 地区 | Looking Glass 地址 |
|------|-------------------|
| 香港 Tier 1 | [https://lg.dmit.sh/?server=7](https://lg.dmit.sh/?server=7) |
| 洛杉矶 Eyeball | [https://lg.dmit.sh/?server=10](https://lg.dmit.sh/?server=10) |
| 洛杉矶 Premium | [https://lg.dmit.sh/?server=3](https://lg.dmit.sh/?server=3) |

使用方式很简单：打开对应链接，输入你的 IP 地址，选择 traceroute 或 ping，几秒内就能看到路由路径。重点看回程路由里有没有出现 `59.43.x.x`（CN2 GIA 标志性网段），或者 `223.120.x.x`（CMIN2 网段）。

> 小技巧：建议在晚上 8 点到 11 点（北京时间）测一次，这是大陆网络最拥堵的时段，也是最能反映真实体验的窗口。

---

## DMIT 各地区测速 IP 列表

如果你想用 ping、mtr 或者 iperf3 自测，以下是 DMIT 官方提供的各节点测速 IP：

| 地区 / 线路 | 测速 IPv4 | 测速 IPv6 |
|-----------|----------|----------|
| 洛杉矶 Eyeball (CMIN2) | `154.17.226.2` | `2605:52c0:1:3:2c2a:59ff:fe05:65c2` |
| 香港 Tier 1 | `154.12.176.28` | — |
| 洛杉矶 Premium (CN2 GIA) | `174.136.204.135` | — |

**如何用这些 IP 测试：**

bash
# ping 测延迟
ping 154.17.226.2

# mtr 测路由全路径 + 丢包率
mtr --report 154.17.226.2

# 下载速度测试（需目标机器开放）
curl -o /dev/null http://154.17.226.2/100mb.bin


延迟参考（大陆地区正常范围）：
- 洛杉矶节点：120ms–180ms 为正常，Premium CN2 GIA 线路高峰期通常在 140ms 以内
- 香港节点：20ms–40ms 为正常，是大陆用户延迟最低的选项

---

## 路由线路解读：看懂 traceroute 结果

很多新手做完 traceroute 不知道怎么看，这里简单说几个关键点：

**CN2 GIA 特征**：回程路由中出现 `59.43.x.x` 段，说明走的是电信 CN2 GIA 骨干，这是目前大陆优化最好的线路之一，高峰期抗拥堵能力强。

**CMIN2 特征**：回程中出现 `223.120.x.x` 或 `223.119.x.x`，这是中国移动国际的 CMIN2 线路，比普通 CMI 更优化，对移动用户特别友好。

**普通 163/AS4837**：如果回程路由走的是 `202.97.x.x`，那就是电信普通骨干，高峰期容易拥堵，不适合对延迟敏感的场景。

DMIT 的 Premium 系列保证 CN2 GIA 回程，Eyeball 系列保证 CMIN2 回程——这是它比很多杂牌 VPS 强的地方：线路有承诺，不是随机分配。

如果测试结果满意，可以通过 👉 [立即查看 DMIT 套餐](https://www.dmit.io/aff.php?aff=18446) 选购对应节点的服务。

---

## DMIT 全套餐对比表

以下整理了 DMIT 当前全线在售套餐，覆盖洛杉矶、香港、东京三个主要节点（圣何塞不计入，该节点主要面向非大陆用户）。

### 洛杉矶 Eyeball 系列（CMIN2 回程）

| 套餐名 | CPU | 内存 | 硬盘 | 带宽 | 月流量 | 价格 | 购买 |
|--------|-----|------|------|------|--------|------|------|
| TINY | 1核 | 2GB | 20GB | 2Gbps | 1.2TB | $6.90/月（$74.88/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |
| POCKET | 1核 | 2GB | 40GB | 4Gbps | 2TB | $12.90/月（$139.90/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |
| STARTER | 2核 | 2GB | 40GB | 4Gbps | 2.4TB | $16.90/月（$181.90/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |
| MEDIUM | 2核 | 4GB | 80GB | 8Gbps | 4.5TB | $29.90/月（$322.99/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |

> 使用优惠码 **LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF** 可享季付/年付永久 8 折，是目前性价比最高的入门选择。

### 洛杉矶 Premium 系列（CN2 GIA 三网回程）

| 套餐名 | CPU | 内存 | 硬盘 | 带宽 | 月流量 | 价格 | 购买 |
|--------|-----|------|------|------|--------|------|------|
| PRO.TINY | 1核 | 2GB | 20GB | 1Gbps | 1TB | $9.90/月（$88.88/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |
| PRO.POCKET | 2核 | 2GB | 40GB | 4Gbps | 1.5TB | $14.90/月（$159.98/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |
| PRO.STARTER | 2核 | 2GB | 80GB | 10Gbps | 3TB | $29.90/月（$322.99/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |

### 香港 Premium 系列（CN2 GIA + AS9929 + CMI 三网）

| 套餐名 | CPU | 内存 | 硬盘 | 带宽 | 流量 | 价格 | 购买 |
|--------|-----|------|------|------|------|------|------|
| PRO.STARTER | 1核 | 2GB | 40GB | 300Mbps | 500GB | $298/年 | 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |
| PRO.MEDIUM | 2核 | 4GB | 80GB | 500Mbps | 1TB | $498/年起 | 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |

### 香港 Eyeball 系列（CMI 回程）

| 套餐名 | CPU | 内存 | 硬盘 | 带宽 | 月流量 | 价格 | 购买 |
|--------|-----|------|------|------|--------|------|------|
| TINY | 1核 | 1GB | 20GB | 1Gbps | 1TB | $25.90/月（$310.80/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |
| STARTER | 1核 | 2GB | 40GB | 2Gbps | 2TB | $55.90/月（$670.80/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |

### 香港 Tier 1 系列（国际线路，高性价比）

| 套餐名 | CPU | 内存 | 硬盘 | 带宽 | 流量 | 价格 | 购买 |
|--------|-----|------|------|------|------|------|------|
| WEE | 1核 | 0.5GB | 10GB | 10Gbps | 800GB | $3.07/月（$36.90/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |
| TINY | 1核 | 1GB | 20GB | 10Gbps | 1TB | $6.14/月（$73.80/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |

> 使用优惠码 **HKG-T1-ANNUALLY-45OFF-RECUR** 可享年付永久 45 折优惠，是 DMIT 全线折扣力度最大的套餐之一。

### 东京 Premium 系列（CN2 GIA 回程）

| 套餐名 | CPU | 内存 | 硬盘 | 带宽 | 月流量 | 价格 | 购买 |
|--------|-----|------|------|------|--------|------|------|
| PRO.TINY | 1核 | 1GB | 20GB | 1Gbps | 500GB | $21.90/月（$262.80/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |
| PRO.STARTER | 1核 | 2GB | 40GB | 1Gbps | 1TB | $39.90/月（$478.80/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |

### 东京 Eyeball 系列（CMI 回程）

| 套餐名 | CPU | 内存 | 硬盘 | 带宽 | 月流量 | 价格 | 购买 |
|--------|-----|------|------|------|--------|------|------|
| TINY | 1核 | 1GB | 20GB | 1Gbps | 1TB | $25.90/月（$310.80/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |
| STARTER | 1核 | 2GB | 40GB | 2Gbps | 2TB | $55.90/月（$670.80/年）| 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |

### 东京 Tier 1 系列

| 套餐名 | CPU | 内存 | 硬盘 | 带宽 | 月流量 | 价格 | 购买 |
|--------|-----|------|------|------|--------|------|------|
| TINY | 1核 | 1GB | 20GB | 10Gbps | 1TB | $7.00/月起 | 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |
| STARTER | 1核 | 2GB | 40GB | 10Gbps | 2TB | $14.00/月起 | 👉 [购买](https://www.dmit.io/aff.php?aff=18446) |

> 使用优惠码 **2025-TYO-T1-HI-GSL-NON-MONTHLY-30OFF** 可享东京 Tier 1 季付/年付永久 7 折。

---

## 根据测试结果选对套餐

测试完了，该怎么选？有几个简单判断逻辑：

**电信用户优先看延迟**：traceroute 出现 `59.43.x.x` 网段就是 CN2 GIA，洛杉矶 Premium 或香港 Premium 是最优解。延迟敏感业务（游戏加速、实时通信）建议 香港 Premium——地理距离更近，延迟比洛杉矶少 100ms 以上。

**移动/联通用户关注 CMIN2 和 AS9929**：洛杉矶 Eyeball 的 CMIN2 线路对移动用户很友好，价格比 Premium 低不少，但晚高峰依然稳定。联通用户如果看香港节点，Premium 系列包含 AS9929，表现同样出色。

**预算有限但要稳定**：洛杉矶 Eyeball TINY 叠上 20% 循环优惠码，$6.90/月的价格进入 CMIN2 网络，是目前 DMIT 性价比最高的入门配置。

**香港 Tier 1 适合什么人**：延迟极低（20ms–30ms），但走普通国际线路，适合建站、跑爬虫、做数据处理，不特别依赖大陆优化路由的场景。WEE 套餐叠 45% 优惠码年付不到 ¥150，是 DMIT 全线最便宜的选项。

---

## 当前有效优惠码汇总

| 优惠码 | 适用范围 | 折扣 |
|--------|---------|------|
| `LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF` | 洛杉矶 Eyeball 季付/年付 | 永久 8 折 |
| `HKG-T1-ANNUALLY-45OFF-RECUR` | 香港 Tier 1 年付 | 永久 55 折 |
| `2025-TYO-T1-HI-GSL-NON-MONTHLY-30OFF` | 东京 Tier 1 季付/年付 | 永久 7 折 |
| `2025-TYO-T1-HI-GSL-MONTHLY-10OFF` | 东京 Tier 1 月付 | 9 折 |
| `SJC-Unmetered-Annually-30OFF` | 圣何塞不限流量年付 | 7 折 |
| `7L8O3PQTHNXCFS2TXPLP` | 多套餐通用 | 95 折 |

> 优惠码在结账页面填入，建议下单前先确认有效性。部分优惠码要求非月付周期才能使用。

---

## DMIT 使用须知与通用特性

在下单之前，几个基础信息值得了解：

- **虚拟化技术**：全线 KVM，支持自定义内核和系统镜像
- **处理器**：AMD EPYC 系列，性能稳定
- **IP 配置**：标配 1 个 IPv4 + /64 IPv6 段
- **免费换 IP**：每 15 天可申请一次免费更换 IP
- **退款政策**：3 天无理由退款，使用流量不超过 30GB
- **DDoS 防护**：最高 5Tbps 防护能力，高防节点可选

需要注意的是，DMIT 部分热门套餐库存有限，不定期补货。如果你在套餐页看到"Out of Stock"，可以关注 DMIT 官方 Telegram 频道获取补货通知，或者先用 👉 [备用套餐页面](https://www.dmit.io/aff.php?aff=18446) 查看当前可购套餐。

---

## 小结

DMIT 测试不是走过场，它直接决定你的钱花得值不值。用上面的 Looking Glass 工具跑一遍 traceroute，再 ping 一下对应节点的测速 IP，10 分钟内就能对线路质量有清晰判断。

如果你电信或移动用户测试延迟低、路由干净，洛杉矶 Eyeball 叠优惠码是最省钱的起步方案；追求极致延迟的用香港 Premium；预算充足且业务稳定的，洛杉矶 Premium 的 CN2 GIA 三网优化值得长期投入。

用测试数据说话，选最适合自己网络环境的套餐，比盲目跟风任何"测评推荐"都靠谱。

👉 [前往 DMIT 官网查看最新套餐与库存](https://www.dmit.io/aff.php?aff=18446)

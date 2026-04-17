# Stripe Webhook 空密钥漏洞验证工具

> 仅用于安全研究、漏洞复现、补丁验证和自有系统防护检查。
>
> 在未获得明确授权的系统上运行本工具是被禁止的，也可能违反法律、服务条款或组织安全政策。

## 重要免责声明

本仓库中的脚本和说明文档仅面向以下场景：

- 你自己部署、维护或拥有管理权限的测试环境；
- 已获得书面授权的安全测试环境；
- 本地开发环境；
- 用于确认历史漏洞是否已经修复的回归验证；
- 用于安全培训、代码审计和防御性研究。

你不得将本工具用于：

- 未经授权的公网目标；
- 第三方生产系统；
- 扫描、探测、攻击或干扰他人服务；
- 绕过支付、伪造订单、修改余额、薅羊毛或获取任何不当利益；
- 任何违反当地法律法规、平台条款、服务协议或组织制度的行为。

使用本工具造成的任何后果，包括但不限于服务中断、资金损失、账号封禁、数据异常、法律责任、民事赔偿、刑事风险或第三方索赔，均由使用者自行承担。作者和贡献者不对任何直接或间接损失负责，也不为任何未经授权的使用行为背书。

如果你不确定自己是否有测试授权，请不要运行本工具。

## 项目用途

本目录用于验证 `../漏洞.txt` 中描述的 Stripe Webhook 空密钥问题。

历史漏洞条件如下：

- 服务端 `StripeWebhookSecret` 为空；
- Webhook 处理逻辑仍然把空字符串传给 Stripe SDK 做签名验证；
- 请求方可以用空字符串作为 HMAC 密钥生成 `Stripe-Signature`；
- 伪造的 `checkout.session.completed` 事件可能被服务端当作真实支付回调处理。

当前项目看起来已经修复：`controller/topup_stripe.go` 在 `StripeWebhookSecret == ""` 时会直接返回 HTTP `403`，不会继续进入 Stripe SDK 验签，也不会处理订单。

## 文件说明

```text
POC/
├── README.md
├── stripe_empty_webhook_secret_gui.py
└── stripe_empty_webhook_secret_poc.py
```

- `stripe_empty_webhook_secret_gui.py`：图形界面版本，适合手动填写公网测试环境参数。
- `stripe_empty_webhook_secret_poc.py`：命令行版本，适合本地验证、CI 回归或记录测试输出。

两个脚本均只使用 Python 标准库，不需要额外安装依赖。

## 使用前检查清单

运行前请确认：

- 目标系统属于你自己或你已获得明确测试授权；
- 目标环境是测试环境，而不是真实生产收款环境；
- 测试账号、测试订单和测试金额均可回滚；
- 已提前备份或记录测试前的订单状态和用户余额；
- 已确认测试窗口内不会影响真实用户；
- 已准备好测试后恢复数据库状态；
- 已了解脚本会向 `/api/stripe/webhook` 发送一次 POST 请求；
- 已确认自己愿意承担测试行为产生的全部责任。

## GUI 使用方式

启动图形界面：

```bash
python POC/stripe_empty_webhook_secret_gui.py
```

测试公网授权环境时，发送前必须勾选：

- `允许公网/非本地目标`
- `我确认已获得该目标测试授权`

GUI 按钮说明：

- `预览 Payload`：只生成并显示请求内容，不发送。
- `发送请求`：向目标 Webhook 地址发送一次 POST 请求。
- `清空输出`：清空下方输出窗口。

## 命令行使用方式

只预览请求，不发送：

```bash
python POC/stripe_empty_webhook_secret_poc.py --dry-run
```

发送到本地测试实例：

```bash
python POC/stripe_empty_webhook_secret_poc.py
```

显式指定本地目标：

```bash
python POC/stripe_empty_webhook_secret_poc.py --target http://127.0.0.1:3000/api/stripe/webhook
```

发送到已授权的公网测试环境：

```bash
python POC/stripe_empty_webhook_secret_poc.py --target https://example.com/api/stripe/webhook --allow-remote
```

指定测试订单：

```bash
python POC/stripe_empty_webhook_secret_poc.py --target https://example.com/api/stripe/webhook --reference-id ref_test_order --amount-total 100 --allow-remote
```

## 参数说明

### Webhook 地址

填写部署域名加 `/api/stripe/webhook`。

示例：

```text
https://test.example.com/api/stripe/webhook
```

如果应用前面有 Nginx、宝塔、CDN、负载均衡或其他反向代理，应填写外部实际可访问的地址。

### 订单 Reference ID

填写项目本地 Stripe 充值订单号，对应数据库表 `top_ups` 的 `trade_no` 字段。

推荐流程：

1. 使用自己的测试账号登录测试环境。
2. 走一次正常 Stripe 充值流程，创建待支付订单。
3. 不要完成真实付款。
4. 查询最近的 Stripe 待支付订单。
5. 将 `trade_no` 填入 GUI 的 `订单 Reference ID`，或命令行参数 `--reference-id`。

查询示例：

```sql
SELECT id, user_id, amount, money, trade_no, status, create_time
FROM top_ups
WHERE payment_method = 'stripe'
ORDER BY id DESC
LIMIT 5;
```

仅使用满足以下条件的订单：

- `payment_method = 'stripe'`
- 订单仍处于待支付状态；
- 订单属于你的测试账号；
- 金额足够小，便于核对和回滚；
- 不涉及真实用户或真实业务资金。

### amount_total

`amount_total` 是 Stripe Webhook 中的小单位金额字段。

示例：

```text
100
```

当 `currency = usd` 时，`100` 表示 `$1.00`。

注意：本项目完成充值主要依赖本地订单 `trade_no`。`amount_total` 更多用于 Webhook 元数据和日志记录。不要使用大金额进行测试。

### currency

通常填写：

```text
usd
```

如果测试环境使用其他币种，请填写对应的小写币种代码。

### Signing secret

复现历史空密钥条件时保持为空。

如果服务端配置了真实 Stripe Webhook Secret，空密钥伪造签名应被拒绝，通常返回 HTTP `400`。

## 结果判断

测试后必须同时检查：

- HTTP 响应状态码；
- 应用日志；
- `top_ups` 订单状态；
- 测试用户余额或 quota；
- Stripe 后台是否存在真实付款记录。

### 修复生效

常见表现：

- HTTP 返回 `403`，前提是服务端 `StripeWebhookSecret` 为空；
- 测试订单仍然是待支付状态；
- 测试用户余额或 quota 没有变化。

### 签名被拒绝

常见表现：

- HTTP 返回 `400`；
- 服务端通常配置了真实 Stripe Webhook Secret；
- 测试订单和测试用户余额不应变化。

### 需要重点排查

如果出现以下情况，应立即停止测试并检查环境：

- HTTP 返回 `200`；
- 测试订单被标记为支付完成；
- 测试用户余额或 quota 增加；
- Stripe 后台没有对应真实付款。

这可能表示目标环境仍存在风险，或者测试环境配置与预期不一致。

建议立即记录：

- 工具输出；
- 应用日志；
- 测试前后的订单记录；
- 测试前后的用户余额；
- 服务端 Stripe Webhook 配置状态。

随后在测试环境中回滚测试订单或测试账号余额。

### 无响应

GUI 显示 `无响应`，或命令行显示 `HTTP 状态码：无响应` 时，通常不能作为漏洞结论。

常见原因：

- 目标 URL 填写错误；
- 服务器端口未开放；
- 反向代理未转发 `/api/stripe/webhook`；
- WAF、CDN、安全组或防火墙拦截；
- TLS 证书异常；
- 网络超时。

## 安全建议

如果你是系统维护者，建议：

- 不允许空 `StripeWebhookSecret` 进入 Webhook 验签流程；
- 未配置 Stripe Webhook Secret 时直接拒绝处理请求；
- 对支付回调增加订单金额、币种、支付方式和订单状态校验；
- Webhook 处理逻辑保持幂等；
- 对订单完成操作加锁，避免重复回调造成重复充值；
- 在后台配置页明确提示 Stripe Webhook Secret 为必填项；
- 将支付相关日志纳入安全审计；
- 为该场景增加自动化回归测试。

## 负责任披露

如果你在自己的授权测试中发现仍存在问题，请优先：

1. 停止继续扩大测试范围；
2. 保存最小必要证据；
3. 不公开真实目标、真实用户、真实订单或敏感配置；
4. 联系项目维护者或系统负责人；
5. 在修复完成前避免发布可被直接滥用的细节。

## 最后提醒

本工具的存在是为了帮助验证修复和提升防护质量，不是为了攻击真实系统。

请只在你拥有或已获得明确授权的环境中使用。

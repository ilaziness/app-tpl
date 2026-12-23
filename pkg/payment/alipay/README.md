# payment/alipay

支付宝支付驱动。导入本包会通过 `init()` 自动向 `pkg/payment` 注册 `alipay` 厂商（通常通过 `payment/drivers` 间接导入）。

## 使用方式

通过 `payment.Client` 使用，配置以 JSON 形式传入（`alipay.Config` 序列化后的内容）：

```go
import (
    "encoding/json"

    "github.com/ilaziness/app-tpl/pkg/payment"
    "github.com/ilaziness/app-tpl/pkg/payment/alipay"
)

// 导入 alipay 包即自动注册 alipay 驱动
pay := payment.New()

cfg := alipay.Config{
    Enabled:          true,
    Sandbox:          false,
    AppID:            "2021...",
    SignMode:         "key", // key | cert
    PrivateKey:       "-----BEGIN PRIVATE KEY-----...",
    AlipayPublicKey:  "-----BEGIN PUBLIC KEY-----...",
    NotifyURL:        "https://example.com/api/payment/notify/alipay",
    ReturnURL:        "https://example.com/pay/return",
    PCWebEnabled:     true,
    AppEnabled:       false,
}
rawCfg, _ := json.Marshal(cfg)

// PC 网页支付，返回 PayURL
res, err := pay.Create(ctx, payment.ProviderAlipay, payment.ChannelPCWeb, rawCfg, payment.CreateRequest{
    OutTradeNo: "ORDER-001",
    AmountFen:  100,
    Subject:    "订单支付",
    ReturnURL:  "https://example.com/pay/return",
})

// App 支付，返回 AppPayload
res, err = pay.Create(ctx, payment.ProviderAlipay, payment.ChannelApp, rawCfg, payment.CreateRequest{
    OutTradeNo: "ORDER-002",
    AmountFen:  100,
    Subject:    "订单支付",
})

// 回调：Body 为支付宝 x-www-form-urlencoded 原始请求体
n, err := pay.Notify(ctx, payment.ProviderAlipay, rawCfg, payment.NotifyRequest{
    Headers: req.Header,
    Body:    body,
})

// 校验配置
err = pay.ValidateConfig(payment.ProviderAlipay, rawCfg)
```

## Config

| 字段 | 说明 |
|------|------|
| `enabled` | 是否启用 |
| `sandbox` | 是否沙箱环境 |
| `app_id` | 应用 AppID |
| `sign_mode` | 签名模式：`key`（默认）或 `cert` |
| `private_key` | 应用私钥 |
| `alipay_public_key` | 支付宝公钥（`key` 模式必填） |
| `app_cert` / `alipay_public_cert` / `alipay_root_cert` | 证书模式证书内容（`cert` 模式必填） |
| `notify_url` | 异步通知地址（启用时必填，http/https） |
| `return_url` | 同步跳转地址（可选，http/https） |
| `pc_web_enabled` / `app_enabled` | 是否启用对应通道 |

可在保存配置前调用 `pay.ValidateConfig(payment.ProviderAlipay, rawCfg)` 校验；调用 `Create` 时驱动也会再次校验配置（`enabled`、必填项以及对应通道开关），通道未启用时返回 `payment.ErrChannelDisabled`，厂商未启用时返回 `payment.ErrProviderDisabled`。

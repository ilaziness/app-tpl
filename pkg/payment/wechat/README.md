# payment/wechat

微信支付驱动。导入本包会通过 `init()` 自动向 `pkg/payment` 注册 `wechat` 厂商（通常通过 `payment/drivers` 间接导入）。

## 使用方式

通过 `payment.Client` 使用，配置以 JSON 形式传入（`wechat.Config` 序列化后的内容）：

```go
import (
    "encoding/json"

    "github.com/ilaziness/app-tpl/pkg/payment"
    "github.com/ilaziness/app-tpl/pkg/payment/wechat"
)

// 导入 wechat 包即自动注册 wechat 驱动
pay := payment.New()

cfg := wechat.Config{
    Enabled:      true,
    MchID:        "1900000001",
    MchSerialNo:  "SERIAL...",
    APIv3Key:     "32-byte-api-v3-key",
    PrivateKey:   "-----BEGIN PRIVATE KEY-----...",
    AppIDWeb:     "wx...",
    AppIDApp:     "wx...",
    NotifyURL:    "https://example.com/api/payment/notify/wechat",
    PCWebEnabled: true,
    AppEnabled:   false,
}
rawCfg, _ := json.Marshal(cfg)

// PC 网页支付（Native），返回 CodeURL（二维码内容）
res, err := pay.Create(ctx, payment.ProviderWechat, payment.ChannelPCWeb, rawCfg, payment.CreateRequest{
    OutTradeNo: "ORDER-001",
    AmountFen:  100,
    Subject:    "订单支付",
    ClientIP:   "127.0.0.1",
})

// App 支付，返回 AppPayload
res, err = pay.Create(ctx, payment.ProviderWechat, payment.ChannelApp, rawCfg, payment.CreateRequest{
    OutTradeNo: "ORDER-002",
    AmountFen:  100,
    Subject:    "订单支付",
})

// 回调：需传入原始 Body 与请求头（用于验签）
n, err := pay.Notify(ctx, payment.ProviderWechat, rawCfg, payment.NotifyRequest{
    Headers: req.Header,
    Body:    body,
})

err = pay.ValidateConfig(payment.ProviderWechat, rawCfg)
```

## Config

| 字段 | 说明 |
|------|------|
| `enabled` | 是否启用 |
| `mch_id` | 商户号（启用时必填） |
| `mch_serial_no` | 商户证书序列号（启用时必填） |
| `api_v3_key` | APIv3 密钥（启用时必填） |
| `private_key` | 商户私钥（启用时必填） |
| `app_id_web` | 网页/PC 应用 AppID（启用 `pc_web` 时必填） |
| `app_id_app` | App 应用 AppID（启用 `app` 时必填） |
| `notify_url` | 异步通知地址（启用时必填，必须为 https） |
| `pc_web_enabled` / `app_enabled` | 是否启用对应通道 |

回调验签依赖原始请求头和 `Body`（`NotifyRequest.Headers` 与 `NotifyRequest.Body`），不要提前重新编码 Body。可在保存配置前调用 `pay.ValidateConfig(payment.ProviderWechat, rawCfg)` 校验；调用 `Create` 时驱动也会再次校验配置，厂商未启用返回 `payment.ErrProviderDisabled`，通道未启用返回 `payment.ErrChannelDisabled`。

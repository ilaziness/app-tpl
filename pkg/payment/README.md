# payment

与厂商无关的支付门面：定义统一的 `Payment` 接口、请求/响应类型、通道与状态常量，并通过注册表分发到支付宝、微信等驱动实现。

## 基本用法

在进程启动时导入驱动包（单个驱动包，或通过 `payment/drivers` 一次性导入全部），之后调用一次 `payment.New()` 并复用返回的客户端：

```go
import (
    "context"
    "encoding/json"

    "github.com/ilaziness/app-tpl/pkg/payment"
    "github.com/ilaziness/app-tpl/pkg/payment/alipay"
)

// 导入 alipay 包会自动注册 alipay 驱动；如需同时注册所有内置驱动，可改为
// 空白导入 github.com/ilaziness/app-tpl/pkg/payment/drivers
pay := payment.New()

rawCfg, _ := json.Marshal(alipay.Config{
    Enabled:         true,
    AppID:           "...",
    SignMode:        "key",
    PrivateKey:      "...",
    AlipayPublicKey: "...",
    NotifyURL:       "https://example.com/api/payment/notify/alipay",
    PCWebEnabled:    true,
})

result, err := pay.Create(ctx, payment.ProviderAlipay, payment.ChannelPCWeb, rawCfg, payment.CreateRequest{
    OutTradeNo: "ORDER-20240101-001",
    AmountFen:  100, // 金额统一使用分
    Subject:    "订单支付",
    ReturnURL:  "https://example.com/pay/return",
})
if err != nil {
    return err
}
// result.PayURL / result.CodeURL / result.FormHTML / result.AppPayload 按通道返回
```

`payment.New()` 会快照当前已注册的驱动，因此必须在导入驱动包之后再调用。

## 查询、回调与配置校验

```go
q, err := pay.Query(ctx, payment.ProviderAlipay, rawCfg, payment.QueryRequest{
    OutTradeNo: "ORDER-20240101-001",
})

// 在回调 HTTP handler 中传入原始请求头与原始 Body（不要提前重新编码）
n, err := pay.Notify(ctx, payment.ProviderAlipay, rawCfg, payment.NotifyRequest{
    Headers: req.Header,
    Body:    bodyBytes,
})

err = pay.ValidateConfig(payment.ProviderAlipay, rawCfg)
ok := pay.Registered(payment.ProviderWechat)
```

`Notify` 会验签并返回统一结果，其中 `Status` 取值见 `TradeStatusPending` / `TradeStatusSuccess` / `TradeStatusClosed` / `TradeStatusRefund`。

## 金额与错误

```go
fen, err := payment.YuanStringToFen("12.30") // 1230
yuan := payment.FenToYuan(1230)              // "12.30"
```

错误使用 `errors.Is` 判断：`ErrProviderNotRegistered`、`ErrChannelNotRegistered`、`ErrProviderDisabled`、`ErrChannelDisabled`、`ErrInvalidConfig`、`ErrInvalidRequest`、`ErrNotImplemented`。

## 扩展新厂商

实现 `Payment` 接口（可嵌入 `payment.Nop` 只覆盖需要的方法），并在包内 `init()` 中注册：

```go
type myDriver struct{ payment.Nop }

func init() {
    payment.Register("myprovider", myDriver{})
}
```

然后在 `pkg/payment/drivers/drivers.go` 中增加该驱动的空白导入。

## 子包

| 子包 | 说明 |
|------|------|
| `payment/drivers` | 聚合导入所有内置驱动（副作用注册） |
| `payment/alipay` | 支付宝驱动与 `Config` |
| `payment/wechat` | 微信支付驱动与 `Config` |

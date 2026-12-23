# payment/drivers

支付驱动聚合包，仅包含空白导入（副作用注册），用于在进程启动时一次性注册所有内置支付厂商：

```go
import (
    _ "github.com/ilaziness/app-tpl/pkg/payment/drivers"
    "github.com/ilaziness/app-tpl/pkg/payment"
)

pay := payment.New()
```

当前导入的驱动：

- `pkg/payment/alipay`：注册 `alipay`
- `pkg/payment/wechat`：注册 `wechat`

新增支付驱动时，在对应子包 `init()` 中调用 `payment.Register`，并在此文件补充空白导入。注意必须在导入驱动之后调用 `payment.New()`。

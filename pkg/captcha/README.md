# captcha

验证码能力包，定义统一的 `Captcha` 接口，提供两类实现：

- `NewPNG` / `New`：基于 `base64Captcha` 的图像字符验证码
- `NewGo`：基于 `go-captcha/v2` 的行为验证码（点选文字、点选图形、滑动、拖拽、旋转）

业务侧只依赖 `Captcha` 接口，通过构造函数注入选型。校验均为一次性：无论成功或失败，同一 `ID` 都不能再次校验。

## 统一接口

```go
type Captcha interface {
    Generate(ctx context.Context, scene string) (*Challenge, error)
    Verify(ctx context.Context, id, answer string) error
}
```

`Challenge` 字段：

| 字段 | 说明 |
|------|------|
| `ID` | 验证码唯一标识，校验时原样带回 |
| `Type` | 类型：`image` / `click_text` / `click_shape` / `slide` / `drag` / `rotate` |
| `MasterImage` | 主图 data URI |
| `ThumbImage` | 缩略图 / 拼图块 / 待旋转图 data URI |
| `ThumbX` / `ThumbY` | 拼图块在主图上的展示起始坐标 |
| `ThumbWidth` / `ThumbHeight` | 拼图块或缩略图尺寸 |
| `ExpiresIn` | 有效期（秒） |

校验失败通过 `errors.Is` 区分：

- `captcha.ErrNotFound`：不存在、已过期或已作废
- `captcha.ErrNotMatched`：答案不匹配

## 图像字符验证码（PNG）

```go
// 默认值：4 位、120x32、6 个噪点、5 分钟有效期
c := captcha.NewPNG(
    captcha.WithLength(4),
    captcha.WithSize(120, 32),
    captcha.WithNoiseCount(6),
    captcha.WithExpireTTL(5*time.Minute),
)

ch, err := c.Generate(ctx, "login")
if err != nil {
    return err
}
// 前端使用 ch.ID 与 ch.MasterImage 展示

err = c.Verify(ctx, ch.ID, userAnswer)
```

- `New` 等价于 `NewPNG`，保留兼容旧调用。
- 未注入 store 时使用内置内存 store；多实例部署可注入共享存储：

```go
c := captcha.NewPNG(captcha.WithCacheStore(cacheInstance, 5*time.Minute))
// 或传 base64Captcha.Store
c := captcha.NewPNG(captcha.WithStore(captcha.NewCacheStore(cacheInstance, 5*time.Minute)))
```

图像码答案比对为 `TrimSpace` + 大小写不敏感。

## 行为验证码（Go）

```go
// 默认值：单次挑战 5 分钟、形式缓存 10 分钟、校验容差 5
c, err := captcha.NewGo(
    captcha.WithGoCache(cacheInstance), // 可选；未注入时使用进程内 TTL 存储
    captcha.WithGoExpireTTL(3*time.Minute),
    captcha.WithFormTypeTTL(10*time.Minute),
    captcha.WithValidatePadding(5),
)
if err != nil {
    return err
}

ch, err := c.Generate(ctx, "login")
```

行为验证码的展示形式（`Type`）在实例内全局随机并缓存 `FormTypeTTL`，所有用户共享同一形式，不是按请求随机切换。当前 PNG 与 Go 实现的 `scene` 参数均保留在接口中，但暂不参与存储 key 的区分。

不同形式的答案均为 JSON 字符串：

| 类型 | 答案格式 |
|------|----------|
| `click_text` / `click_shape` | `{"dots":[{"x":12,"y":34},{"x":56,"y":78}]}` |
| `slide` / `drag` | `{"x":123,"y":56}` |
| `rotate` | `{"angle":46}` |

坐标和角度允许小数，服务端会四舍五入后按 `Padding` 容差校验。业务侧将 `ch` 的字段映射到接口响应 DTO 返回，前端按 `ch.Type` 决定渲染与交互方式。

## 错误处理

```go
switch {
case errors.Is(err, captcha.ErrNotFound):
    // 验证码不存在或已作废
case errors.Is(err, captcha.ErrNotMatched):
    // 答案错误（本次验证码同样已作废）
}
```

## 注意事项

- 每个 `ID` 只能校验一次，失败后也不能重试，前端需引导用户刷新验证码。
- `NewGo` 初始化时会加载内置背景图、字体等资源，建议在应用启动时创建一次并复用。
- 本包不依赖 `internal/*`，可独立复用。

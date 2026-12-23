# event

可复用的进程内事件总线：支持同步/异步分发、订阅优先级、通配符订阅、取消订阅、panic 恢复与关闭等待。

本包不依赖应用的 `internal` 包。具体业务事件名、载荷类型与发布辅助函数建议放在应用侧的 `internal/event` 中，基于本包封装。

## 基本用法

```go
import (
    "context"

    "github.com/ilaziness/app-tpl/pkg/event"
    "go.uber.org/zap"
)

bus := event.NewEventBusWithLogger(logger) // 不传 logger 可用 event.NewEventBus()
defer bus.Close()

ctx := context.Background()

// 同步订阅（默认普通优先级）
unsub, err := bus.Subscribe("user.created", func(ctx context.Context, e *event.Event) error {
    // e.Payload 为事件数据
    return nil
})
if err != nil {
    return err
}
defer unsub()

// 发布事件；Timestamp 为零值时自动填充
if err := bus.Publish(ctx, &event.Event{
    Name:    "user.created",
    Payload: userID,
}); err != nil {
    return err
}
```

`Publish` 返回的错误只表示总线状态（如已关闭）；具体 handler 返回的错误会记录到 logger，不会中断其他订阅者。handler 内的 panic 也会被恢复并记录日志。

## 订阅选项

```go
bus.Subscribe("order.paid", handler, event.SubscriptionOptions{
    Async:    true,             // 异步执行
    Priority: event.PriorityHigh,
})
```

优先级常量：`PriorityLow`、`PriorityNormal`（默认，零值）、`PriorityHigh`。高优先级先执行，同优先级按注册顺序执行，遍历顺序稳定。

## 通配符订阅

```go
unsub, err := bus.SubscribeWildcard("user.*", func(ctx context.Context, e *event.Event) error {
    // 匹配 user.created / user.deleted 等
    return nil
})
defer unsub()
```

模式规则与 `filepath.Match` 一致，非法模式返回 `event.ErrInvalidPattern`。`Subscribe` 对单个事件名最多允许 1000 个订阅，超出返回 `event.ErrMaxSubscribers`（`SubscribeWildcard` 当前未做数量限制）。

## 关闭与错误

```go
if err := bus.Close(); err != nil {
    return err
}
// 关闭后再 Publish / Subscribe 返回 event.ErrClosed
```

`Close` 会等待所有已入队的异步 handler 执行完成。判断错误可使用：

- `event.ErrClosed`
- `event.ErrMaxSubscribers`
- `event.ErrInvalidPattern`

## 主要 API

| API | 说明 |
|-----|------|
| `NewEventBus` / `NewEventBusWithLogger` | 创建事件总线 |
| `Publish(ctx, event)` | 发布事件 |
| `Subscribe(name, handler, opts...)` | 订阅指定事件，返回取消函数 |
| `SubscribeWildcard(pattern, handler, opts...)` | 通配符订阅，返回取消函数 |
| `Close()` | 关闭总线并等待异步任务 |
| `Event` / `EventHandler` / `SubscriptionOptions` | 事件与订阅模型 |

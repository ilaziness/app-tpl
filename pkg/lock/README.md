# lock

通用分布式锁能力包，提供 Redis 与本地内存两种实现，调用方通过 `Locker` 接口屏蔽底层差异。

## 基本用法

```go
import (
    "context"
    "errors"
    "time"

    "github.com/ilaziness/app-tpl/pkg/lock"
)

l, err := locker.Lock(ctx, "order:123", lock.WithTTL(10*time.Second))
if errors.Is(err, lock.ErrLockNotHeld) {
    // 锁已被其他调用方持有，按业务决定重试或直接返回冲突
    return nil
}
if err != nil {
    return err
}
defer func() {
    _ = l.Release(ctx)
}()

// 执行临界区业务
```

- `Lock` 获取成功返回 `Lock`，业务完成后调用 `Release`。
- 抢锁失败返回 `lock.ErrLockNotHeld`，其他底层错误原样返回。
- `WithTTL` 设置锁自动过期时间，默认 30 秒，防止进程崩溃导致死锁。
- `Release` 幂等：锁已过期或被他人抢占时返回 `nil`。

## 选择实现

```go
// Redis 实现（多实例部署使用）
locker := lock.NewRedisLocker(rdb)

// 本地内存实现（仅单进程互斥）
locker := lock.NewMemoryLocker()

// 工厂：传入 Redis 客户端则用 Redis，未传入（或 typed-nil）自动降级为内存锁
locker := lock.NewLockerFactory(lock.LockerFactoryOptions{
    RedisClient: rdb,
}).Create()
```

`NewRedisLocker` 传入 nil client 会 panic，未启用 Redis 时请使用 `LockerFactory` 自动降级。Redis 锁采用无重试策略（`NoRetry`），抢锁失败会立即返回 `ErrLockNotHeld`，需要等待时由调用方自行重试；锁到期自动失效，不会自动续期。

内存锁只在单进程内互斥，多实例部署时不能跨进程互斥，必要时应配合数据库唯一索引等兜底。

## 与 pkg/scheduler 的区别

`pkg/lock` 面向短临界区互斥，不提供自动续期；`pkg/scheduler.LockProvider` 用于调度器选主，支持心跳续期。详见 `pkg/scheduler/README.md`。

## 主要 API

| API | 说明 |
|-----|------|
| `Locker.Lock(ctx, key, opts...)` | 尝试获取锁 |
| `Lock.Release(ctx)` | 释放锁 |
| `WithTTL(ttl)` | 设置锁 TTL（默认 30s） |
| `NewRedisLocker(client)` | 创建 Redis 锁 |
| `NewMemoryLocker()` | 创建内存锁 |
| `NewLockerFactory(opts).Create()` | 按是否提供 Redis 自动选型 |
| `ErrLockNotHeld` | 锁未获取到/被占用 |

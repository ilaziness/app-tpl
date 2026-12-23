# cache

可复用的缓存基础包：定义统一 `Cache` 接口，内置内存（Ristretto）、Redis、二级缓存（内存 + Redis）和空实现，并提供工厂、Key 生成器与错误判断辅助函数。

本包不依赖应用的 `internal` 包，可在其他项目中直接复用。

## 基本用法

```go
import (
    "context"
    "errors"
    "time"

    "github.com/ilaziness/app-tpl/pkg/cache"
)

c, err := cache.NewMemoryCache(cache.MemoryCacheConfig{
    NumCounters: 10000,
    MaxCost:     1000,
    BufferItems: 64,
})
if err != nil {
    return err
}
defer c.Close()

ctx := context.Background()
if err := c.Set(ctx, "user:1", "alice", time.Minute); err != nil {
    return err
}

v, err := c.Get(ctx, "user:1")
if errors.Is(err, cache.ErrCacheMiss) {
    // 未命中，回源数据库
} else if err != nil {
    return err
}
```

`Set` 的 `ttl <= 0` 时行为由具体实现决定：Redis 使用 `DefaultTTL`（未配置时默认 1 小时）；内存实现直接传 0 给 Ristretto，表示永不过期。内存与 Redis 实现对空 key 返回 `ErrInvalidKey`。

## 通过工厂创建

`Factory` 适合在应用组装层按配置选择驱动（`memory` / `redis` / `multi`）。`Enabled=false` 时返回 `NopCache`，所有 `Get` 都未命中，调用方自然回源。

```go
c, err := cache.NewFactory(cache.FactoryConfig{
    Enabled: true,
    Driver:  "redis",
    Redis: cache.RedisCacheConfig{
        KeyPrefix:  "app:",
        DefaultTTL: time.Hour,
    },
    // 推荐复用应用已有的 redis 客户端，此时 Close 不会关闭该客户端
    RedisClient: rdb,
}).Create()
if err != nil {
    return err
}
defer c.Close()
```

未传 `RedisClient` 时，工厂会使用 `RedisOptions` 自行创建并持有客户端（`Addr` / `Password` / `DB` / `PoolSize` 等）。Redis key 默认前缀为 `app:`，默认 TTL 为 1 小时，可通过 `RedisCacheConfig` 覆盖。

## Redis 与多级缓存

```go
// 自行创建并持有连接（会 Ping 校验连通性）
redisCache, err := cache.NewRedisCache(
    cache.RedisCacheConfig{KeyPrefix: "app:", DefaultTTL: time.Hour},
    cache.RedisOptions{Addr: "127.0.0.1:6379"},
)

// 或复用已有客户端（不负责关闭）
redisCache, err := cache.NewRedisCacheFromClient(
    cache.RedisCacheConfig{KeyPrefix: "app:"}, rdb,
)

// 二级缓存：Get 先查 L1(内存)，未命中查 L2(Redis)，命中后异步回填 L1
multi := cache.NewMultiCache(memoryCache, redisCache)
defer multi.Close()
```

Redis 实现会以 JSON 序列化和反序列化值，读取后类型可能与写入时略有差异（例如数字为 `float64`）。

## Key 生成

```go
kg := cache.NewDefaultKeyGenerator()
key := kg.Generate("user", "123", "profile") // "user:123:profile"
```

## 错误判断

`CacheError` 携带 `Code`、`Message` 并支持 `Unwrap`。可使用辅助函数判断：

```go
cache.IsCacheMiss(err)        // errors.Is(err, cache.ErrCacheMiss)
cache.IsInvalidKey(err)       // errors.Is(err, cache.ErrInvalidKey)
cache.IsCacheUnavailable(err) // errors.Is(err, cache.ErrCacheUnavailable)
```

## 主要 API

| API | 说明 |
|-----|------|
| `Cache` | `Get` / `Set` / `Delete` / `Exists` / `Clear` / `Close` |
| `NewMemoryCache` | 进程内 Ristretto 缓存 |
| `NewRedisCache` / `NewRedisCacheFromClient` | Redis 缓存 |
| `NewMultiCache` | 二级缓存 |
| `NewNopCache` | 空实现（禁用缓存时使用） |
| `NewFactory` / `Factory.Create` | 按配置创建缓存实例 |
| `NewDefaultKeyGenerator` | 以 `:` 拼接结构化 key |

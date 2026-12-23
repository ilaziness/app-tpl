# objectstorage

云对象存储驱动包，支持阿里云 OSS、腾讯云 COS、七牛云 Kodo，通过 `Storage` 接口统一上传、删除与公开 URL 生成。

本包不含业务逻辑，可独立复用。

## 基本用法

```go
import (
    "bytes"
    "context"

    "github.com/ilaziness/app-tpl/pkg/objectstorage"
)

store, err := objectstorage.New(objectstorage.ProviderAliyun, objectstorage.Config{
    Bucket:    "my-bucket",
    Region:    "oss-cn-hangzhou",
    Endpoint:  "", // 可选自定义 endpoint
    AccessKey: "access-key",
    SecretKey: "secret-key",
    CDNDomain: "https://cdn.example.com", // 必填，必须为 https 且不带路径
})
if err != nil {
    return err
}

ctx := context.Background()
data := []byte("hello")
if err := store.Put(ctx, "texts/hello.txt", bytes.NewReader(data), int64(len(data)), "text/plain"); err != nil {
    return err
}

url := store.PublicURL("avatars/1.png") // 始终基于 CDNDomain 拼接
if err := store.Delete(ctx, "avatars/1.png"); err != nil {
    return err
}
```

Provider 常量：`ProviderAliyun`（`aliyun`）、`ProviderTencent`（`tencent`）、`ProviderQiniu`（`qiniu`）。也可以直接调用 `NewAliyun` / `NewTencent` / `NewQiniu`。

各驱动的 `Region` / `Endpoint` 约定：

- 阿里云：`Region` 或 `Endpoint` 至少填一个；`Region` 可写 `oss-cn-hangzhou` 或 `cn-hangzhou`（自动补 `oss-` 前缀）。
- 腾讯云：`Region` 必填（如 `ap-guangzhou`）；`Endpoint` 可选，用于覆盖 Bucket URL。
- 七牛云：`Region` 可选，映射到常见 zone（如 `z0` / `cn-east-1` / `huadong`），未匹配时交由 SDK 自动识别；`Endpoint` 未使用。

## 配置校验与工具函数

- `Config.Validate()` 校验必填项：`Bucket`、`AccessKey`、`SecretKey`、`CDNDomain`；`New` 会先规范化 CDN 域名再校验。
- `CDNDomain` 必须是 `https://` 域名，不能包含路径、查询参数、fragment 或凭据。
- `NormalizeCDNDomain(raw)` 规范化域名（去尾部斜杠），空串返回 `("", nil)`。
- `JoinPublicURL(cdnDomain, key)` 拼接公开访问地址。

## 主要 API

| API | 说明 |
|-----|------|
| `New(provider, cfg)` | 按 provider 创建 Storage |
| `NewAliyun` / `NewTencent` / `NewQiniu` | 直接创建指定驱动 |
| `Storage.Put(ctx, key, reader, size, contentType)` | 上传对象 |
| `Storage.Delete(ctx, key)` | 删除对象 |
| `Storage.PublicURL(key)` | 生成 CDN 公开访问 URL |
| `Storage.Name()` | 返回驱动名称 |

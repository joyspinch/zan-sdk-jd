# Zan.Sdk.Jd - 京东开放平台（JOS）官方 SDK

`Zan.Sdk.Jd` 是京东官方 `jos-net-open-api-sdk-2.0`（C#）的 100% 强类型 Zan 版本。

覆盖全部 212 个 Domain 实体、211 个 Request、211 个 Response 和 44 个核心 API 模块（商品、订单、物流仓储、售后、营销、结算等）。

---

## 快速开始

```zan
using System;
using Zan.Sdk.Jd;
using Zan.Sdk.Jd.Api.Ware;

class Program {
    static async void Main() {
        JdClient client = new JdClient("your-app-key", "your-app-secret");
        client.SetAccessToken("oauth-access-token");
        JdWareApi wareApi = new JdWareApi(client);

        WareReadSearchWare4ValidRequest request = new WareReadSearchWare4ValidRequest();
        request.SearchKey("钢笔").PageNo(1).PageSize(50);

        try {
            WareReadSearchWare4ValidResponse result = await wareApi.ReadSearchWare4ValidAsync(request);
            Console.WriteLine("商品总数: " + result.page.totalItem.ToString());
        } catch (JdException e) {
            Console.WriteLine("调用失败: " + e.Code + " / " + e.Message);
        }
    }
}
```

更多 API 与模块细节请查阅：[`src/Zan/Sdk/Jd/README.md`](src/Zan/Sdk/Jd/README.md)。

## 重新生成

将 `JD_SDK_SRC` 指向包含 `Domain`、`Request` 和 `Response` 的 `jos-net-open-api-sdk-2.0` 源码目录，再运行 `python scripts/generate_jd_sdk.py`。

## 在 Windows 上验证

仓库已包含生成的源码。使用 [zan-lang](https://github.com/joyspinch/zan-lang) 的编译器和 `packages/` 中的 `Zan.Sdk.Core` 等依赖即可运行测试。以下 PowerShell 命令假定本仓库位于 `zan-packages-split/` 下，`zan-lang/` 与该目录同级。在本仓库根目录运行，检查输出是否与 `tests/sdk_jd.out` 一致。

```powershell
$zan = Resolve-Path ../../zan-lang
$roots = foreach ($dep in 'Sdk.Core','Json','Net','Security','Text','Diagnostics','IO') {
    '-I'
    "$zan/packages/Zan.$dep/src"
}
New-Item -ItemType Directory -Force build | Out-Null
& "$zan/build/zanc.exe" tests/sdk_jd.zan --auto-stdlib --no-packages -I ./src @roots -o build/sdk_jd.exe
if ($LASTEXITCODE -eq 0) { & ./build/sdk_jd.exe }
```

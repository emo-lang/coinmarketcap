# CoinMarketCap 客户端（Emo）

一个用于 CoinMarketCap Pro API 最新报价接口的小型 Emo 客户端。传入 CoinMarketCap API key 后，它可以获取 BTC、ETH、SOL 以 USDT 计价的最新价格，并用 `Price` 值返回。

## 功能

- 通过标准 `http` 包查询 `https://pro-api.coinmarketcap.com/v3/cryptocurrency/quotes/latest`。
- `Symbol` 枚举（`btc`、`eth`、`sol`）映射到 CoinMarketCap ID `1`、`1027` 和 `5426`。
- `Convert` 枚举（`usdt`）映射到 `"USDT"`。
- 使用标准 `json` 包解码响应，保留每一项的 `slug` 和价格。

## 环境要求

- Emo 工具链（`emo`）
- `c` 目标所需的 C 编译器（如 Apple clang）
- 运行时 TLS 所需的 OpenSSL 开发文件（Linux：`libssl-dev` 或等价包；macOS：`openssl@3`，例如通过 Homebrew 安装）
- 可访问 `pro-api.coinmarketcap.com` 的网络
- CoinMarketCap Pro API key

## 快速开始

1. 从模板创建 `.env` 文件并填入你的 API key：

   ```bash
   cp .env.example .env
   ```

   ```dotenv
   API_KEY="your-cmc-api-key"
   ```

   `.env` 已写入 `.gitignore`，key 不会进入版本控制。

2. 运行程序：

   ```bash
   emo run main.emo
   ```

   `main.emo` 通过 `dotenv` 包加载 `.env`，再经由 `os.getenv` 读取 `API_KEY`。

程序会为每个币种打印一行：

```text
bitcoin: <price>
ethereum: <price>
solana: <price>
```

实际数值来自线上 API。

## 构建

使用以下命令为 `c` 目标编译：

```bash
emo build -t c main.emo
```

在 macOS 上，链接器默认不会搜索 Homebrew 的 OpenSSL，需要显式指定 `openssl@3`：

```bash
emo build -t c \
  --cclib=-L/opt/homebrew/opt/openssl@3/lib \
  --cclib=-lssl --cclib=-lcrypto \
  main.emo
```

使用 `emo check package.emo` 可以在不构建的情况下做类型检查。

## 配置

- **API key**：从 `.env` 中的 `API_KEY` 变量读取，传给 `src.lib.Client.new`，并以 `X-CMC_PRO_API_KEY` 请求头发送。不要提交真实的 key。
- **代理与超时**：`Client.client()` 当前使用 `http.with_proxy("127.0.0.1:7892")` 和 `with_timeout(10.0)`，并发送 `Accept: application/json`。如果你的环境不同，请在 `src/lib.emo` 中调整。

## API

`src.lib.Client`：

| 成员 | 说明 |
| --- | --- |
| `Client.new(api_key String)` | 用给定的 API key 创建客户端。 |
| `prices(coins Array[Symbol], convert Convert) Array[Price]` | 获取指定币种与换算单位的最新价格。 |
| `symbol_param(coins Array[Symbol]) String` | 生成逗号分隔的 CoinMarketCap ID 列表，例如 `"1,1027,5426"`。 |
| `select_prices(body String) Array[Price]` | 解码响应体并提取 `slug` 与价格。 |
| `url() String` | 返回报价接口 URL。 |
| `client() http.Client` | 返回配置好的 HTTP 客户端。 |

`src.lib.Price`：

- `Price.new(slug String, price Float64)`
- 字段：`slug String`、`price Float64`

`src.lib` 辅助函数：

- `symbol_to_s(sym Symbol) String` —— 把 `btc`、`eth`、`sol` 映射为 `"1"`、`"1027"`、`"5426"`。
- `convert_to_s(convert Convert) String` —— 把 `usdt` 映射为 `"USDT"`。

## 项目结构

```text
.
├── main.emo          # 示例入口
├── package.emo       # 包清单
├── package.lock      # 锁定的依赖版本
├── .env.example      # API key 模板
├── src/
│   └── lib.emo       # Client、Price、Symbol、Convert
└── test/
    └── coins.emo     # 符号映射单元测试
```

## 测试

运行测试：

```bash
emo test
```

测试会检查 `btc` 与 `eth` 的 `Client.symbol_param` 和 `symbol_to_s`。

## 说明

- 包清单声明了 `c` 目标。
- 依赖固定在 `package.emo` 与 `package.lock` 中：直接依赖为 `os`、`dotenv`、`json` 和 `http`；锁文件还解析出传递依赖 `float`、`net` 和 `time`。
- `select_prices` 期望响应的 `data` 字段是 JSON 数组，且每一项的 `quote` 字段也是 JSON 数组、首项包含 `price`；不匹配的项价格保持为 `0.0`。

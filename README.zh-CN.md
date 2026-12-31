<div align="center">
  <img src=".github/assets/banner.png" alt="Foundry 横幅" />

&nbsp;

[![Github Actions][gha-badge]][gha-url] [![Telegram Chat][tg-badge]][tg-url] [![Telegram Support][tg-support-badge]][tg-support-url]

[gha-badge]: https://img.shields.io/github/actions/workflow/status/foundry-rs/foundry/test.yml?branch=master&style=flat-square
[gha-url]: https://github.com/foundry-rs/foundry/actions
[tg-badge]: https://img.shields.io/endpoint?color=neon&logo=telegram&label=chat&style=flat-square&url=https%3A%2F%2Ftg.sumanjay.workers.dev%2Ffoundry_rs
[tg-url]: https://t.me/foundry_rs
[tg-support-badge]: https://img.shields.io/endpoint?color=neon&logo=telegram&label=support&style=flat-square&url=https%3A%2F%2Ftg.sumanjay.workers.dev%2Ffoundry_support
[tg-support-url]: https://t.me/foundry_support

**[安装](https://getfoundry.sh/getting-started/installation)**
| [文档][foundry-docs]
| [基准测试](https://www.getfoundry.sh/benchmarks)
| [开发者指南](./docs/dev/README.md)
| [参与贡献](./CONTRIBUTING.md)
| [Crate 文档](https://foundry-rs.github.io/foundry)
| [English](./README.md)

</div>

---

Foundry 是一套使用 Rust 编写的以太坊应用开发工具，快速、可移植且模块化。

- [**Forge**](https://getfoundry.sh/forge) — 构建、测试、模糊测试、调试和部署 Solidity 合约。
- [**Cast**](https://getfoundry.sh/cast) — 用于与 EVM 智能合约交互、发送交易和获取链上数据的瑞士军刀。
- [**Anvil**](https://getfoundry.sh/anvil) — 快速的本地以太坊开发节点。
- [**Chisel**](https://getfoundry.sh/chisel) — 快速、实用且信息丰富的 Solidity REPL。

![演示](.github/assets/demo.gif)

## 安装

```sh
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

更多详情请参阅[安装指南](https://getfoundry.sh/getting-started/installation)。

## 快速开始

初始化新项目、构建并运行测试：

```sh
forge init counter && cd counter
forge build
forge test
```

与在线网络交互：

```sh
cast block-number --rpc-url https://eth.merkle.io
cast balance vitalik.eth --ether --rpc-url https://eth.merkle.io
```

在本地分叉主网：

```sh
anvil --fork-url https://eth.merkle.io
```

请阅读 [Foundry 文档][foundry-docs]以了解更多信息。

### Solidity 编辑器集成

安装 VS Code 后，在 Solidity 项目的终端中运行 `forge lsp`。
Forge 会在 VS Code 扩展开发宿主中打开该项目，并使用其内置的 Solidity 扩展。
无需检出 Foundry 仓库、构建扩展或单独安装 Solar。设置方法和客户端开发说明请参阅[编辑器指南](editors/README.md)。

对于其他编辑器，请将 Solidity 语言服务器命令配置为 `forge lsp --stdio`。
标准输入被重定向时，直接运行 `forge lsp` 仍会以服务器模式运行；`forge lsp --vscode` 则会显式打开 VS Code。
Solar 会自动使用项目中的 `foundry.toml`、工作区文件夹、重映射和 `evm_version`。

Solar 默认的 flycheck 会使用启动服务器时所用的同一个 Forge 可执行文件运行 `forge lint --json`。
Solar 现有的 `initializationOptions.forgePath` 选项可覆盖该可执行文件路径。

`forge lsp` 遵循 Forge 常规的环境设置、全局选项解析和命令分发流程。
在服务器模式下，项目 dotenv 警告会写入 stderr，从而将 stdout 保留给 LSP 传输。

## 参与贡献

欢迎并非常感谢各位贡献！请先阅读[贡献指南](./CONTRIBUTING.md)。

欢迎加入我们的 [Telegram 群组][tg-url]，一起交流 Foundry 开发。

## 支持

遇到问题？请查阅 [Foundry 文档][foundry-docs]、加入[支持 Telegram 群组][tg-support-url]，或[提交 issue](https://github.com/foundry-rs/foundry/issues/new)。

#### 许可证

<sup>
您可以选择依据 <a href="LICENSE-APACHE">Apache License 2.0</a> 或 <a href="LICENSE-MIT">MIT 许可证</a> 获得许可。
</sup>

<br>

<sub>
除非您明确声明另有约定，否则您有意提交以纳入这些 crate 的任何贡献（定义见 Apache-2.0 许可证）均按上述双重许可，不附加任何其他条款或条件。
</sub>

[foundry-docs]: https://getfoundry.sh

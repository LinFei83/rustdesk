# 自定义 RustDesk 服务器配置指南

本文档说明如何使用 GitHub Secrets 来配置自定义的 RustDesk 服务器地址和公钥。

## 配置说明

为了在编译时使用您自己的服务器配置而不是官方服务器，您需要在 GitHub 仓库中设置以下机密变量。

### 需要配置的 GitHub Secrets

1. **RENDEZVOUS_SERVERS** - 您的中继服务器地址
   - 格式：服务器域名或 IP 地址
   - 示例：`rs.example.com` 或 `192.168.1.100`
   - 支持多个服务器：使用逗号分隔，例如 `server1.com,server2.com`

2. **RS_PUB_KEY** - 您的服务器公钥
   - 格式：Base64 编码的公钥字符串
   - 示例：`YourBase64EncodedPublicKeyHere=`

3. **DEFAULT_PASSWORD** - 默认密码（可选）
   - 格式：字符串
   - 用途：设置客户端的默认密码
   - 示例：`MySecurePassword123`
   - 注意：如果不设置此变量，则不会设置默认密码

### 如何设置 GitHub Secrets

1. 进入您的 GitHub 仓库页面
2. 点击 `Settings`（设置）
3. 在左侧菜单中找到 `Secrets and variables` > `Actions`
4. 点击 `New repository secret` 按钮
5. 依次添加以下机密变量：
   - Name: `RENDEZVOUS_SERVERS`，Secret: 您的服务器地址
   - Name: `RS_PUB_KEY`，Secret: 您的服务器公钥
   - Name: `DEFAULT_PASSWORD`，Secret: 您的默认密码（可选）

### 如何获取服务器公钥

如果您使用 [rustdesk-server](https://github.com/rustdesk/rustdesk-server) 搭建服务器，公钥会在首次启动时生成。您可以在服务器的日志或配置文件中找到它。

### 工作原理

1. **构建时注入**：在 GitHub Actions 构建过程中，这些机密变量会被作为环境变量传递给构建脚本

2. **编译时生成**：`libs/hbb_common/build.rs` 会读取这些环境变量，并生成包含配置的 Rust 代码

3. **编译到程序中**：生成的配置会在编译时被包含到最终的可执行文件中

### 注意事项

- **不要将服务器地址和公钥直接提交到代码中**，始终使用 GitHub Secrets
- 如果您 fork 了子模块 `hbb_common`，确保子模块也包含了相同的修改
- 修改配置后，重新触发 GitHub Actions 构建即可生成使用新配置的程序
- 本地开发时，可以通过设置环境变量来使用自定义配置：
  ```bash
  # Linux/macOS
  export RENDEZVOUS_SERVERS="your.server.com"
  export RS_PUB_KEY="YourPublicKeyHere="
  export DEFAULT_PASSWORD="YourPassword"
  cargo build --release

  # Windows PowerShell
  $env:RENDEZVOUS_SERVERS="your.server.com"
  $env:RS_PUB_KEY="YourPublicKeyHere="
  $env:DEFAULT_PASSWORD="YourPassword"
  cargo build --release
  ```

### 默认配置

如果未设置这些环境变量，编译时会使用以下默认配置：
- 服务器地址：`rs-ny.rustdesk.com`（官方服务器）
- 公钥：`OeVuKk5nlHiXp+APNn0Y3pC1Iwpwn44JGqrQCsWqmBw=`
- 默认密码：未设置（空）

### 验证配置

构建完成后，您可以通过以下方式验证配置是否生效：
1. 运行编译好的 RustDesk 客户端
2. 查看网络连接日志，确认程序是否连接到您的自定义服务器
3. 或者在构建日志中查看 build.rs 的输出

## 子模块说明

由于 `hbb_common` 是一个 Git 子模块，您需要：
1. Fork 原始的 `hbb_common` 仓库
2. 在您 fork 的仓库中应用相同的修改（`build.rs` 和 `config.rs`）
3. 更新 `.gitmodules` 文件，将子模块 URL 指向您 fork 的仓库

当前子模块配置：
```
[submodule "libs/hbb_common"]
    path = libs/hbb_common
    url = https://github.com/LinFei83/hbb_common.git
```

## 疑难解答

### 问题：构建后程序仍然连接到官方服务器

**解决方案**：
1. 确认 GitHub Secrets 已正确设置
2. 检查构建日志，确认环境变量已被读取
3. 确认 `hbb_common` 子模块包含了最新的修改
4. 尝试清除构建缓存后重新构建

### 问题：编译失败，提示找不到 server_config.rs

**解决方案**：
1. 确认 `libs/hbb_common/build.rs` 文件已正确修改
2. 运行 `cargo clean` 清除构建缓存
3. 重新执行构建命令

## 相关文件

- `libs/hbb_common/build.rs` - 编译脚本，负责从环境变量生成配置
- `libs/hbb_common/src/config.rs` - 配置文件，包含服务器地址和公钥定义
- `.github/workflows/flutter-build.yml` - Flutter 版本构建配置
- `.github/workflows/ci.yml` - CI 构建配置

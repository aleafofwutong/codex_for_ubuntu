# Codex Desktop Linux 本地修改总结

## 1. 总结结论

本项目不是 OpenAI 官方发布的 Ubuntu 桌面版，而是一个非官方 Linux 构建包装器：它从上游的 macOS `Codex.dmg` 提取 Electron 应用，加入 Linux 兼容补丁，再生成 Debian/Ubuntu、RPM、pacman、AppImage 或 Nix 形式的安装结果。项目自己的 `README.md` 也明确说明了这一点。

本次工作树相对 `origin/main` 的核心功能修改，是把 Linux Terminal 的“发现、显示和启动”能力从可选的 `open-target-discovery` 特性中抽出来，变成共享的核心 Linux patch。这样工作区根目录的“打开方式”可以在不启用该可选特性的情况下使用 Terminal。

## 2. 取证范围

- 项目目录：`/home/aleafofwutong/桌面/桌面文件/02-项目与代码/codex/codex-desktop-linux`
- 远程仓库：`git@github.com:ilysenko/codex-desktop-linux.git`
- 基线：`origin/main` 与当前 `HEAD` 都是 `60f875a`
- 当前状态：功能修改尚未提交；除本文档外，工作树相对 `origin/main` 有 7 个已修改文件和 1 个新增源文件
- 当前构建产物：`dist/codex-desktop_2026.07.11.215636_amd64.deb`
- 本地构建信息记录的上游应用版本：`26.707.41301`

这里的“官方版本”指项目所转换的上游 Codex Desktop/`Codex.dmg`；Linux 侧的包装、补丁、打包和更新器均属于本 GitHub 项目，而不是 OpenAI 官方 Ubuntu 原生发行包。

## 3. 与上游项目的代码差异

### 3.1 新增共享 Terminal patch

新增文件：

`scripts/patches/impl/main-process/open-target.js`

该文件集中实现 Linux Terminal open-target 逻辑，包括：

- 搜索常见终端命令：`x-terminal-emulator`、`gnome-terminal`、`konsole`、`kitty`、`alacritty`、`wezterm`、`foot` 等。
- 读取 Linux `.desktop` 文件，发现不在普通 GUI `PATH` 中的终端。
- 优先使用 `xdg-terminal-exec`，并处理 `TryExec`、Flatpak 和桌面启动参数。
- 根据终端类型生成工作目录参数，例如 `--working-directory`、`--workdir`、`--directory` 或 WezTerm 的 `start --cwd`。
- 清理 Electron/VS Code 相关环境变量，避免子终端继承错误的运行时环境。
- 以 detached 子进程方式启动终端，并对不存在的目标目录逐级回退到已存在的父目录。
- 向上游 Terminal registry 注入 Linux 平台条目，并保持 patch 幂等。

这部分逻辑原本主要位于 `linux-features/open-target-discovery/patch.js` 内。本地修改将其抽成共享实现，避免核心 patch 和可选特性各自维护一份 Terminal registry 逻辑。

### 3.2 注册为核心 Linux patch

修改文件：

`scripts/patches/core/all-linux/main-process/window-shell/patch.js`

新增 `linux-terminal-open-target` 描述符，使用 `optional` CI 策略，并调用共享的 `applyLinuxTerminalOpenTargetPatch`。这改变了默认核心 patch 流程：Terminal 支持不再依赖 `open-target-discovery` 是否启用。

### 3.3 可选特性改为复用共享实现

修改文件：

`linux-features/open-target-discovery/patch.js`

主要变化是：

- 引入 `applyLinuxTerminalOpenTargetPatch`。
- 删除原先重复的 Terminal helper、桌面项解析和 Terminal registry 注入逻辑。
- 保留该特性自己的 File Manager 和 IDE 发现能力。
- 增加了在核心 Terminal patch 已经运行后继续升级 File Manager 的兼容分支。

因此，`open-target-discovery` 仍然是可选的，但它不再拥有一份独立的 Terminal 实现。

### 3.4 回归测试和变更记录

修改或新增测试覆盖：

- `scripts/patch-linux-window-ui.test.js`
  - 核心 patch 描述符列表包含 `linux-terminal-open-target`。
  - 校验核心 Terminal registry 可以注入 Linux 条目。
- `linux-features/open-target-discovery/test.js`
  - 校验可选特性复用共享 Terminal patch。
  - 校验核心 Terminal patch 之后 File Manager patch 仍可工作。
  - 调整“未启用可选特性时 Terminal 不应出现”的旧断言，因为 Terminal 现在属于核心 patch。
- `scripts/workspace-root-open-targets-patch.test.js`
  - 增加工作区根目录目标检测对核心 Linux Terminal 条目的覆盖。

`CHANGELOG.md` 增加了对应的 Fixed 条目。

### 3.5 Cargo.lock 刷新

`Cargo.lock` 还有一次较大的依赖锁文件变化：`325` 行新增、`631` 行删除。变化主要是 crates 的版本、校验和、依赖关系和部分包的增删；`Cargo.toml` 没有同步发生源代码级修改，因此这部分是一次 Cargo 依赖锁刷新，不是 Terminal 功能本身所必需的逻辑修改。

由于没有提交记录或命令日志能证明它由哪一条具体 Cargo 命令产生，不能把它和 Terminal 功能修改强行视为同一个步骤。

## 4. 修改过程还原

以下过程由仓库内容、Git 状态、系统安装记录和当前用户的 shell 历史共同还原。Git 中没有记录 Claude 或 VS Code 的编辑器身份，因此“使用 VS Code 借助 Claude 修复”属于用户提供的过程信息，代码本身只能证明最终文件差异。

1. 从 GitHub 获取项目：

   ```bash
   git clone git@github.com:ilysenko/codex-desktop-linux.git
   cd codex-desktop-linux
   ```

2. 执行本机构建初始化：

   ```bash
   make bootstrap-native
   ```

   该流程准备构建依赖，获取或复用上游 `Codex.dmg`，提取 Electron 应用，应用 Linux patch，重建需要的模块，并准备原生安装包。

3. 后续执行原生安装流程：

   ```bash
   make install-native
   ```

   shell 历史显示该命令被重复执行过，期间设置过 `CURL_HTTP_VERSION=1.1` 和本地 HTTP/HTTPS 代理，最后还执行过 `sudo make install-native`。

4. 生成并安装 Debian 包。当前仓库的 `dist/` 中保存了：

   `dist/codex-desktop_2026.07.11.215636_amd64.deb`

   系统的 `/var/log/dpkg.log` 记录显示，`codex-desktop` 在 `2026-07-12 06:03:41` 开始安装，并在 `06:03:52` 配置完成。

5. 安装后的包把程序放在 `/opt/codex-desktop`，注册 `/usr/bin/codex-desktop` 启动器，并安装 `codex-update-manager.service`。该更新器可以在以后重新获取上游 DMG、重建 Linux 包并更新本地安装。

6. 根据用户说明，之后在 VS Code 中借助 Claude 针对 Linux 下的 Terminal/工作区打开能力进行了修复。当前 Git 状态显示这些修改仍是未提交的工作树变更，尚未形成新的本地提交。

## 5. 验证结果

执行的命令：

```bash
node --test scripts/patch-linux-window-ui.test.js \
  linux-features/open-target-discovery/test.js \
  scripts/workspace-root-open-targets-patch.test.js
```

结果：`382` 个测试中 `381` 个通过，`1` 个失败。

失败测试：

`linux-features/open-target-discovery/test.js:1434`

该测试创建了一个目录，然后期望 File Manager 用 Dolphin 并传入该目录。当前实现只对“文件”优先尝试 Dolphin/Nautilus 的 `--select`；对目录会走 `nemo`、`thunar`、`pcmanfm`、`caja` 或 `xdg-open` 的目录打开路径。因此实际 spawn 记录为空，而测试期望 Dolphin 调用。这是当前工作树中的测试与实现行为不一致，需要后续决定是调整测试期望，还是改变目录打开策略。

另一个重要结果是：测试输出显示新增的核心 Terminal patch、共享复用逻辑和工作区根目录 Terminal 检测均通过；`git diff --check` 也没有报告空白错误。

## 6. 当前风险和注意事项

- 这是对上游 DMG 的构建时补丁，不是对 OpenAI 官方源代码仓库的直接修改。
- 每次上游 DMG 更新都可能改变压缩后的 Electron bundle 结构，相关 patch 需要重新验证。
- `codex-app/`、`dist/`、`Codex.dmg` 和 `target/` 是构建或生成内容；长期维护应继续以 `scripts/`、`linux-features/`、`packaging/` 和 `docs/` 下的源文件为准。
- 当前 `Cargo.lock` 的大规模刷新建议单独审查，避免把无关依赖升级和 Terminal 功能修复绑定在同一个提交中。
- 在修复失败测试或继续构建前，应先决定目录打开的产品行为：是保持桌面环境默认的目录打开方式，还是强制所有目录也由 Dolphin/Nautilus 接管。

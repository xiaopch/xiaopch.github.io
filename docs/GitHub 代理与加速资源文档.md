# GitHub 代理与加速资源文档

> **更新日期**：2026-12-23
> **适用场景**：Windows 环境下的 GitHub 文件下载、`git clone`、Release 附件获取、网页加速访问
> **说明**：所有第三方代理均为公益或社区维护服务，**可用性与速度具有时效性**，建议同时收藏 2–3 个备用入口，失效时随时切换。

## 一、文件加速型代理（URL 前缀拼接）

**使用方法**：复制 GitHub 原始链接（如 Release 附件、Raw 文件、Archive 压缩包），在**链接最前面**加上代理前缀，粘贴到浏览器地址栏即可触发下载。

**原始链接示例**：
`https://github.com/user/repo/releases/download/v1.0.0/app-Setup.exe`

**加速后**（以 `gh-proxy.com` 为例）：
`https://gh-proxy.com/https://github.com/user/repo/releases/download/v1.0.0/app-Setup.exe`

### 常用前缀代理

| 代理地址                           | 备注                                                            |
| ------------------------------ | ------------------------------------------------------------- |
| `https://gh-proxy.com/`        | 全资源代理，支持 Release / Raw / Clone，社区推荐度较高                        |
| `https://ghfast.top/`          | 多国 CDN，实测 clone 约 1.5s，适合作为主备切换                               |
| `https://ghproxy.net/`         | 支持断点续传，但部分来源反馈其证书可能过期，使用前留意                                   |
| `https://moeyy.cn/gh-proxy/`   | 功能全面，支持 API、Clone、Releases、Archive、Gist、Raw，下载速度可达 10–50 MB/s |
| `https://ghp.ci/`              | Cloudflare 加速，较新推荐                                            |
| `https://v6.gh-proxy.org/`     | **支持 IPv6，国内优化**，网络环境支持 IPv6 时可优先尝试                           |
| `https://ghproxy.homeboyc.cn/` | 备用前缀，支持全资源代理                                                  |
| `https://gh.llkk.cc/`          | 实测速度较快（Release 下载约 6.2 MB/s），可用性较高                            |
| `https://gh.zwy.one/`          | 实测 Release 下载速度约 7.1 MB/s，属于速度优秀梯队                            |
| `https://raw.ihtw.moe/`        | Raw 文件加速，约 6.5 MB/s                                           |
| `https://wget.la/`             | 香港节点，Raw 文件耗时约 0.88s                                          |

### 按速度梯队参考（2026-03 实测，仅供参考）

**速度优秀（>4000 KB/s）** ：`gh.zwy.one`、`raw.ihtw.moe`、`gh.llkk.cc`、`gh.xxooo.cf`、`ghfile.geekertao.top`、`ghproxy.cxkpro.top`、`git.yylx.win`、`gh.h233.eu.org`、`cdn.crashmc.com`

**速度良好（3000–4000 KB/s）** ：`cors.isteed.cc`、`xget.xi-xu.me`、`fastgit.cc`、`gh.chjina.com`、`github.boki.moe`、`github.ednovas.xyz`

**速度一般（1000–3000 KB/s）** ：`github.tbedu.top`、`down.npee.cn`、`ghp.keleyaa.com`、`gh.monlor.com`、`gh.jasonzeng.dev`、`ghproxy.it`

## 二、Git Clone 全局自动改写（推荐，一次配置长期有效）

如果频繁 `git clone` 或 `git pull`，手动拼接前缀比较繁琐。可以通过 Git 的 `insteadOf` 配置，让 Git **自动将官方 GitHub 地址改写为镜像地址**，之后照常使用官方 URL 即可。

### 以 `ghfast.top` 为例

```powershell
git config --global url."https://ghfast.top/https://github.com/".insteadOf "https://github.com/"
```

**效果**：执行 `git clone https://github.com/user/repo.git` 时，Git 实际访问的是 `https://ghfast.top/https://github.com/user/repo.git`。

**恢复直连**：

```powershell
git config --global --unset url."https://ghfast.top/https://github.com/".insteadOf
```

> **注意**：`insteadOf` 会影响**所有** GitHub 仓库的 clone/fetch/pull 操作。push 通常仍走官方直连，但建议在启用前确认镜像不涉及敏感仓库或私有仓库的访问。

### 直接克隆（不配置全局）

```powershell
git clone --depth 1 https://ghfast.top/https://github.com/user/repo.git
```

## 三、浏览器脚本 / 扩展（无感自动加速）

如果不希望手动复制粘贴或配置 Git，可以借助浏览器端工具自动改写下载链接。

### Tampermonkey 用户脚本

**Github Enhancement - High Speed Download（优化版）** 是一款经过实测维护的脚本，自动为 Release、Raw、Code(ZIP)、`git clone` 等链接添加可用镜像前缀，并移除了失效节点。

- 安装方式：在 Tampermonkey 中安装该脚本，访问 GitHub 页面时脚本会自动在下载链接旁生成加速选项。
- 注意事项：该优化版为社区自用版本，如需长期稳定更新，可关注原版脚本 `XIU2/UserScript`。

### Chrome 扩展

**silentcrow09/github-proxy**（Chrome MV3）：访问 `github.com` 时，自动将 Release 资源下载地址和 HTTPS `git clone` 地址**原地改写**为国内加速地址，实现无感加速。内置默认镜像包括 `https://v4.gh-proxy.org/` 等，也支持自定义。

## 四、本地代理工具（Windows 托盘常驻，全场景加速）

如果希望 **网页、Raw、Release、Clone 全场景**同时加速，且不想依赖浏览器脚本或手动配置，可以考虑本地运行的代理工具。

### gitport-github（Windows 托盘工具）

- **定位**：Windows 本地 GitHub 加速代理，后台约 12 MB，免插件、免服务器、零账号，退出后自动还原系统网络设置。
- **内置镜像**：首次安装内置约 10 家镜像，包括 `gh-proxy.org`、`gh-proxy.com`、`ghfast.top`、`v4.gh-proxy.org`、`v6.gh-proxy.org`、`cdn.gh-proxy.org` 等，可按需停用。
- **核心机制**：内置真实 IP 表绕过 DNS 污染，对 Release 附件采用**多源并发 + 字节切段**的方式提升吞吐，对不认 Range 的压缩包采用**多源竞速**策略。
- **简化选择**：如果不想逐个挑选镜像，官方建议可先使用 **`https://v4.gh-proxy.org`** 作为默认入口。

### gitproxysw（CLI 工具）

如果更习惯命令行操作，`gitproxysw` 提供 **镜像 / HTTP 代理 / 直连** 三种模式一键切换，内置镜像源均经过 `git ls-remote` 实测验证（2026-11-05）。

**安装**：

```powershell
npm install -g gitproxysw
```

**常用命令**：

```powershell
gitproxysw mirror          # 启用镜像加速模式
gitproxysw doctor          # 实测所有内置镜像的可用性与延迟
gitproxysw list            # 列出内置镜像源
gitproxysw direct          # 切回直连模式
```

## 五、完整界面镜像站（替代 GitHub 网页浏览）

如果需要在浏览器中直接浏览仓库页面、查看 README 和源码，可以使用完整界面镜像站。这类镜像**不支持登录、提交代码、创建 Issue 等写操作**，仅适合阅读和下载。

| 镜像站            | 地址                        |
| -------------- | ------------------------- |
| kkgithub       | `https://kkgithub.com/`   |
| bgithub        | `https://bgithub.xyz/`    |
| gitclone       | `https://gitclone.com/`   |
| github.ur1.fun | `https://github.ur1.fun/` |

## 六、使用注意事项

**1. 代理不代理 API**
公共 gh 代理（如 `gh-proxy.com`、`ghfast.top`、`gh.llkk.cc` 等）通常**只对 `raw.githubusercontent.com` 和 Release 资源下载生效**，对 `api.github.com` 的请求普遍返回 **403 或限流**。需要调用 GitHub API 的场景应直连官方 API 或使用其他方案。

**2. 证书与安全性**
部分代理曾出现证书过期问题（如 `ghproxy.net` 在部分来源中被标注为证书过期），使用前可在浏览器中确认连接安全性。所有第三方代理均为**内容转发**，文件内容理论上应与 GitHub 一致，但对安全性要求高的场景（如企业仓库、私有代码），建议使用直连或自建代理。

**3. 时效性与备选策略**
第三方镜像的可用性**变化较快**，域名调整、服务器维护或网络策略变化都可能导致服务暂时不可用。建议：

- 收藏本文档中的 **3–5 个代理**，主用失效时立即切换；
- 使用 `gitproxysw doctor` 或浏览器脚本内置的测速功能，快速判断当前可用节点；
- 如果某个代理长时间不可用，可关注社区维护的镜像导航页面（如 `gh-proxy.com` 的镜像列表页）获取最新推荐。

**4. 完整性核对**
使用镜像下载后，如对文件完整性有严格要求，可核对文件大小是否与 GitHub 页面显示一致；对于 Git 仓库，可用 `git log -1 --format=%H` 查看 commit 哈希并与仓库页面比对，确认内容未被篡改。

**5. 私有仓库与认证**
公共代理**不应用于私有仓库的 clone/push**。`gitproxysw` 在镜像模式下也明确保持 `push` 直连官方，避免访问令牌经第三方转发。涉及认证的操作请始终直连 `github.com`。

## 七、快速选择路径

| 你的场景                | 推荐方案                                           |
| ------------------- | ---------------------------------------------- |
| 偶尔下载一个 Release 附件   | 任选一个**前缀代理**，拼接 URL 即可                         |
| 频繁 `git clone` 多个仓库 | 配置 **`insteadOf` 全局改写**，或使用 **gitport-github** |
| 不想手动操作，希望自动加速       | 安装 **Tampermonkey 脚本** 或 **Chrome 扩展**         |
| 需要网页浏览 + 下载全场景加速    | 使用 **gitport-github**（Windows 托盘）              |
| 习惯命令行、需要快速测速和切换     | 使用 **gitproxysw**                              |
| 仅阅读仓库页面和源码          | 使用**完整界面镜像站**（如 kkgithub）                      |
| 涉及私有仓库、API 调用或认证操作  | **直连 `github.com`**，不使用第三方代理                   |

**参考来源**：gitproxysw npm 文档（2026-11-05 实测）；CN mirrors 实测记录（2026-11-05）；阿里云开发者社区 GitHub 加速指南（2026-12-05）；Nodeloc GitHub 代理地址汇总（2026-02）；Greasyfork 优化版脚本实测数据（2026-03-22）；gitport-github 项目文档；GitHub 汉化/加速扩展内置镜像列表。

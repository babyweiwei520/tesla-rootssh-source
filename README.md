# RootSSH v1.1.11 车机侧守护 · PlaidBox 订阅源

对齐上游 `SZK010101010101/tesla-rootssh` v1.1.11 的车机侧伴随守护包（tpkg v2）。

## 包内容（tesla.rootssh-1.1.11.tpkg.tar.gz）

- tpkg.json / webapp.json / websocket.json / config：v2 清单与 Chromium 描述
- service/run：后台守护循环（心跳 + 命令文件）
- backend/helper.sh：tick / start-eap / stop-eap / refresh-eap
- http/index.html：状态页（深色）
- icon.png (160) / store_icon.png (512)
- assets/rootssh-1.1.11/：v1.1.11 脚本与上位机引擎参考包（fixip 模板、eap-keepalive、restore/trs_state/mcu_mod/car_patch/sr_enhance/eap_mod、lvm 代理）

## 守护边界（重要）

- 只幂等守护车机上**已安装**的 EAP keepalive 常驻与 fixip.sh 自启钩子；模块未安装时静默不动作。
- **不做**二进制库补丁的字节校验、EAP/SR/哨兵/召唤等模块的应用与重启后按序重放——这些仍由上位机控制器（mac dmg / win exe）经 SSH 完成。
- 适配 infoz · 200.11 fsd-cn；300.12 三组适配本车自动跳过。

## 安装方式

### A. 离线包（手机直传，无需公网）
手机与车机同热点 → 面板「局域网临时配对 (LAN Drop)」扫码 → 手机上传 tpkg.tar.gz；装完没图标就刷新车机 UI。

### B. GitHub 订阅源
1. 先把二进制 tpkg 与图标在有 GitHub 凭据的机器上放到 pkgs/ 与 icons/ 对应路径（本 VM 连接器只能传文本）。
2. 面板「手动添加第三方源 URL」填：`https://raw.githubusercontent.com/babyweiwei520/tesla-rootssh-source/main/index.json`
3. 首次 TOFU 指纹确认；包 sha256 与 index.json 核对一致。

## 校验信息

- 包 sha256：`57802e245180857eeeb5fff93f15533c702af09f3db3ee79c3a6469053327777`
- 包大小：158324 字节
- 车机状态快照：`/opt/games/var/Plugin.tesla.rootssh/status.json`

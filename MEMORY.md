# 长期记忆

## 开发规范

- **Python 环境管理**: 只能使用 `uv` 管理环境，**禁止使用 base 环境**

## 系统代理

- **Clash for Windows**: 运行在 `D:\clash\Clash for Windows\Clash for Windows.exe`
- **代理端口**: 127.0.0.1:7890 (HTTP), 7891 (SOCKS5)
- **控制方式**: 通过注册表 `HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings\ProxyEnable`
  - 开启: `reg add ... /v ProxyEnable /t REG_DWORD /d 1 /f`
  - 关闭: `reg add ... /v ProxyEnable /t REG_DWORD /d 0 /f`

## 文件下载规范

- **下载位置**: 默认下载到 D 盘
- **C盘下载**: 最高危险度，**每次都必须请求确认**
- **D盘下载**: 获得一次同意后，在该任务中可持续下载，无需重复询问
- **组织要求**: 必须整理好文件结构，使用清晰易懂的名称
- **事前审批**: 下载到 D 盘必须先征得用户同意

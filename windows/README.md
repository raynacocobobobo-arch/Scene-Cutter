# 镜头切片 3.4.2 · Windows 版

以 Mac 3.4.2 定版为功能基准。**Windows 适配是独立副本，Mac 版源码与打包脚本不做任何修改。**

- 界面：沿用中文极简黑白布局、小型静态人物线稿、绿色“开始解析”、播放器上方居中的“变化像素占比门槛”、播放器下方的“截取当前画面”。
- 功能：批量检测、高清 JPG（不缩放原画面）、镜头墙、手动补帧、去重、历史记录、自定义输出位置、下次导入时清理完成队列。
- 检测：任一 RGB 通道变化至少 64/255 的像素计为变化像素；默认门槛 35%，建议 30%–40%。150 毫秒内连续命中合并，保留变化占比最高的一帧；过滤单帧闪光。切点使用实际帧时间戳，支持可变帧率；片尾手动补帧回退到最后可用帧。旧设置和历史 JPG 保留。
- 模型：不需要 AI 模型；依赖 Python + PySide6 + NumPy + Pillow + FFmpeg / FFprobe。
- 数据：Windows 本地 `%LOCALAPPDATA%\SceneCutter\state.json`；日志 `%LOCALAPPDATA%\SceneCutter\Logs\crash.log`。Mac 数据与 Windows 数据互不覆盖。

## Windows 10/11 本机运行

建议 Windows 11 / Windows 10 x64、Python 3.12 x64（也支持 3.11）、已安装 FFmpeg。

在 PowerShell 里安装 FFmpeg：

```powershell
winget install -e --id Gyan.FFmpeg
```

安装后**重新打开终端**，确认 `ffmpeg -version`、`ffprobe -version` 都能运行。然后双击：

1. `install_windows.cmd`：创建独立虚拟环境并安装固定依赖；
2. `launch_windows.cmd`：调试运行并显示日志；
3. `run_tests_windows.cmd`：测试（需 FFmpeg）。

**当前交付方式为源码安装。** 不需要 PyInstaller、EXE、ZIP 构建产物或 Release。更新时关闭程序，在原仓库执行 `git pull --ff-only`，重新运行安装脚本，然后启动；保留原有本地数据与历史 JPG。

## Windows 特殊处理

- 使用 `.ico` 正式黑白场记板图标；保留原始 PNG 供窗口内部使用。
- 默认使用 Qt Multimedia 自行选择的 Windows 后端；没有强行指定 Mac 的 `darwin` 后端。Windows 媒体播放需在实机验证。
- FFmpeg/FFprobe 优先搜索手动配置的 `SCENECUTTER_FFMPEG_DIR`，其次是 exe 所在目录、`bin`、winget 常用目录以及 PATH。
- 截图与探测子进程使用 Windows 隐藏控制台参数，不频繁弹出黑色命令行窗口。
- 在 Windows `%LOCALAPPDATA%` 下保存任务配置及崩溃日志；简体中文 Windows 字体用于结果总览图。
- 源码启动、打开/退出稳定性、GPU 解码、文件拖放、4K 视频抽帧等仍需 **Windows 本地 Agent 实机验收**。

## 自动化测试

GitHub Actions 在 `windows-latest` 运行源码测试，不打包。真实 Windows 桌面仍须由本地 Agent 验收。

参见 `WINDOWS_AGENT_HANDOFF.md`，里面包含实际交给 Windows Agent 的验收命令与具体用例。

# Tandem · Mac 电脑助手

用文字或语音描述任务，查看 AI 看到的内容，逐步批准它在 Mac 上的操作。

**[下载 Tandem 0.1.0 试用版（Apple 芯片 Mac · ZIP）](https://github.com/fengnanrui/Tandem-Downloads/releases/download/v0.1.0/Tandem-macOS-arm64.zip)**　·　[查看版本](https://github.com/fengnanrui/Tandem-Downloads/releases/tag/v0.1.0)

建议先试无需权限的 Demo。此版本未经 Apple 公证，macOS 可能阻止运行。

## 第一次试用

适用于搭载 Apple 芯片的 Mac（M 系列），界面为英文。最低部署目标是 macOS 14，本轮在 macOS 27.3 上验证。未提供 Intel 或 Windows 版本。

解压后打开文件夹里的 **Tandem.app**。这是临时签名的开发试用版，未使用 Developer ID 签名，也未经过 Apple 公证。macOS 可能阻止打开。如果系统拒绝运行，请停止试用，无需关闭系统安全保护。

## 一分钟体验 Demo

1. 保持默认的 **Demo** 模式。无需密钥、网络、麦克风或辅助功能权限。
2. 点击 **Weekend plans** 示例，再点 **Run demo**。
3. 核对标题，点 **Approve replacement**。再核对正文并批准。左侧的练习笔记会更新。
4. 可以试试 **Pause**、**Resume** 和 **Stop**。这份练习笔记只存在于内存中，退出即清空。Demo 使用固定规则。

## 用 AI 操作真实窗口

请先使用可丢弃的短文本和没有私人信息的图片。真实操作可能修改文档或触发其他应用的功能。

- **模型**　点齿轮进入 Setup。使用本机 Apple Intelligence 需要可用的系统模型，文字规划需要 macOS 26 或更新版本，图片理解需要 macOS 27 或更新版本和图像支持。也可配置自己的 Chat Completions 服务。应用不附带密钥。
- **权限**　Live Mac 使用辅助功能读取和操作控件。只有需要截图或图片文字识别时才需要屏幕录制。语音输入另需麦克风和语音识别权限。可以一直用键盘输入。
- **先观察**　打开文本编辑中的一份临时草稿，切换到 Live Mac，选择文本编辑。输入 `Describe the controls in this window.`，点击 Inspect。检查观察结果，确认后再点 Plan locally 或 Share & plan。
- **跨应用试用**　在预览中打开一张带地区名称的柱状图，另开一份文本编辑短草稿。选择预览，再用 Add next app… 添加文本编辑。输入 `Read the bar chart. Pass the name of the region with the tallest bar to the next app. Append that name to the existing document, preserving the prefix.`。点 Inspect 和 Window image，确认图片后再规划。核对提取值和目标应用，批准切换。再次检查草稿与最终全文，确认无误后再写入。
- **隐私**　使用外部模型时，获准的请求、控件、历史摘要、传递数据和所选窗口图像等会发给所配置的服务。截图没有自动打码。Full display 仅供本机模型使用，可能包含其他应用和通知。
- **停止**　随时点击 Stop。全局快捷键注册成功时也可按 Control + Option + Command + 句号。停止无法撤销已执行的操作。若内容或目标不对，选择 Decline & stop。

## 当前限制

模型可能看错或选错。Write verified 只表示回读符合批准的写入内容，文件保存和业务结果需另行核实。一次任务最多四个预选应用阶段，每个进程绑定一个窗口。仅操作已识别的辅助功能控件，不支持任意坐标点击、拖拽或任意快捷键。现有字段超过 400 字符时无法替换或追加，整段写入可能改变富文本样式。

## 下载校验

ZIP 文件的 SHA-256 为 `b66d5e21e9441fb90f0110ea3402bf54288a128a60c6f0ab71c7510cbfa8c8e9`。

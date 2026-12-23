# Tandem · Mac 电脑助手

用文字或语音描述任务，查看 AI 看到的内容，逐步批准它在 Mac 上的操作。

**[下载 Tandem 0.2.0 试用版（Apple 芯片 Mac · ZIP）](https://github.com/fengnanrui/Tandem-Downloads/releases/download/v0.2.0/Tandem-macOS-arm64.zip)**　·　[版本详情](https://github.com/fengnanrui/Tandem-Downloads/releases/tag/v0.2.0)　·　[保留的 0.1.0 版](https://github.com/fengnanrui/Tandem-Downloads/releases/tag/v0.1.0)

本版支持按窗口截图单击、拖拽和滚动，可选开启应用与窗口导航。建议先试无需权限的 Demo。开发版未经 Apple 公证，macOS 可能阻止运行。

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

## 0.2.0 新增的操作

**让 AI 选择应用和窗口**

1. 在 Live Mac 勾选 **AI app & window navigation**，检查允许启动的应用。点减号移除，或通过 **Add application…** 选择本机可信的 .app。这个模式与固定的 Add next app 流程分开使用。
2. 可以不选 Target app，输入 `Open Calculator.`，点 Inspect。检查应用名称和标识后允许规划。模型只能提议列表内的应用。核对本机路径，单独勾选确认后才会启动或激活。
3. 若要在同一个应用内切换窗口，先选运行中的进程并开启导航。输入 `Switch to the Workshop window.`，把 Workshop 换成实际标题。窗口标题也会进入待审清单。请核对目标后再批准切换。
4. 每次动作后重新观察。若已达到目的，可以按 Stop 结束。打开的应用可能恢复先前文档。请只允许你熟悉的应用。

**在网页、画布或自绘控件上点击、拖拽、滚动**

1. 选择目标窗口所属的进程，描述具体操作，例如 `Drag the red circle onto the blue square.`。先试不涉及真实业务的画面。
2. 点 **Inspect → Window image**，检查图片并勾选本轮图像授权，再勾选 **Plan a mouse click, drag or scroll from this image**。文字控件和窗口选择仍可用普通规划。
3. 点 **Plan locally** 或 **Share & plan**，核对图上的橙色起点、虚线和绿色落点。**Inspect or adjust…** 可以放大预览，点击修正单点或拖动重画路径，点 **Review path** 返回审批。只有再次勾选并批准后才执行。
4. 动作会将窗口切到前台并产生真实鼠标事件。操作期间请勿移动鼠标或切换窗口。检查动作后页面的实际结果。若需要继续，下一轮重新选择输入和动作模式。

为避免误操作，鼠标动作只针对已批准的单个窗口内容区域，不使用整屏截图派发操作。窗口移动、焦点改变、指针偏移、遮挡或悬停后目标区域明显变化都可能令操作中止。拖拽中停止会在最后位置松开鼠标，仍可能发生部分移动或放置。若应用隐藏了 Tandem，可用菜单栏或悬浮条返回。

## 当前限制

模型可能看错或选错。Write verified 只表示目标字段回读正确，保存和业务效果需另行核实。固定顺序模式最多四个阶段。单窗口坐标操作不覆盖窗口顶部、边缘和跨窗口拖放。页面动画、弹窗、同名窗口或复杂网页可能影响定位。没有通用脚本或任意快捷键。已有文字超过 400 字符时无法替换或追加，整段写入可能改变富文本样式。

## 下载校验

0.2.0 ZIP 文件的 SHA-256 为 `21eba94399490a8a8b8dde0d859835b4bbab62624634abc06403369924c8ea3d`。

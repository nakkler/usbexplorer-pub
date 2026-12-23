# 1.0.3 更新提醒：描述符解析页 + HID 通讯格式解析

> 更新提醒：USB Explorer 升到 1.0.3。这次加了两个新功能，一个是「描述符解析」页，贴一段十六进制就能解；一个是 HID 通讯格式解析，能从插着的设备里把报告描述符读回来，直接拆到字节和位。原来的设备树、描述符分类、设备链和按需提权都在，老用户覆盖 exe 就能用。

![主界面多出「描述符解析」标签](img/01_main.png)

标题栏是 V1.0.3，右侧标签页从三个变成四个。多出来的「描述符解析」，就是这版的主角。

## 新功能一：描述符解析页，贴字节就能出结果

以前排查问题，手里常只有一段字节：抓包工具导出的、日志里抄的、同事发过来的一段十六进制。得先自己找工具、选模板、翻规范表，才能知道这几个字节到底是什么意思。

现在切到「描述符解析」，上半是输入框，下半是结果。空格、逗号、换行分隔都行，也认 `0x`、`$` 前缀，以及 `//` 行注释和 C 风格块注释。抓包文本直接粘进来，不用先洗格式。

![描述符解析页入口](img/02_parser_empty.png)

七个按钮分两组。前四个是解析类型：自动判断、HID 报告描述符、USB 描述符、USB 标准请求。后三个是对应示例，点一下就把示例字节填进去并出结果，第一次打开不用另外找样本。

点「HID 示例」，结果按 `[0000] 05 01` 这样的字节偏移逐行排开，右边写清 `Usage Page = 0x01 (Generic Desktop)`、`Collection = 0x01 (Application)`、Report ID、Report Size、Logical Maximum 的含义。以前对着 `05 01 09 04 A1 01` 手工查 HID 规范表，现在顺着行往下读就行。

![HID 报告描述符示例解析](img/03_hid_report_parse.png)

「USB 描述符示例」是另一套输出。按 `输入偏移 0x0000 · 18 字节` 分段，依次展开 Device Descriptor、Configuration Descriptor、Interface Descriptor、HID Descriptor，每个字段给原值和规范名称，段末挂 Raw bytes 和 ASCII。

![USB 描述符示例解析](img/04_usb_desc_parse.png)

「标准请求示例」只有 8 个字节 `81 06 00 22 00 00 D4 00`，拆成 bmRequestType、bRequest、wValue、wIndex、wLength 五个字段，还点明这是 GET_DESCRIPTOR，要的是 HID Report Descriptor (0x22)，长度 212 字节。抓包时判断主机到底在要什么，一屏就够。

![USB 标准请求 Setup 包解析](img/05_setup_parse.png)

懒得选类型就点「自动判断」。它会同时试探 USB 描述符、标准请求和 HID 报告描述符三种格式，只有一种吻合才给结果；几种都沾边时直接提示「符合多种格式，请按数据来源选择解析类型」，不硬猜。

![自动判断解析结果](img/07_auto_detect.png)

解析上下文也补上了。下拉里有 24 个选项，覆盖 UAC 1.0 到 4.0 的音频控制与音频流、UVC 与 UVC 1.5、HID、CDC ACM、CCID、DFU 功能描述符，以及 Microsoft OS 1.0/2.0、USB 字符串语言 ID、Audio 4.0 扩展描述符。类专用描述符脱离接口上下文常常没法确定按哪套规则解，先选对上下文，字段才对得上。

![解析上下文下拉列表](img/06_context_dropdown.png)

列表里没有的目标，可以选「自定义接口类 / 子类 / 协议」，手填三个十六进制字节，必要时再补一个 BCD 版本，比如 `0E 01 01 0150`。输入写错会报出第几行第几列，不用对着一片空白猜。

## 新功能二：HID 通讯格式解析，从真机读回来

离线解析解决的是「手里有字节」。真机调试更常碰到另一头：设备插着，想知道它到底按什么格式给主机报数据，报告描述符里声明的 65 字节又没写在任何文档里。

在查找框输入 `HID`，工具按设备名、实例 ID、VID/PID 等字段过滤，本机这次命中 23 项，命中的路径会自动展开。

![查找 HID 相关设备](img/10_search_hid.png)

选中对应的 USB Composite Device，切到「USB 描述符」，下拉里能看到按接口拆开的「HID 功能描述符 · 配置 1 / 接口 0」。

![HID 设备的描述符分类](img/11_hid_desc_list.png)

选到这一项，右上角出现「读取 HID 报告」按钮，正文里 `HID Report Descriptor (0x22)` 段落也带一个「读取报告」入口，点哪个都行。

![HID 功能描述符与读取入口](img/12_hid_function_desc.png)

点下去，工具通过 USB 集线器发起 GET_DESCRIPTOR，请求类型 0x22。读取前后各核验一次端口连接状态、设备地址、设备描述符和驱动键，确认还是原来那台设备，免得设备中途换了口还把数据认到旧节点上。状态栏显示「已读取 HID 报告 1 / 1」，下面把这 65 字节逐项展开。

![读取 HID 报告后的逐字节解析](img/13_hid_report_read.png)

最实用的是后面的 HID 报告通讯布局。它按 B0、B1 这样的字节编号和位区间重新组织，标注「B 从 0 编号，位 0 为最低位」，把输入、输出、Feature 报告分开列。

![HID 报告通讯布局](img/14_hid_report_parsed.png)

以这台键盘为例，输入是「设备 → 主机、无 Report ID、长度 8 B」：B0[0-7] 是 8 个 1 位变量，对应 LeftControl 到右侧修饰键；B1[0-7] 是 1 字节 Padding；后面 6 字节是数组，取值 0-255 对应 Usage 表里的键码。输出是「主机 → 设备、长度 1 B」：B0[0-2] 三位分别管 Num Lock、Caps Lock、Scroll Lock，剩下五位留空。

哪个字节哪一位代表什么，过去得对着 HID Usage Tables 一页页翻，还得自己算位偏移。现在直接看字段名和字节位区间，写上位机或解析固件数据时省掉一遍人工换算。

## 三分钟上手

- 下载：`https://raw.githubusercontent.com/nakkler/usbexplorer-pub/refs/heads/master/UsbExplorer.exe`，单文件 exe，普通用户身份运行。
- 离线解析：打开「描述符解析」→ 贴十六进制 → 点「自动判断」或指定类型；不确定接口类就先设「解析上下文」。
- 真机 HID：查找框输入 `HID` → 「USB 描述符」→ 下拉选「HID 功能描述符」→ 点「读取 HID 报告」。
- 老功能：`F5` 刷新本机，全树或选中分支可导出文本或 XML，XML 可离线打开。

一个边界说在前面：「读取 HID 报告」依赖 Windows USB 集线器放行 `IOCTL_USB_GET_DESCRIPTOR_FROM_NODE_CONNECTION`。Windows 拒绝请求、设备当前配置与下拉项不符或超时，工具会给出具体原因，不会把不完整数据当成解析结果。能读到哪些描述符，也取决于 Windows 版本、设备和驱动。

## 下载地址与后续开发

下载地址：https://raw.githubusercontent.com/nakkler/usbexplorer-pub/refs/heads/master/UsbExplorer.exe

下载后直接运行，不用装 .NET，也不用注册。如果觉得这个工具顺手，欢迎点个关注，后面有新版本会第一时间在这里发更新提醒。

还缺什么功能，直接在评论区留言。USB 协议解析、设备类支持、导出格式、界面交互，只要说得清使用场景，后续都会安排开发。你写下的每一条需求，我都会看。

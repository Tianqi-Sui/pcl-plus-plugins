PCL+ 插件制作模板（压缩包格式）
====================================

一、压缩包结构（.zip / .7z / .rar 都可以，把本文件夹里的东西打包到压缩包根目录即可）：
  set.json       必需（文件名必须叫 set.json）。插件说明文件（UTF-8 的 JSON），支持字段：
                   name        插件名
                   description 插件介绍
                 （也可以叫 title / 插件名、desc / 插件介绍 / 简介）
  Custom.xaml    必需（文件名必须叫 Custom.xaml）。插件页面，用标准 WPF XAML 控件（StackPanel / Grid / TextBlock / CheckBox / Button / TextBox / ComboBox / Image…）编写；
                 控件用 Tag 属性声明要执行的功能（指令表见下）。
  ★ set.json 和 Custom.xaml 缺一不可，少一个插件都不会被加载。
  icon.png       可选。插件图标（建议 64x64 或 128x128 的 PNG）；没有这个文件时自动使用 PCL 图标。
  其它文件/文件夹 可选。插件附带包：可以是需要部署的工具软件、脚本、源码等，会原样解压到插件目录。
                 Custom.xaml 里用相对路径（如 tools/hello.bat）访问它们。

二、安装：把压缩包（.zip / .7z / .rar）拖进 PCL+ 窗口任意位置，或在「百宝箱 → 插件管理」点「安装插件…」。
  安装成功后左下角会出现绿底白字「(插件名)成功加载!」，并且在左侧边栏的「插件」分类下出现以插件名命名的页面；
  失败会弹出红底「加载失败」提示框（确认 / 重试）。
  .7z / .rar 需要本机安装 7-Zip（默认路径 C:\\Program Files\\7-Zip\\7z.exe）。

三、Tag 指令表（写在控件的 Tag 属性里，多参数用 | 分隔）：

  【CheckBox（复选框）】
  mirror|规则ID|原地址前缀|替换后的前缀|默认是否开启
      可开关的接口 / 下载地址优化：启动器的网络请求以「原地址前缀」开头时，自动替换成「替换后的前缀」。
  setting|启动器设置键|勾选时的值|取消勾选时的值
      直接读写启动器设置（例如 LaunchArgumentRam、ToolDownloadCert），勾选状态跟随设置当前值。
  state|键名|默认是否开启
      插件自己的开关，状态保存在 PCL\\Plugins\\state.json。
  clash|vpn
      开启 / 关闭 Clash 网络管家 VPN（启动 mihomo 核心并设置系统代理 127.0.0.1:17897）。
  limit|分组|最多可选数|计数文本控件名|单位|超限提示
      给同一组 CheckBox 设置最多可选数量：超过上限时自动取消当前勾选并在左下角提示；
      计数文本控件实时显示「已选 N / 最多数 单位：选项1、选项2…」。
      示例：Tag="limit|tags|8|TagCountText|个标签|最多只能选择 8 个标签"。

  【Button（按钮）】
  open|相对路径
      用资源管理器打开插件目录里的文件夹（不存在会自动创建）；相对路径留空就是打开插件根目录。
  run|相对路径|启动参数（可省略）
      启动插件目录里的程序或脚本（.exe / .bat / .cmd / .ps1 等），工作目录为该文件所在目录 —— 用来做本地部署工具。
  download|下载地址|相对保存路径
      后台下载文件到插件目录里的指定位置（HTTP/HTTPS）。
  extract|压缩包相对路径|解压目标相对路径
      把插件目录里的 zip 解压到指定文件夹（用于解开插件附带包）。
  clash|refresh_subs     刷新订阅列表（需要页面里有 Name="SubList" 的下拉框）
  clash|apply_sub        应用所选订阅
  clash|add_sub          添加自定义订阅（需要 Name="SubUrl"、"SubName" 的输入框）
  clash|del_sub          删除所选自定义订阅
  clash|refresh_nodes    刷新节点列表（需要 Name="GroupList"、"NodeList" 的下拉框）
  clash|select_node      切换到所选节点
  clash|test_delay       并发测试所有节点延迟（结果写入 Name="DelaySummary"、"DelayList" 的文本块）
  clash 指令配合的控件 Name：Info（状态说明 TextBlock）、SubList、SubUrl、SubName、GroupList、NodeList、DelaySummary、DelayList。
  tool|工具相对路径|参数模板|状态文本控件名|下拉框控件名（可省略）|图片控件名（可省略）
      运行插件目录里的 exe 工具，参数模板里用 {控件名} 读取页面控件（TextBox / ComboBox / CheckBox / TextBlock）的值；
      工具的标准输出（UTF-8）支持：STATUS|文本（设置状态文本）、APPEND|文本（追加状态文本）、
      ITEM|显示文字|值（向下拉框添加一项）、SELECT|值（选中下拉框对应值）、SET|控件名|值（回写 TextBox / TextBlock）、
      IMAGE|图片绝对路径（在第六段指定的 Image 控件中显示预览）、HINT|green或red|文本（左下角提示）。
      示例：Tag="tool|tools/PluginToolDemo.exe|run '{ToolInput}' '{ToolMode}'|ToolStatus|ToolResult"（参数里的引号也可以写成 &quot;）。
      需要回显图片时：Tag="tool|tools/xxx.exe|generate {Input}|StatusText|ComboName|ResultImage"。

四、打包：把 set.json、Custom.xaml、icon.png 以及附带包（tools 等）一起压缩成 .zip 即可；
  也可以把整个文件夹压缩（多套一层文件夹也能识别）。
  PCL\\Plugins\\插件模板示例.zip 是自动打包好的示例，可以直接拖进启动器安装试用。

五、注意：插件页面由 PCL+ 在本机解析运行，插件可以执行本机程序、修改文件；请只安装你信任的插件。
<a href="https://ifdian.net/a/Rabbit-Spec"><img src="https://img.shields.io/badge/Support-爱发电-orange.svg?style=flat-square&logo=afdian" alt="Support on Afdian"></a> <a href="https://t.me/RabbitSpec"><img src="https://img.shields.io/badge/Telegram-我的频道-26A5E4.svg?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Channel"></a> <a href="https://space.bilibili.com/7135720"><img src="https://img.shields.io/badge/Bilibili-汤圆__Lyric-FB7299.svg?style=flat-square&logo=bilibili&logoColor=white" alt="Bilibili 汤圆_Lyric"></a>
<h1 align="center">iStoreOS-Flow</h1>

<p align="center">
  给 iStoreOS (OpenWrt) 做的 Home Assistant 轻量监控面板
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/Rabbit-Spec/iStoreOS_Flow/main/img/1.PNG?v=2" width="600"></img>
</p>

折腾 Home Assistant 接软路由的时候，试过不少现成方案：要么装一堆臃肿集成，要么靠 `top`、`ifconfig` 硬抠文本，跑久了路由器日志刷屏不说，CPU 还会莫名其妙起毛刺。干脆自己动手写了这套 **iStoreOS-Flow**。

核心思路很简单——既然 OpenWrt 自带 `ubus` 总线和 `jsonfilter`，直接读原生接口就完事了。一次免密 SSH 过去，几毫秒就能把 CPU 负载、温度、内存、ARP 在线设备数以及到 `223.5.5.5` 的外网 Ping 延迟打包成一份干净的 JSON 带回来，软路由那边几乎感觉不到负载。

## 几个顺手的设计细节

很多人家里的网络结构不一样，有人拿 iStoreOS 拨号当主路由，也有人挂在硬路由后面做旁路由。脚本会自动去找 `wan` 或 `pppoe` 接口：拿得到公网或上级分配的 IP 就按**主路由**统计外网口流量；拿不到就自动切到**旁路由**模式改读 `br-lan`，不用自己改两套代码。

日常看面板最关心的几件事我也顺手揉进去了：
* **多块硬盘自动轮播**：如果你的小主机插了多块 NVMe 或 SATA 盘，脚本会遍历 `/` 系统盘和 `/mnt/*` 下的真实挂载点（自动跳过 `cfg`、`log` 这类系统虚拟目录），在卡片上轮流展示剩余容量，不用拉一长串列表占地方。
* **网口插拔与协商速率**：直接读 `/sys/class/net` 状态，哪个口插了线、跑在 `1000M` 还是 `2500M` 一眼能看出来，排查网线降速很省心。
* **代理运行状态与远程重启**：顺带检测 `OpenClash`、`PassWall`、`PassWall2` 和 `Nikki` 进程是在跑还是停了；遇到网络抽风，面板上也留了一键重启路由的开关。

外观上配了一套自己调的 **Mushroom Glass** 毛玻璃卡片和 `Card-mod` 圆角阴影，手机竖屏、iPad 和电脑浏览器点开都不会乱排版。

## 📂 仓库目录

```text
├── spec/
│   └── install.sh            # 一键部署脚本（自动配好 SSH 免密、拉取文件并写入配置）
├── packages/
│   └── istoreos_flow.yaml    # HA 传感器定义与模板换算配置
├── scripts/
│   └── istoreos_flow.sh      # 跑在 HA 侧的数据采集脚本（Bash）
├── dashboards/
│   └── dashboard.yaml        # Mushroom 仪表盘卡片代码
├── themes/
│   └── mushroom-glass.yaml   # 明暗自适应的毛玻璃主题
└── img/
    └── istoreos_flow.jpg     # 面板顶部背景图素材
```

## 🧩 提前装好 3 个 HACS 前端卡片

导入面板前，先去 **HACS 商店**把下面三个常用前端组件装上，不然卡片样式和曲线出不来：
* **Mushroom**（卡片骨架）
* **Mini-Graph-Card**（历史趋势曲线）
* **Card-mod**（毛玻璃与阴影样式）

## 🚀 三步跑起来

### 1. 一键部署后端脚本与 SSH 免密
打开 Home Assistant 的终端（Terminal / SSH 插件或宿主机容器终端），把下面这行命令贴进去回车，跟着提示填好 iStoreOS 的 IP 和密码就行：

```bash
curl -sSL https://raw.githubusercontent.com/Rabbit-Spec/iStoreOS_Flow/main/spec/install.sh?$(date +%s) | bash
```

### 2. 切换主题
在 Home Assistant 左下角个人资料里，把界面主题选成刚装好的 **Mushroom Glass**。

### 3. 粘贴仪表盘代码
新建一个空白仪表盘视图，切到右上角「原始配置编辑器」，把仓库里 `dashboards/dashboard.yaml` 的内容整段贴进去保存，马上就能出数据。

---

## ⚠️ 使用提醒
* 部署前请先确认 iStoreOS 后台已经打开了 **SSH 访问权限**（默认路由地址按 `192.168.1.1` 处理，如果改过网段按安装向导提示输入即可）。
* 采集过程通过局域网 SSH 免密密钥（`/config/.ssh/id_rsa`）通信，千万别把路由器的 SSH 端口直接暴露到公网上。

---

### 📢 Telegram 频道

想第一时间获取 iStoreOS-Flow 的更新通知，欢迎订阅频道。  
👉 [点击加入 Telegram 频道](https://t.me/RabbitSpec)

### ☕ 赞助与支持

如果你觉得 **Rabbit-Spec** 的「iStoreOS-Flow」项目对你有帮助，欢迎请我喝杯咖啡。  
👉 [点击前往爱发电支持我](https://ifdian.net/a/Rabbit-Spec)

---

## 我用的机场
**我用着好用不代表你用着也好用，如果想要入手的话，建议先买一个月体验一下。任何机场都有跑路的可能。**<br>
> **「Nexitally」:** [佩奇家主站，一家全线中转线路的高端机场，延迟低速度快。](https://nxonearth.com/signupbyemail.aspx?MemberCode=0b532ff85dda43e595fb1ae17843ae6d20211110231626) <br>

> **「肯の机」:** [三网优化高端直连机场，直连机场天花板，支持协议丰富。](https://kendeji.io/#/auth?invite=uuYIpWNi) <br>

> **「TAG」:** [目前共有90+个国家地区节点，覆盖范围目前是机场里最广的。](482469.l49.net) <br>

---

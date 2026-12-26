# 搞半天还要自己拼？手搓一份Mangowc配置和声明式配置体验

## 0.前言

在配置好niri+DMS的方案之后，我原本以为几乎已经毕业，但是有人竟然挑刺，声称空载内存太高，于是我蠢人灵机一动找来同样是跑在wayland上的mangowc，因为这个合成器似乎占用更少。在网络上对于mango的评价和抨击主要在于社区资料太少，其他的倒没有什么评价。我查了一下资料确实少，可能也比较难找，不过作者给出了还算详尽的文档。不想看咋办？让ai帮你看得了。于是我先准备了gemini在旁边陪嫁，然后突然蠢人灵机一动套用了mangowc作者自己在github上发的一个配置，结果发现臭不可闻，不知道这个作者什么审美，给屏幕装一个莫名其妙的屎黄色蓝光滤镜，图标和字体更是不知道哪来的狗屎审美，我当即觉得mangowc难堪大用，一通`pacman -R`把他们都枪毙了。但是上了一天课之后，我突然反思，我觉得可能是dms那种高度集成化配置的轮椅坐多了害我没法走路了，那个作者配置的用的自己舒心完全是因为配置文件是他从头到尾手搓的，如果我想要一份舒心的配置，我显然需要也从头为自己去定制一套配置，感受强大的声明式配置，顺便练习使用neovim+lazyvim（其实中途好多次叛逃去kate），~~然后放到网上引得别人来用然后重走我的老路~~。

## 1.配置

### 1.0 准备环境/从默认配置开始

首先保准依赖：

`sudo pacman -S --needed base-devel git libinput mesa wlroots libxkbcommon pixman hyprlang`

之后再次动用aur神力：

`yay -S mangowm-git`

其实这一步会帮你补全依赖的。但是为了保险pacman那一项我也跑了一次。

之后我们需要：

**Create Configuration Directory**

mangowm looks for configuration files in `~/.config/mango/`.

* ```
  mkdir -p ~/.config/mango
  ```
* **Copy Default Config**
  A default configuration file is provided at `/etc/mango/config.conf`. Copy it to your local directory to start customizing.

```
cp /etc/mango/config.conf ~/.config/mango/config.conf
```

这样我们就有了一份默认的配置文件。现在来对这份文件开刀，一步步改成适合自己的。下面我把改动的地方列出来，其他的按默认就行了。

### 1.1 屏幕、动效、T430适配

旧的硬件不能调得太激进，更何况T430是来自2012的老兵。

```toml
# 帕琪77
# monitor=名字,分辨率,坐标,缩放 自己改
# 执行 wlr-randr 获取名字，通常是 LVDS-1
monitor=LVDS-1,1600x900@60,0x0,1
# 窗口特效部分
blur=0
blur_layer=0
blur_optimized=1
blur_params_num_passes = 2
blur_params_radius = 5
blur_params_noise = 0.02
blur_params_brightness = 0.9
blur_params_contrast = 0.9
blur_params_saturation = 1.2

shadows = 0 #关闭阴影
layer_shadows = 0
shadow_only_floating = 1
shadows_size = 10
shadows_blur = 15
shadows_position_x = 0
shadows_position_y = 0
shadowscolor= 0x000000ff

border_radius=6
no_radius_when_single=0
focused_opacity=1.0
unfocused_opacity=1.0
```

### 1.2 触控板

```toml
# Trackpad
# need relogin to make it apply
disable_trackpad=0
tap_to_click=1
tap_and_drag=1
drag_lock=1
# 我喜欢自然滚动
trackpad_natural_scrolling=1
disable_while_typing=1
left_handed=0
middle_button_emulation=0
swipe_min_threshold=1
```

### 1.3 窗口占比、大小、间距、niri卷轴逻辑：

```toml
# Appearance
gappih=2        # 窗口左右挨在一起，只留 2 像素缝隙
gappiv=2        # 窗口上下挨在一起，只留 2 像素缝隙
gappoh=4        # 窗口离屏幕左/右边缘只留 4 像素
gappov=0        # 上下间距设为 0。因为Waybar已经占了位、再留白就是浪费
borderpx=1      # 边框缩减到 1 像素
# T430屏幕这样子调 根据你的屏幕自己动
scratchpad_width_ratio=0.8
scratchpad_height_ratio=0.9
rootcolor=0x1a1b26ff
bordercolor=0x444444ff
focuscolor=0x7aa2f7ff
maximizescreencolor=0x89aa61ff
urgentcolor=0xad401fff
scratchpadcolor=0x516c93ff
globalcolor=0xb153a7ff
overlaycolor=0x14a57cff

# layout support:
# 虽然写了 tagrule，但缺少了一个默认布局的全局声明，这可能导致新创建的工作区不听话。
circle_layout=scroller
# tile,scroller,grid,deck,monocle,center_tile,vertical_tile,vertical_scroller
# 本人从niri转过来的 以下九项全部改为scroller并全部居中
tagrule=id:1,layout_name:scroller
tagrule=id:2,layout_name:scroller
tagrule=id:3,layout_name:scroller
tagrule=id:4,layout_name:scroller
tagrule=id:5,layout_name:scroller
tagrule=id:6,layout_name:scroller
tagrule=id:7,layout_name:scroller
tagrule=id:8,layout_name:scroller
tagrule=id:9,layout_name:scroller


```

### 1.4 去掉屎色滤镜

根源性的“屎黄”色彩 (Rootcolor)

在 `Appearance` 区域，作者预设了：`rootcolor=0x201b14ff`

* **问题**：这正是那个“屎黄”根源。在 Wayland 下，如果窗口有透明度或者壁纸没加载出来，这个底色会让你觉得屏幕坏了。
* **修正**：改为深灰色或深蓝色（Tokyo Night 风格）：`rootcolor=0x1a1b26ff`
* 作者脑子有病

### 1.5 快捷键（滚木）-模块化

```toml
# Key Bindings
# key name refer to `xev` or `wev` command output,
# mod keys name: super,ctrl,alt,shift,none
# 这一段我把他们全部换成了滚木 因为我们将要source=./bind.conf 谢谢！
#滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木#滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木#滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木#滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木#滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木#滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木#滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木 滚木

```

我们采用模块化配置，因此我们在配置文件末尾声明：

`source=./bind.conf `

同时顺便创建一个配置开机自启的脚本：

`exec-once=/home/pakiknowledge/.config/mango/autostart.sh`

别忘了给它chmod +x哦。

### 1.6 快捷键

```toml
# 我觉得按win+r就能立马重载很酷有没有人懂的
bind=SUPER,r,reload_config
# --- 系统逃生与核心功能 ---
# 为什么叫逃生 因为当你的gui崩坏的时候只有大喊terminal才能大仇得报
# 如果真的全卡死了，记得按Ctrl + Alt + F2到F6进入TTY核战避难所
bind=SUPER,Return,spawn,kitty
# rofi不好用别用了
bind=SUPER,space,spawn,fuzzel
bind=SUPER,q,killclient,
bind=SUPER+SHIFT,e,quit
# Mango 暂无 Niri 的热键覆盖层，用 reload 代替
bind=SUPER,r,reload_config
# --- 卷轴导航 (HJKL / 方向键) ---
# 其实我不太会用vim
# Mango 的 scroller 布局下：focusdir 对应 Niri 的 focus-column
bind=SUPER,h,focusdir,left
bind=SUPER,l,focusdir,righ
bind=SUPER,Left,focusdir,left
bind=SUPER,Right,focusdir,right

# 列内上下移动 (针对 stack 模式)
# 逗逗你的呀
bind=SUPER,k,focusdir,up
bind=SUPER,j,focusdir,down
bind=SUPER,Up,focusdir,up
bind=SUPER,Down,focusdir,down

# --- 窗口移动 (Shift + HJKL) ---
# 其实我大部分时候都用方向键
bind=SUPER+SHIFT,h,exchange_client,left
bind=SUPER+SHIFT,l,exchange_client,right
bind=SUPER+SHIFT,Left,exchange_client,left
bind=SUPER+SHIFT,Right,exchange_client,right
bind=SUPER+SHIFT,k,exchange_client,up
bind=SUPER+SHIFT,j,exchange_client,down
bind=SUPER+SHIFT,Up,exchange_client,up
bind=SUPER+SHIFT,Down,exchange_client,down

# --- 工作区管理 (回归数字键) ---
# view 对应 focus-workspace
# 有小键盘的小朋友请在num lock的陪同下配置哟
bind=SUPER,1,view,1,0
bind=SUPER,2,view,2,0
bind=SUPER,3,view,3,0
bind=SUPER,4,view,4,0
bind=SUPER,5,view,5,0
bind=SUPER,6,view,6,0
bind=SUPER,7,view,7,0
bind=SUPER,8,view,8,0
bind=SUPER,9,view,9,0

# tag 对应 move-column-to-workspace
bind=SUPER+SHIFT,1,tag,1,0
bind=SUPER+SHIFT,2,tag,2,0
bind=SUPER+SHIFT,3,tag,3,0
bind=SUPER+SHIFT,4,tag,4,0
bind=SUPER+SHIFT,5,tag,5,0
bind=SUPER+SHIFT,6,tag,6,0
bind=SUPER+SHIFT,7,tag,7,0
bind=SUPER+SHIFT,8,tag,8,0
bind=SUPER+SHIFT,9,tag,9,0

# --- 窗口尺寸与布局 ---
bind=SUPER,f,togglemaximizescreen,        # 类似 Niri maximize-column
bind=SUPER+SHIFT,f,togglefullscreen,
bind=SUPER,c,center_window,                # 需在 scroller 模式下
# bind=SUPER,r,switch_proportion_preset,     # 在预设宽度间切换
# 我喜欢手动调 我把win+r留给重载啦 如果你需要的话自己把井号删掉

# 尺寸微调 (Niri 的减号/等号习惯)
bind=SUPER,minus,resizewin,-50,0
bind=SUPER,equal,resizewin,+50,0

# --- 增强组件替代 (摆脱 DMS 进程) ---
# 剪切板改用cliphist
bind=SUPER,v,spawn_shell,cliphist list | wofi --dmenu | cliphist decode | wl-copy
# 概览模式
bind=SUPER,Tab,toggleoverview,0
bind=SUPER,d,toggleoverview,0

# --- 媒体与硬件控制 (T430 物理键) ---
# 注意：你需要安装 brightnessctl 和 wireplumber
bind=none,XF86AudioLowerVolume,spawn,wpctl set-volume @DEFAULT_AUDIO_SINK@ 3%-
bind=none,XF86AudioRaiseVolume,spawn,wpctl set-volume @DEFAULT_AUDIO_SINK@ 3%+
bind=none,XF86AudioMute,spawn,wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle
bind=none,XF86MonBrightnessUp,spawn,brightnessctl set 5%+
bind=none,XF86MonBrightnessDown,spawn,brightnessctl set 5%-

# --- 截图 (使用 grim + swappy) ---
bind=none,Print,spawn_shell,grim -g "$(slurp)" - | swappy -f -

# 保留经典 Alt+Tab 切换焦点
# 你还是忘不了Windows对吗 😢
bind=ALT,Tab,focusstack,next

# 同时保留SUPER+Tab 进入概览
# 好梦在何方...😴
bind=SUPER,Tab,viewoverview
```

这套逻辑之下，mod+回车是开启终端，mod+左右是滚动。mod+数字是工作区切换，mod+q关东西，mod+space开启全局搜索。

终端我选择kitty，因为之前在niri下已经配置好了，就不再另起炉灶了。

搜索这里作者默认用rofi，我们换用fuzzel。

### 1.7 给个壁纸

这太简单了，用sway bg然后加进自启动脚本就行了。

### 1.8 waybar

到这里基本可以用，但是我现在需要一个状态栏，我们用waybar+`mechabar`。

首先mechbar的依赖：

`sudo pacman -S --needed waybar brightnessctl wireplumber networkmanager upower`

`sudo pacman -S ttf-nerd-fonts-symbols-common otf-commit-mono-nerd ttf-font-awesome`

克隆

`git clone https://github.com/sejjy/mechabar.git ~/Downloads/mechabar`

搬运配置：

`cp -r \~/Downloads/mechabar/\* \~/.config/waybar/`

先把waybar加入自启脚本里。

然后大的来了，因为mechabar不是为mango设计的，config.jsonc里一堆`hyprland/`开头的东西，mango不认整个bar直接爆了。

事已至此，手搓！

首先mango官网文档：

> Module Configuration
>
> mangowm is compatible with Waybar's ext/workspaces module (Wayland  standard) or the dwl/tags module. We recommend ext/workspaces for the  best experience.
>
> Tip: You can also use the dwl/tags module, but ext/workspaces provides  better integration with mangowm's features. The ext/workspaces module  requires Waybar > 0.14.0.
>
> config.jsonc
>
> Add the following to your Waybar configuration:
>
> {  "modules-left": [    "ext/workspaces",    "dwl/window"  ],   "ext/workspaces": {    "format": "{icon}",    "ignore-hidden": true,     "on-click": "activate",    "on-click-right": "deactivate",     "sort-by-id": true  },  "dwl/window": {    "format": "[{layout}]  {title}"  }}
>
> Styling
>
> You can style the tags using standard CSS in style.css.
>
> style.css
>
> #workspaces {  border-radius: 4px;  border-width: 2px;  border-style:  solid;  border-color: #c9b890;  margin-left: 4px;  padding-left: 10px;   padding-right: 6px;  background: rgba(40, 40, 40, 0.76);}#workspaces  button {  border: none;  background: none;  box-shadow: inherit;   text-shadow: inherit;  color: #ddca9e;  padding: 1px;  padding-left:  1px;  padding-right: 1px;  margin-right: 2px;  margin-left:  2px;}#workspaces button.hidden {  color: #9e906f;  background-color:  transparent;}#workspaces button.visible {  color: #ddca9e;}#workspaces  button:hover {  color: #d79921;}#workspaces button.active {   background-color: #ddca9e;  color: #282828;  margin-top: 5px;   margin-bottom: 5px;  padding-top: 1px;  padding-bottom: 0px;   border-radius: 3px;}#workspaces button.urgent {  background-color:  #ef5e5e;  color: #282828;  margin-top: 5px;  margin-bottom: 5px;   padding-top: 1px;  padding-bottom: 0px;  border-radius: 3px;}#tags {   background-color: transparent;}#tags button {  background-color: #fff;   color: #a585cd;}#tags button:not(.occupied):not(.focused) {  font-size:  0;  min-width: 0;  min-height: 0;  margin: -17px;  padding: 0;  color:  transparent;  background-color: transparent;}#tags button.occupied {   background-color: #fff;  color: #cdc885;}#tags button.focused {   background-color: rgb(186, 142, 213);  color: #fff;}#tags button.urgent { background: rgb(171, 101, 101);  color: #fff;}#window {   background-color: rgb(237, 196, 147);  color: rgb(63, 37, 5);}
>
> Complete Configuration Example
>
> Tip: You can find a complete Waybar configuration for mangowm at waybar-config.

意思是：不要用 `wlr/workspaces` 或 `hyprland/workspaces`，请认准 **`ext/workspaces`**。

编辑config.jsonc:

```json
{
    "include": [
        "~/.config/waybar/modules/*.jsonc",
        "~/.config/waybar/modules/custom/*.jsonc"
    ],

    /*------------
        Layout
    ------------*/

    "modules-left": [
        "custom/user",
        "custom/left_div#1",
        "ext/workspaces",     // 关键：换成 ext
        "custom/right_div#1",
        "dwl/window",        // 关键：换成 dwl 专用的窗口标题
        "custom/distro"
    ],

    "modules-center": [
        "custom/left_div#2",
        "temperature",
        "custom/left_div#3",
        "memory",
        "custom/left_div#4",
        "cpu",
        "custom/left_inv#1",
        "custom/left_div#5",
        "custom/distro",
        "custom/right_div#2",
        "custom/right_inv#1",
        "idle_inhibitor",
        "clock#time",
        "custom/right_div#3",
        "clock#date",
        "custom/right_div#4",
        "network",
        "bluetooth",
        "custom/right_div#5"
    ],

    "modules-right": [
        "mpris",
        "custom/left_div#6",
        "group/pulseaudio",
        "custom/left_div#7",
        "backlight",
        "custom/left_div#8",
        "battery",
        "custom/left_inv#2",
        "custom/power"
    ],

    /*-------------
        Options
    -------------*/

    "layer": "top",
    "position": "top",
    "height": 30, // 稍微缩减高度适配 T430
    "spacing": 0,
    "mode": "dock",
    "reload_style_on_change": true,

    // 关键配置：Mangowm 专用的工作区逻辑
    "ext/workspaces": {
        "on-click": "activate",
        "format": "{name}",
        "all-outputs": true,
        "sort-by-number": true
    },

    "dwl/window": {
        "format": "{title}",
        "max-length": 20
    }
}
```

这样之后就算是把waybar配置成功“嫁接”进mango了。但是这个适合waybar还是不太能用的状态。这里的坑后面单独开一章讲。

### 1.9 自启动文件配置

```bash
!/bin/bash
#debug用
echo "脚本于 $(date) 执行了" >>/tmp/mango_debug.log
# 1. 启动输入法 (Fcitx5)
fcitx5 -d --replace &

# 2. 启动壁纸 (轻量级)
swaybg -i "图片路径" -m fill &

# 3. 剪切板监听 (SUPER+V 的前提)
wl-paste --type text --watch cliphist store &
wl-paste --type image --watch cliphist store &

# 4. 通知中心 (mako，极轻)
mako &
# 5.waybar
# 确保每次重载配置时先杀掉旧的，再开新的
pkill waybar
waybar &
# 6.控制合盖锁屏
swayidle -w \
  before-sleep 'swaylock -c 120c12' &

```

### 1.10 让fuzzel适配壁纸的颜色

1. **打开文件**：` ~/.config/fuzzel/fuzzel.ini`
2. **修改 `[colors]` 部分**。颜色格式是 `RRGGBBAA`（最后两位是透明度，`ff` 是不透明）：

   ```toml
   [colors]
   # 背景：非常暗的紫黑色，保证对比度
   background=141014f2
   # 文字：淡淡的粉紫色，柔和
   text=eddfedff
   match=c341c4ff
   # 选中行背景：取主色调，但降低饱和度和明度，避免反差太大
   selection=9e329eff
   # 选中行文字：纯黑，保证清晰度
   selection-text=000000ff
   # 边框：主色#c341c4
   border=c341c4ff[colors]
   background=1a1b26ff  /* 背景色 */
   text=c0caf5ff        /* 字体色 */
   match=bb9af7ff       /* 搜索匹配到的字符颜色 */
   selection=89aa61ff   /* 选中行的背景色 */
   selection-text=1a1b26ff /* 选中行的字体色 */
   border=89aa61ff      /* 边框颜色 */
   ```

### 1.11 fcitx5在fuzzel里罢工

换用fuzzel-ime-git这个包。（用aur）

## 2. waybar/其他小问题

### 2.1 把waybar的西式日期显示改回YYYY/MM/DD

打开 `~/.config/waybar/modules/clock.jsonc`，找到 `clock#date` 的部分，把 `format` 改成你想要的样式：

```json
{
    "clock#time": {
        "format": "󱑒 {:%H:%M}",
        "min-length": 8,
        "max-length": 8,
        "tooltip-format": "<b>Standard Time</b>: <span text_transform='lowercase'>{:%I:%M %p}</span>"
    },

    /*--------------
        Calendar
    --------------*/

    "clock#date": {
        "format": "󰸗 {:%Y-%m-%d}",
        "min-length": 14, 
        "max-length": 16,
        "tooltip-format": "{calendar}",
        "calendar": {
            "mode": "month",
            "mode-mon-col": 6,
            "format": {
                "months": "<span alpha='100%'><b>{}</b></span>",
                "days": "<span alpha='90%'>{}</span>",
                "weekdays": "<span alpha='80%'><i>{}</i></span>",
                "today": "<span alpha='100%'><b><u>{}</u></b></span>"
            }
        },
        "actions": {
            "on-click": "mode"
        }
    }
}"clock#date": {
    "format": "󰃭  {:%m月%d日}", // 改为月-日格式
    // 或者用更简单的 "format": "󰃭  {:%Y-%m-%d}", 
    "tooltip-format": "<big>{:%Y %B}</big>\n<tt><small>{calendar}</small></tt>"
}
```

### 2.2 把TRAY托盘逻辑写回来

其实我不太需要这个，但是clash-verge我想右键让他进内核模式，不然它那个webkit太吃内存了。

依赖：

`sudo pacman -S libappindicator-gtk3 libwaitman`

确保 Waybar 已开启托盘模块

编辑 `~/.config/waybar/config.jsonc`，确保 `modules-right`（或左/中）里包含 `"tray"`，并且有对应的配置：

```json
"modules-right": [
    "tray",  // 必须有这一行
    "clock"
],
"tray": {
    "icon-size": 18,
    "spacing": 10
}
```

由于已经设置了自动包含 `~/.config/waybar/modules/*.jsonc`，可以专门为一个托盘创建一个独立文件。

**新建文件**：`nvim ~/.config/waybar/modules/tray.jsonc`

**写入内容**：

```json
{
    "tray": {
        "icon-size": 18,
        "spacing": 10,
        "show-passive-icons": true
    }
}
```

---

## 3.配置后的空载内存/之后的改进

![swappy-20260424\_182555.png](/img1/1777026305114532621.png)
![swappy-20260424\_182555.png](/img1/屏幕截图_20260424_201049.png)

![swappy-20260424\_182555.png](/img1/swappy-20260425_142332.png)


| 环境        | 空载内存 |
| ----------- | -------- |
| niri+dms    | 1.47G    |
| KDE Plasma6 | 1.96G    |
| mangowc     | 795M     |

后续改进方向：用matugen自动取色应用到waybar和fuzzel的配置里。



---

> 作者: 8777  
> URL: https://pakiknowledge.pages.dev/posts/mangowcconf/  


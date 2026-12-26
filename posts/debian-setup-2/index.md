# Debian13 Stable 'Trixie':相爱相杀 PT.2


终于啊 终于啊 放弃了动荡的nix回到了老迈的Debian.
本文将会忠实的记录在重新选择Debian13 stable作为系统的时候遇到的各种问题.

---

### 0.初期
 - 0.? 在安装器选择xfce时 fcitx基本上在x11层面已经有一份优秀的预配置。
 
 - 0.?? debian神秘lightdm反人类默认配置问题
  sudo编辑 `/etc/lightdm/lightdm.conf`
  找到
  `#greeter-hide-users=false`
  取消掉注释
    
 - 0.1 神秘sudoer问题
  不要设置root账户即可。否则需要手动将普通用户加入wheel组。

 - 0.2 基础组件问题
 git | curl | neowofetch(idk what's this and what's the matter with `neofetch`)
 source:apt

 - 0.3 vim issue
 非常搞耍 非常不好用 debian上游对vim的打包策略令人忍俊不禁 不得已临时启用mousepad
 谁告诉我apt装的 `vim` | `vim-gtk` | `vim-nox` 这些到底是什么东西呢
 
 - 0.4 启用`nix-bin` (source:apt)
 
 加入nix组
 `sudo usermod -aG nix-users an1mesuck`
  reboot 
 sudo nano /etc/nix/nix.conf
 
 写入`experimental-features = nix-command flakes`
 
 随后`sudo systemctl restart nix-daemon` 
 
 随后unstable指向科大： `nnix registry add nixpkgs 'https://mirrors.ustc.edu.cn/nix-channels/nixpkgs-unstable/nixexprs.tar.xz'`
 
 编辑/etc/nix/nix.conf 
 
 写入 `substituters = https://mirrors.ustc.edu.cn/nix-channels/store https://cache.nixos.org/`
 
 随后 `sudo systemctl restart nix-daemon`
 
 - 0.5 让nix负责一些包
  fastfetch：debian源中的包太老 不支持颜色写法
  starship：同上 基本上是写法不支持的问题
  uv：apt没有
  greenclip：同上，但是也没法用
  i3status-rust：同上。但是i3解析器调用强制要求绝对路径
  nodejs24：官方源（stable）只有node20.
  
 - 便利替代
  zoxide | eza | ripgrep | fzf  （from apt）
  特例：bat bat在debian上的调用命令是：`batcat` 而不是 `bat` (这个apt上也是有的)
  
```
  (正在读取数据库 ... 系统当前共安装有 127730 个文件和目录。)
准备解压 .../bat_0.25.0-2+b2_amd64.deb  ...
正在解压 bat (0.25.0-2+b2) ...
正在设置 bat (0.25.0-2+b2) ...
正在处理用于 man-db (2.13.1-1) 的触发器 ...

an1mesuck  ~  14:41 
batcat
^C⏎                                                                                                     
an1mesuck  ~  14:41 
whereis bat
bat:

an1mesuck  ~  14:41 
whereis batcat
batcat: /usr/bin/batcat /usr/share/man/man1/batcat.1.gz
```

 - ⚠️：Helix
  helix在debian apt的包名为`hx`  但是这几把玩意被Debian上游打包烂了 这个包在stable上不知道为什么没有任何的代码高亮，Debian这群人真的是魔了。改用nix pkg 则没有任何问题
  
 - 0.5 i3wm的拼装配置
  这个地方开始体现nix的好处了 因为这个地方拼的实在是太散了 但是话又说回来了 apt的镜像比nix稳定多了
  
  apt负责的包：`i3` | `picom` | `rofi` | `dunst` | `nitrogen`
  
  nix补齐的包则有 `i3status-rust` | `nixpkgs#haskellPackages.greenclip`
  
  但是这两个包各自有各自的脑残问题 greenclip直接无法被唤起 于是改用 
  https://github.com/glyphpoch/greenclip-deb  
  只能说依旧是PSOIX的技术负债 i3默认找`/usr/bin` 但是Debian上nix给你的包呢则自己跑去
  
  /nix/store/ ~一坨哈希~ -profile/bin/named 
  
  这导致 
```
 status_command i3status-rs /home/an1mesuck/.config/i3status-rust/config.toml	
 
```
  这种写法直接变成残废 只能使用：

```
status_command /home/an1mesuck/.nix-profile/bin/i3status-rs /home/an1mesuck/.config/i3status-rust/config.toml

# 附注： 
→ whereis i3status-rs
i3status-rs: /nix/store/fz0gvgpw45hw1m425la3yk84vjdbx594-profile/bin/i3status-rs

→ command -v i3status-rs
/home/an1mesuck/.nix-profile/bin/i3status-rs

```

 - 0.6 nix遗产
  GTK问题:nix中可以直接声明\在debian中 需要从apt拉取`nwg-look` 来统一GTK在i3wm下的行为
  
  npm问题: `npm set prefix ~/.npm-global`
  
  bun问题: `npm config set allow-scripts=bun --location=user`  (存疑)
  
  qt问题: 先从apt安装`kvantum` + `qt5ct` + `qt6ct` 然后在`~/.xprofile`中写入
  
   export QT_QPA_PLATFORMTHEME=qt5ct

- 0.7 rustc 工具链问题
 
  由于先前安装了 `librust-tree-sitter-cli-dev` 顺带依赖了 `rustc` 和 `cargo` 但是apt的版本实在太老.
  
  于是选择从apt拉 `rustup`
  
  随后:

```

export RUSTUP_DIST_SERVER=https://mirrors.tuna.tsinghua.edu.cn/rustup
export RUSTUP_UPDATE_ROOT=https://mirrors.tuna.tsinghua.edu.cn/rustup/rustup   
rustup default stable
mkdir -p ~/.cargo

```
随后编辑  ~/.cargo/config.toml

写入

```
 [source.crates-io]
replace-with = "rsproxy-sparse"
[source.rsproxy-sparse]
registry = "sparse+https://rsproxy.cn/index/"
[net]
git-fetch-with-cli = true

```
 - 0.8 krita i18n问题
 apt默认不会拉`krita-l10n` 这个包 需要手动装完这个才会有中文化
 这里系统自带的apt search不太好用. 选择`cargo install fex`


---


### 混合管理问题：

 - 1、nodejs 通过 fnm 管理 fnm本身来自 官方安装脚本
     + fnm名下管理 node-LTS-26 
     
 - 2、rust 通过 rustup 管理 rustup本身来自 apt
      + rustup名下管理 rustc 1.100.1 (20ddd0171 2026-11-25) 和 cargo 1.100.1 (3acc79c0c 2026-11-05)
        + cargo名下管理 软件包搜索工具 Fex
        
 - 3、 bun运行时 本身 通过 bun官方安装脚本 安装 
        + bun名下管理 oh-my-pi
 - 4、 nix (Nix) 2.26.3 从 apt 安装
         + i3status-rs **无法** 通过cargo安装 他由 nixpkg管理
         + uv/updog/etc. 同理 他们有些原因是 apt源内的太旧 而有些因为apt没有
 - 5、greenclip 由 本人亲自审核过的第三方仓库打包 的 .deb 引入
         +  https://github.com/glyphpoch/greenclip-deb  
 
---
```mermaid
graph TD
    subgraph 安装来源
        OfficialScript["官方安装脚本"]
        APT["apt 源"]
        ThirdPartyDeb["第三方 .deb 包"]
        NixPkg["nixpkg"]
    end

    subgraph 版本管理器
        FNM["fnm"]
        Rustup["rustup"]
        Nix["nix (Nix) 2.26.3"]
    end

    subgraph 工具链与运行时
        NodeLTS["node-LTS-26"]
        Rustc["rustc 1.100.1"]
        Cargo["cargo 1.100.1"]
        Bun["bun 运行时"]
        Greenclip["greenclip"]
    end

    subgraph 由版本管理器管理的工具
        Fex["Fex (cargo 软件包搜索工具)"]
        OhMyPi["oh-my-pi"]
        I3status["i3status-rs"]
        UV["uv / updog / etc."]
    end

    %% 来源关系
    OfficialScript -->|安装| FNM
    OfficialScript -->|安装| Bun
    APT -->|安装| Rustup
    APT -->|安装| Nix
    ThirdPartyDeb -->|引入| Greenclip

    %% 管理关系
    FNM -->|管理| NodeLTS
    Rustup -->|管理| Rustc
    Rustup -->|管理| Cargo
    Cargo -->|管理| Fex
    Bun -->|管理| OhMyPi
    Nix -->|管理| I3status
    Nix -->|管理| UV

    %% 标注无法通过 cargo 安装
    I3status -.->|无法通过 cargo 安装| Cargo
    UV -.->|apt 源过旧或缺失| APT

    %% 链接标注
    Greenclip -.->|来源仓库| Link["github.com/glyphpoch/greenclip-deb"]
```



---

> 作者: 8777  
> URL: https://pakiknowledge.pages.dev/posts/debian-setup-2/  


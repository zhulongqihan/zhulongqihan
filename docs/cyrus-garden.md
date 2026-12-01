# Cyrus 的南京花园

打开 Cyrus 的 GitHub 主页，先看见花瓣在名字旁舒展，再读到一句「从北京到南京，沿途写了几行。」北京和南京分别对应他的本科与硕士经历。南京也给花园提供天气，让页首的天空和页尾的草地有了同一个地点。[查看主页](https://github.com/zhulongqihan)

## 从署名到作品

页首是一幅 900 × 300 的横幅。浅色版用珊瑚色花瓣、杏色花心和灰绿叶片围住署名，深色版调整花叶与文字配色。页面没有音轨。花开、摇曳与页尾小猫的动作都在 SVG 里，阅读正文、打开链接不需要等动画播完。

正文保留中文第一人称。Cyrus 写自己从北京邮电大学计算机本科到南京大学软件工程硕士在读的经历，也留了两处可以亲自打开的细节。2022 年夏天的一篇短文通向旧博客，后来自己搭的博客里有一只可以梳毛的像素羊。写到 Java 后端和桌面软件时，用《几度》里「一张照片、一行字」说明这个作品能做什么。[《烛龙栖寒初试》](https://zhulongqihan.github.io/2022/07/11/%E7%83%9B%E9%BE%99%E6%A0%96%E5%AF%92%E5%88%9D%E8%AF%95/) · [《几度》](https://github.com/zhulongqihan/Memento)

三朵小花是快捷入口。可见标签用英文，替代文字用中文。花瓣每 14 秒转一圈，标签保持静止。

| 花标 | 中文名称 | 去向 |
| --- | --- | --- |
| BLOG | 个人博客 | [读新博客](http://cyruszhang.online) |
| PROJECTS | 作品集 | [看作品展示](http://cyruszhang.online/showcase) |
| ARCHIVE | 旧博客归档 | [按时间翻旧文章](https://zhulongqihan.github.io/archives/) |

快捷入口下面的「技术花圃」沿用 Yuki 的五瓣花分组与细边胶囊。每枚标签都能点进 Cyrus 公开项目中的一处实现或依赖。例如，RAG 通往 AeroFlow 的检索服务，Pillow 通往照片水印的绘制代码。每个标签都是独立图片，同一组在窄屏上可以换行。[Yuki 的原版标签](https://github.com/yuki4266/yuki4266/blob/c6a940d5aa0696a36210a2966acb59144c60e8c8/scripts/gen_chips.py)

再往下是三列九类的仓库导航。想找游戏，可以直接点「游戏」查看带相应 topic 的仓库。作品集适合浏览展示，分类表适合直接找代码。页尾的猫和季节草地收住画面，下方小字标明花园美术和天气绘制的来源。

手机上两幅场景等比缩小，个人经历和项目链接仍用正文大小显示。九类导航保留三列，较长的中文名称可以折行。发布时用 390 像素宽的 Edge 窗口检查过线上主页，README 内容区宽 308 像素，九个分类入口均在，README 内容区没有横向溢出。

## 天气、季节与深浅配色

同一场南京的雨，浅色主题和深色主题都能看到。GitHub Actions 为同一种天气和季节各生成一套日景和夜景，访问者浏览时，`<picture>` 根据渲染环境的 `prefers-color-scheme` 选择版本。因此，即使南京在白天，使用深色主题的人也可以看到夜景。无法匹配深色条件时，图片使用默认的日景版本。

| 画面依据 | 当前设置 |
| --- | --- |
| 天气 | 取南京坐标北纬 32.06°、东经 118.80° 的 Open-Meteo 当前天气代码，画成晴、云、雨、雪、雾或雷暴。 |
| 季节 | 按 `Asia/Shanghai` 的当地月份和北半球判定。3–5 月为春，6–8 月为夏，9–11 月为秋，12–2 月为冬。 |
| 检查频率 | 计划每 3 小时检查一次，表达式为 `23 */3 * * *`。换成北京时间是每天 02:23、05:23、08:23、11:23、14:23、17:23、20:23、23:23，实际启动时间以 Actions 记录为准。 |

页面直接读取仓库中上一次生成的 SVG，无需访客提供位置或请求天气接口。状态相同且页首已有对应天气图层时，本轮跳过重绘和提交。天气请求失败会沿用上次记录的天气，首次运行若没有记录则回退为晴天。即使定时任务中断，已提交的画面和正文仍可访问。首次发布运行成功，状态为 `clear-winter`（冬季晴景），与已有图层一致，因而没有产生新的素材提交。[首次运行记录](https://github.com/zhulongqihan/zhulongqihan/actions/runs/46702938218)

## 修改与维护

下表中的路径均从个人主页仓库根目录开始。

| 想改什么 | 文件与做法 |
| --- | --- |
| 自我介绍、站点地址、分类 | 编辑 `README.md`。站点地址在正文及花标的 `href` 中分别维护。分类表使用 GitHub topic 搜索，改分类时同步检查相应仓库的 topic。 |
| 花标英文或颜色 | 编辑 `assets/blog.svg`、`assets/projects.svg` 或 `assets/archive.svg`。更新可见名称时一并修改 SVG 的 `<title>` 和 README 的中文 `alt`。 |
| 技术花圃 | 每个组名与标签在 `assets/tech/` 中各有一张 SVG。链接在 README 的「技术花圃」一节。新增标签时选一个真实使用该技术的公开文件，改名时同步更新图片标题与替代文字。 |
| 页首名字、副标题、花形 | 编辑日景源图 `assets/bloom-header.svg`，把个人改动放在天气注释区块外。保留结束标记 `<!--/WEATHER-->`，并将开始标记还原为 `<!--WEATHER-->`，下次运行就会重绘天气并同步生成 `assets/bloom-header-night.svg`。 |
| 城市、频率 | 编辑 `.github/workflows/garden.yml` 的 `lat`、`lon`、`tz`、`hemisphere` 或 `schedule`。换城市时同步更新 README、页首标题及替代文字中的地名。工作流设有 `sky: "false"`，天气绘在现有页首里。 |
| 页尾花园与猫 | `assets/garden-footer.svg` 和 `assets/garden-footer-night.svg` 由 Living Scene 生成。手改这两张成图会在下次重绘时被覆盖。要持续保留造型变化，需修改生成器，并在工作流中引用对应版本。 |
| 核对更新 | 到 GitHub 的 **Actions → 南京花园 → Run workflow** 手动触发，查看日志并核对 `.github/scene-state` 的「天气-季节」值。切换明暗主题后分别查看页首和页尾。 |

花园沿用 Yuki 主页的开花美术和 Living Scene 场景生成器。再分发这些素材或其衍生版本时，保留 `licenses/profile-MIT.txt` 与 `licenses/living-scene-MIT.txt` 中的版权和许可声明。工作流已将 Living Scene 固定到具体提交，升级时可先核对该版本的输入和生成文件。[Yuki](https://github.com/yuki4266) · [Living Scene 固定版本](https://github.com/yuki4266/living-scene/tree/f2613767bd0f57f57ab22a8b1501d1fbc02f3efb)

技术图标取自 Simple Icons 13.21.0，MCP 图标取自 15.18.0。Rust 齿轮标志由 Rust 项目提供，此处调整了大小和颜色，标志沿用 CC BY-SA 4.0 许可。[Simple Icons](https://github.com/simple-icons/simple-icons) · [Rust 标志](https://rust-lang.org/media-guide/) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

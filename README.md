![mini-game-video-skill — 小游戏宣传视频制作](docs/images/social-preview.png)

# mini-game-video-skill

为小游戏制作实机宣传视频的 Skill，适用于 Claude Code、Codex、Muse、Google Antigravity。

## 做什么

- 用无头浏览器在本机真正打开小游戏，实际操作游玩并录屏，不用 AI 生成画面，不照代码重画界面，不用截图连拍拼视频。
- 快剪：开头 3–4 秒钩子，接着标题、核心玩法、系统、高光、真实结算，结尾在结算画面上念“不用下载。点击即玩。”
- 竖版游戏和横版游戏都能做：竖版游戏做 16:9 成片时两侧放章节信息栏，横版游戏直接顶满全幅。
- 解说和 BGM 按 -14 LUFS 混音，交付前验查解说真的在成片音频里，不只看响度。

## 需要你准备什么

- **小游戏文件**：能直接打开玩的 HTML 文件、游戏包或可玩链接，资源齐全，本机能打开，不需要登录、付费或平台审核才能进主界面。
- **小游戏名**：正式名，不要只给文件名。
- **时长和版式**：默认 70 秒、16:9，要改直接说，例如“60 秒、9:16”。
- **本机工具**：Chrome / Chromium（无头浏览器录制用）、ffmpeg / ffprobe（验收用）。本机没有的，需要你自己先装好。
- 可选：解说音色（推荐男声激情有力）、想突出的玩法、一定要出现 / 一定不要出现的画面、容易读错的字、BGM 偏好、参考视频、发布平台、交付时间。

## 安装

```bash
# Claude Code
cp -r mini-game-video ~/.claude/skills/

# Codex
cp -r mini-game-video ~/.codex/skills/

# Muse
cp -r mini-game-video ~/workspace/custom-skills/

# Google Antigravity（当前项目）
cp -r mini-game-video <项目根目录>/.agents/skills/

# Google Antigravity（全局）
cp -r mini-game-video ~/.gemini/config/skills/
```

## 使用

上传小游戏文件，然后说“为我的 xxx 游戏制作一个 70 秒、16:9 的视频”，把 xxx 换成你的游戏名。没有 BGM、解说语言或解说音色时，先问你是否使用推荐的：BGM 用 Agent 在本机现做的通用 BGM、你自带 BGM，或不要 BGM；解说用 https://tts.wangwangit.com 生成（云希男声）、你指定其他语言 / 音色，或不要解说。其他没说的，缺了会先问你，不自行补设定。

| 参数 | 默认值 |
| --- | --- |
| 成片时长 | 70 秒整 |
| 画幅 | 16:9，1280×720，30 帧 |
| 解说音色 | 男声，激情、有力（推荐用 https://tts.wangwangit.com 生成，音色微软云希 zh-CN-YunxiNeural） |
| 解说语言 | 中文（普通话） |
| BGM | Agent 在本机现做的通用 BGM，按画面卡点混音（Skill 不自带音频文件） |
| 游戏方向 | 按游戏原生方向定 |

## 文件

```
mini-game-video/
├── SKILL.md                          # 执行规则
├── skill.yaml                        # Muse 元数据
└── references/
    ├── mini-game-video-guide.md      # 制作清单：通用规则、每游戏填写表、自检表、下单模板
```

## 会不会下载其他资源

不会。这个 Skill 不下载游戏、不下载素材、不下载模型或资源，也不把游戏源码上传到任何公开链接。解说需联网调推荐的 TTS 接口生成，不属于下载文件。录制和验收只在本机进行，用的是你上传的游戏文件、本机浏览器和 ffmpeg / ffprobe。Skill 不自带音频文件：解说和 BGM 由 Agent 按订单在本机现做、混音——解说走接口生成，不用浏览器打开网页：调 https://tts.wangwangit.com 的语音合成接口（兼容 OpenAI TTS 格式，/v1/audio/speech），音色微软云希 zh-CN-YunxiNeural。BGM 在本机合成。Agent 没有可用接口或做不出 BGM 时，会先如实告诉你，改选你自带或不要 BGM / 不要解说。

只有一个例外：如果你的小游戏本身要联网加载外部资源才能玩，录制时会如实记录；加载不出来的部分不补假画面。

## 如果小游戏没法玩

先试玩，再开工。Skill 会检查：入口能不能打开、主界面能不能显示、资源有没有加载完、有没有白屏或报错、能不能开始游戏并实际操作一局、结算能不能出来。

- **完全玩不了**：停下来，不录制、不编造、不拿截图或其他游戏的画面顶替。告诉你具体问题（缺哪个文件、哪一步打不开、是不是要登录 / 验证 / 联网），以及要补什么。拿到能玩的文件后，从头重新检查。
- **部分能玩**：能玩的部分照常做，打不开的功能在交付时如实说明缺失，不补假画面。
- **文件能打开但内容不对**：例如视频里的游戏名和项目说明不一致，指出差异和来源，请你确认，不直接认定其中一方正确。

## 交付

成片 MP4、解说单独音频、BGM 单独音频、解说文案、BGM 卡点表，并如实告诉你验查结果和已知的不足。

## License

MIT，见 [LICENSE](LICENSE)。

---

<details>
<summary><sub>作者</sub></summary>

<sub>Springt — [X](https://x.com/hero88996) · [YouTube](https://www.youtube.com/@AI-Bliss88)</sub>

</details>

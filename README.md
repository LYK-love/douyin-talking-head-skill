# LYK Douyin Talking-Head Skill

我的抖音竖屏口播剪辑技能：自然原速、紧凑停顿、白色描边大字幕、中文语义换行和真实肤色，适合学习记录、做题日常与科研生活。

从 2026-12-04 的实际剪辑中整理。包含按帧同步音画字幕、手机 HDR 转 SDR、大字幕及中英混排的经验。默认不加背景音乐、营销片头和固定 CTA。

## 安装

在 Codex 中发送：

```text
用 $skill-installer 安装 https://github.com/LYK-love/douyin-talking-head-skill/tree/main/skills/lyk-douyin-editor
```

## 使用

```text
用 $lyk-douyin-editor 按我的抖音风格剪 ./input/recording.mov。
保留自然语速，剪掉重复和多余停顿，使用中文大字幕。
输出带字幕 MP4 和同版 SRT，保留后续修改所需文件。
```

技能是工作指令，不自带剪辑软件、模型或云服务。文件式工作流需要 FFmpeg/ffprobe（相关处理需 zscale、tonemap、libass）及可用转录方式；也可遵循用户指定的编辑器工作流。

## 内容

- [技能入口](skills/lyk-douyin-editor/SKILL.md)
- [技术参数与实际经验](skills/lyk-douyin-editor/references/production.md)

公开仓库只包含通用工作流程和参数，不含原片、人像、录音、私人路径、未发布逐字稿及凭证。使用技能不等于授权发布视频。

参考过 [Koki Short Video Skill](https://github.com/kokiainet/koki-short-video-skill) 的组织方式；这里根据本人的实际剪辑重新编写，默认风格与其不同。

许可证：MIT。

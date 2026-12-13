# doubao-video-package · 视频/短剧生产资料

## 目录说明

### 根目录（早期双男主短片诊断包）
- `final-video.mp4`：早期成片
- `instructions.txt`：原分镜提示词
- `male1-red-4view.jpg` / `male2-black-4view.jpg`：角色四联参考图

### animal-drama/（《苍狼临林》第一集 · 动物修仙爽剧）

| 文件 | 用途 |
| --- | --- |
| `handbook_ep1.md` | 制作指导手册：角色/场景 bible、8 镜分镜、锁定词、负面词、可拍性自检与废片标签 |
| `muse_handover_ep1_v02.md` | 交给 Muse 的交接指令包：自包含逐镜 Prompt、DS/Gemini API 验收模板、跨镜接续规则 |
| `prompts/prompts_ep1_8shots.md` | 8 段视频生成 Prompt 母版（含身份锁定词与负面词原文） |
| `refs/ref_achen.png` | 阿尘（主角小柴犬）定妆母版，镜 2/3/4/5/6/7 身份参考 |
| `refs/ref_chiyan.png` | 赤焰（反派红狐）定妆母版，镜 2/8 身份参考 |
| `refs/ref_molao.png` | 墨老（玄龟师父）定妆母版，本集不出场，第二集备用 |
| `clips/clip_SEG01.mp4` | 已完成片段 SEG01 镜 1 冷开场（720×1280，9:16，5.06 秒） |
| `clips/record_SEG01.md` | SEG01 生成记录与实际参数 |

### panda-drama/（《竹林守护者·团团》熊猫短剧）

| 文件 | 用途 |
| --- | --- |
| `handbook_panda.md` | 熊猫萌宠逆袭短剧手册：角色 bible、分镜 Prompt、验收清单与 DS/Gemini 分工 |

## 外部素材链接（角色定妆母版）

- 阿尘（主角小柴犬）：https://aka.doubaocdn.com/s/h88lONEsjK
- 赤焰（反派红狐）：https://aka.doubaocdn.com/s/bt3TlUUII8
- 墨老（玄龟师父，第二集备用）：https://aka.doubaocdn.com/s/cyWIHLCU99
- 镜 1 成片在线链接：https://aka.doubaocdn.com/s/4dm2b0G9kc

## 使用顺序

1. 先读 `animal-drama/muse_handover_ep1_v02.md`：按角色 bible 上传定妆母版，粘贴对应镜次 Prompt。
2. 每镜先走 DS 预检 → 出静帧 → Gemini 验收 → 通过后再图生视频 → 抽帧验收。
3. 代表镜优先：SEG02 双人受辱、SEG05 眼神崛起、SEG08 反派钩子；风格稳定后再补其余镜。
4. 8 段全部通过后，在剪辑工具按 SEG01→SEG08 顺序拼接。

## 备注

- 图片与视频为 CDN 临时链接，若失效需重新生成定妆母版与片段。
- 仓库内不含任何 API key、token 或密钥。

# My IP Illustrations

> 16:9 横版 | 本人固定人物 IP | 黑色素描 | 纯白底 | 少量红橙蓝中文批注 | Codex Skill

这是从 [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) 改编的个人正文配图 Skill。它保留原项目“先理解文章认知锚点，再发明怪诞手绘隐喻”的方法，但把默认“小黑”角色替换为用户本人的固定人物 IP。

## 人物 IP

固定识别点：

- 成年东亚女性比例
- 肩长、偏分黑发
- 黑色矩形粗框眼镜
- 柔和椭圆脸，温和、可信、有行动感
- 黑色墨线、铅笔或炭笔素描表现
- 纯白背景，人物不被主题色换色

相机、背包、运动鞋和具体衣服只是可选道具。动作、表情和场景可以变化，但人物身份保持一致。

24 张本人 IP 参考图位于：

```text
my-ip-illustrations/assets/ip-reference/
```

生成每张图时按脸部与动作需要选择 2-4 张即可。参考图只用于人物身份、轮廓与姿态；忽略贴纸白边、透明底、方形画幅、旧文字和旧道具。

## 产出

- 16:9 横版中文正文配图
- 一篇文章通常 4-8 张 shot list
- 每张图包含主题、核心意思、结构、人物动作和短中文标注建议
- 最终 PNG 保存到 workspace 的 `assets/<article-slug>-illustrations/`

默认不做 PPT、正式流程图、商业海报、贴纸包或密集文字信息图。

## 视觉规则

- 纯白背景，不要纸纹、米色、阴影、渐变
- 黑色手绘线稿或素描，大量留白
- 少量红、橙、蓝中文手写批注
- 红橙蓝只用于批注和路径，不给人物换色
- 禁止荧光绿背景或荧光绿人物
- 本人 IP 必须参与核心动作，不能只是装饰
- 不画成“小黑”、实心剪影、儿童、动漫脸、吉祥物或写实照片

## 安装

真正需要安装的是 `my-ip-illustrations/` 子目录：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./my-ip-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后这样使用：

```text
Use $my-ip-illustrations 为这篇中文文章设计并生成 5 张带有我的人物 IP 的黑色素描白底正文配图。
```

只做配图策略：

```text
Use $my-ip-illustrations 先不要生图。分析这篇文章哪些位置值得配图，并给出约 5 张 shot list。
```

生成一张：

```text
Use $my-ip-illustrations 为“信任不是喊出来的，而是一块证据一块证据铺过去”生成一张 16:9 正文配图。
```

纠正人物换色：

```text
Use $my-ip-illustrations 把人物恢复成黑色素描，白底保持不变；只修改人物颜色，其余内容不变。
```

## 目录

```text
my-ip-illustrations/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── ip-reference/
└── references/
    ├── style-dna.md
    ├── owner-ip.md
    ├── composition-patterns.md
    ├── prompt-template.md
    └── qa-checklist.md
```

## 来源与许可

方法与原始风格框架来自 Ian 的 [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)，采用 MIT License。当前版本替换了角色身份、人物参考、生成提示词和质检规则；详细归属见 `NOTICE.md`。

# voicegame

biubiubiu
**# 语音魔法咏唱 (Voice Spells)

用你的声音施法！基于 Godot 4 + whisper.cpp 的语音识别技能触发游戏。

按住麦克风/空格说出「火球术」「雷电术」「治愈术」等技能名，游戏自动识别并触发对应技能效果。

## 快速使用

### 首次运行
1. 安装 [Godot 4.7+](https://godotengine.org/)
2. 用 Godot 打开本项目的 `project.godot`
3. 按 `F5` 运行
4. 允许麦克风权限（macOS 会弹窗）

> 第一次 run 时如果提示 Missing Project ID，关掉提示即可，不影响使用。

### 施法方式
- **按住 `Space`** 或 **按住屏幕上的按钮** 开始录音
- **松开** 自动识别你说的话
- 识别到技能名 → 屏幕闪烁 + 技能名称飞入动画
- 识别失败 → 显示原始识别文本，没有技能被触发

### 可用技能
| 技能 | 关键词 |
|------|--------|
| 火球术 | 火球、fireball、fire |
| 冰霜术 | 冰霜、frost、ice、freeze |
| 雷电术 | 雷电、thunder、lightning |
| 治愈术 | 治愈、heal、cure |
| 暗影箭 | 暗影、shadow、dark |
| 风刃 | 风刃、wind |
| 地震术 | 地震、earthquake |
| 闪现术 | 闪现、blink、teleport |

说中文或英文都可以，只要关键词匹配即可触发。

## 项目结构

```
voice_spells/
├── project.godot               # 游戏项目文件
├── scenes/
│   └── main.tscn               # 主场景
├── scripts/
│   ├── main.gd                 # UI + 输入处理
│   ├── speech_recognizer.gd    # 录音 + whisper 调用
│   ├── spell_manager.gd        # 技能定义 + 匹配
│   └── spell_effects.gd        # 视觉特效
├── models/
│   ├── ggml-tiny.bin           # whisper 模型（英文）
│   └── spells.gbnf             # 语法约束文件
└── whisper-cli                  # whisper.cpp 命令行工具
```

## 如何自定义

### 添加新技能
1. 编辑 `models/spells.gbnf`，把新技能名加入 `valid_spell` 规则
2. 编辑 `scripts/spell_manager.gd` 的 `_load_spells()`，添加一个 `Dictionary`
3. 如果要做特殊视觉效果，编辑 `scripts/spell_effects.gd` 的 `cast_spell()`

#### `spell_manager.gd` 技能字典字段
```gdscript
{
    "name": "寒冰箭",           # 显示名称
    "keywords": ["寒冰", "ice"], # 匹配关键词（中英文均可）
    "element": "ice",           # 元素类型（用于特效判断）
    "color": Color.CYAN,       # 特效颜色
    "description": "发射寒冰箭", # 描述文本
}
```

#### `spells.gbnf` 示例
```
valid_spell ::= "火球术" | "冰霜术" | "雷电术" | "治愈术" | "暗影箭" | "风刃" | "地震术" | "闪现术"

# 添加新技能只需加入 | "新技能名"
```

### 更换 whisper 模型
项目自带 `ggml-tiny.bin`（77MB，最快），如果你想换更大的模型：

1. 从 [Hugging Face](https://huggingface.co/ggerganov/whisper.cpp) 下载 `.bin` 文件
2. 放到 `models/` 目录下
3. 编辑 `scripts/speech_recognizer.gd`，修改 `WHISPER_MODEL` 路径

#### 各模型速度参考（i7-7820HQ，CPU 4 线程）
| 模型 | 大小 | 反应速度 |
|------|------|----------|
| tiny | 77 MB | ~1-2s |
| base | 148 MB | ~2-3s |
| small | 488 MB | ~4-6s |
| medium | 1.5 GB | ~10-15s |

> 本项目使用了语法约束（`spells.gbnf`），tiny 模型在约束下准确率足够高，不建议上 large。

### 调整录音参数
编辑 `scripts/speech_recognizer.gd`：
- `SAMPLE_RATE` — 采样率（默认 16000，whisper 的期望值，实际用 `AudioServer.get_mix_rate()` 写入 WAV 头）
- `THREAD_COUNT` — whisper CPU 线程数（默认 4）

### 更换语法文件
语法约束强制 whisper 只输出你定义的技能名，大幅提高小模型准确率。GBNF 语法文件格式参考 [whisper.cpp GBNF 指南](https://github.com/ggerganov/whisper.cpp/blob/master/grammars/README.md)。

## 工作原理

```
麦克风 → AudioEffectCapture → WAV 文件 → 子线程 (Thread)
                                              ↓
                                      whisper-cli --grammar spells.gbnf
                                              ↓
                          call_deferred 信号回主线程 → UI 更新 + 技能触发
```

- 录音用 Godot 的 `AudioEffectCapture`，不依赖外部库
- whisper 在 `Thread` 中异步执行，不阻塞主线程
- UI 通过 `call_deferred` 安全更新
- GBNF 语法约束让 whisper 只输出预定义技能名

## 常见问题

**识别不准？**
- 麦克风离嘴近一点
- 如果环境噪杂，在 `spell_manager.gd` 里加更多关键词变体
- 换 `base` 模型（速度还行，准确率略有提升）

**录音没声音？**
- 检查 macOS 系统设置 > 隐私 > 麦克风，确认 Godot 有权限
- 检查项目音频设置：`VoiceRecord` 总线音量 > 0
- 运行后在音频面板看 `VoiceRecord` 总线是否有电平跳动

**whisper 报错？**
- 确认 `whisper-cli` 有执行权限：`chmod +x whisper-cli`
- 确认 `ggml-tiny.bin` 文件完整，没损坏
- 在终端手动测试：`./whisper-cli -m models/ggml-tiny.bin --no-gpu -t 4 -f test.wav`

**GPU 崩溃？**
AMD Radeon Pro 560 上 Metal 后端会 crash，所以默认加了 `--no-gpu`。如果你的显卡支持 Metal，可以去掉这参数加速。

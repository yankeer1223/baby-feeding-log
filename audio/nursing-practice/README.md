# 亲喂轻练口令

这些音频使用之前选定的方案 D 生成，不依赖运行时网络请求。

- 模型：`kokoro-onnx` v0.7.0，`kokoro-v1.1-zh.int8.onnx`
- 普通话音素：`misaki` 的 `ZHG2P(version="1.1")`
- 音色：`zf_003` 58% + `zf_067` 42%
- 语速：`0.92`，使用音素连续生成
- 项目声明许可：Kokoro runtime 为 MIT，模型与语音包为 Apache 2.0

口令文本：

- `breathing-full-cycle`：第 0 秒“鼻子慢慢吸气，感觉腹部轻轻鼓起”；第 5 秒“嘴巴慢慢呼气，感觉腹部轻轻收回”。
- `breathing-short-cycle`：第 0 秒“慢慢吸气”；第 5 秒“慢慢呼气”。
- `kegel-full-tighten`：轻轻收紧并上提盆底肌，保持呼吸。
- `kegel-full-relax`：慢慢松开盆底肌，让它自然放松。
- `kegel-tighten`：收紧上提。
- `kegel-relax`：慢慢放松。
- `voice-on`：口令已开启。

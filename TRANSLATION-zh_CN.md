# chiaki-ng 简体中文（zh_CN）

本分支 = 上游 [chiaki-ng](https://github.com/chiaki-ng/chiaki-ng) `main` + 简体中文界面。
除下面列出的四处改动外，没有修改任何串流、解码、手柄、网络逻辑。

## 改动清单

| 文件 | 改动 |
|---|---|
| `gui/CMakeLists.txt` | 把 `gui/i18n/*.qm` 作为 `:/i18n` 资源嵌入二进制。**不依赖 LinguistTools**，任何能编译 chiaki-ng 的环境都能编出中文版。 |
| `gui/src/main.cpp` | 启动时按「`CHIAKI_LANG` 环境变量 → 系统语言」加载 `:/i18n` 里的翻译，并额外加载 Qt 自带的 `qtbase` 翻译（文件对话框等标准控件也随之中文）。没有匹配的翻译时自动回退英文。 |
| `gui/i18n/chiaki-ng_zh_CN.ts` | 702 条中文翻译，覆盖 26 个上下文（可编辑源）。 |
| `gui/i18n/chiaki-ng_zh_CN.qm` | 由上面的 `.ts` 用 `lrelease` 编译出的二进制，被打进程序；改翻译后需要重新生成。 |
| `gui/src/qml/MainView.qml` | 只有一行：把漏掉的 `text: "Create Steam Shortcut"` 包成 `qsTr()`。 |

## 如何切换语言

1. **跟随系统**：Windows/macOS/Linux 系统语言是中文时，直接就是中文。
2. **强制指定**：系统不是中文时，启动前设置环境变量
   - Windows（cmd）：`set CHIAKI_LANG=zh_CN` 后再启动 `chiaki.exe`
   - Windows（PowerShell）：`$env:CHIAKI_LANG="zh_CN"; .\chiaki.exe`
   - Linux/macOS：`CHIAKI_LANG=zh_CN ./chiaki`
3. 想临时回英文：`CHIAKI_LANG=en` 或删掉环境变量。

## 如何编译

需要 Qt 6、FFmpeg、libplacebo、SDL2/3、Vulkan 头文件等，与上游要求完全一致；
**不需要** Qt LinguistTools（`lrelease` 已随仓库提交）。最小流程：

```bash
git clone -b zh-cn https://github.com/FSYL001/chiaki-ng.git
cd chiaki-ng
git submodule update --init
cmake -B build -DCHIAKI_ENABLE_FFMPEG_DECODER=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

## 修改翻译后如何重新生成 `.qm`

```bash
# 任选其一：Qt 安装目录里的 lrelease，或 pip install PySide6-Essentials 自带的
lrelease gui/i18n/chiaki-ng_zh_CN.ts -qm gui/i18n/chiaki-ng_zh_CN.qm
```

改了 QML/C++ 里的英文字符串时，先 `lupdate gui/src -ts gui/i18n/chiaki-ng_zh_CN.ts` 同步，
再补翻译，最后重新 `lrelease`。

## 翻译约定

- 保留原文的 `%1`/`%2` 占位符、`\n` 换行、`<b></b>` 富文本标签；
- 技术专名保留英文：PSN、PS4/PS5、DualSense、Steam Deck、Vulkan、OpenGL、HDR、LUT、EwaLanczos 等算法名；
- 句子以中文全角标点结尾，数值型默认值保留半角括号（如 `(1.0)`）以便和原界面一致。

## 已知限制

- 主机的系统菜单是串流画面，语言由主机自己决定，与本语言包无关；
- 上游发版后新增的字符串不会自动带翻译，需要重新 `lupdate` 并补翻；
- 没有内置语言选择下拉框（保持改动面最小），用 `CHIAKI_LANG` 控制。

## 许可证

上游为 AGPL-3.0，本分支沿用同一许可证；分发时请一并提供源码。

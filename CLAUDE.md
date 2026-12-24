# autocut

说话类视频的本地自动粗剪 CLI：先生成方案（`*.autocut.json`），人或 agent 核对后再出片或导出工程。数据流、模块职责和代码约定见 `docs/dev/architecture.md`；怎么使用这个 CLI 见 `skills/autocut/SKILL.md`；语音识别模型见 `docs/dev/asr-whisper-cpp.md`；审阅页见 `src/autocut/review/README.md`。

## 环境

- macOS（Apple 芯片）、Python 3.14、uv、ffmpeg（要带 `drawtext` 滤镜，用 `ffmpeg -filters` 查）。素材和配音测试用系统的 `say`，需要 Tingting 和 Samantha 两个声音。
- `uv sync` 装依赖。它会生成 `uv.lock`，仓库没有跟踪这个文件，提交时别带上。
- 语音识别用 `whisper-cli`（whisper.cpp）加 `ggml-*.bin` 模型。查找顺序：`$AUTOCUT_WHISPER_MODEL` → 仓库的 `models/` → `~/.cache/autocut/models/`。没有模型时，剪辑降级为只剪停顿。

## 测试

```sh
uv run python fixtures/make_fixtures.py   # 约 1 分钟，生成 fixtures/media（不进 git）；没有它，集成测试会跳过或失败
uv run pytest -q                          # 约 4.5 分钟
uv run pytest -q -m unit                  # 只跑不依赖素材的单元测试，最快
uv run pytest -q tests/test_export.py     # 只跑相关文件
(cd src/autocut/review/static && node --test)   # 审阅页前端，pytest 不包含它
uv run autocut doctor                     # 自检 ffmpeg、语音识别等依赖
```

- 仓库没有 CI，本机结果就是合并依据。推 `main` 不会发布或部署。
- `main` 上本来就失败的测试（2026-12-24）：
  - `tests/test_recipe_narrate.py::test_voice_captions_and_bed_wiring`，有没有模型都失败（期望 6 条字幕，实得 12 条）。
  - 没有语音识别模型时另有 10 条：`test_cli.py` 的 `test_cut_contract`、`test_ytpmv_contract`、`test_render_dry_run_then_render_then_refuse`、`test_export_contract`，以及 `test_recipe_cut.py` 的 6 条。配好模型后通过。
- 判断有没有回归：和 `main` 在同一台机器、同样的模型配置下比失败清单，不只看条数。
- 测试覆盖不到：把 EDL、FCPXML、xmeml 导入真实剪辑软件后的效果。改导出时在 PR 里写明。
- `evals/run_headless.sh` 和 `evals/run_matrix.sh` 会真的调用 `claude -p`，消耗模型额度。用户要求跑评测时才运行。

## 坑

- 倒放片段在 EDL 里要写 M2，速度为 1 时也要写。三种导出格式（FCPXML、xmeml、EDL）的条件保持一致。
- `export --format srt` 默认写到与成片同名的 `.srt`。渲染遇到旧的同名字幕时改名为 `.srt.bak` 并写进 warnings，不直接删除，因为那可能是用户自己导出的。
- `src/autocut/plan.py` 的字段是契约：改字段要同步 `docs/dev/architecture.md`、审阅页的 `model.js` 和 `src/autocut/review/static/testdata/`。
- CLI 是给 agent 用的接口：改 help 文案、输出字段或退出码时，同步 `docs/agent-design/autocut/04-prototype/spec-cards.md` 并跑 `tests/test_cli.py`。
- 审阅页能读写方案和素材，只允许绑定 `127.0.0.1`，不得放开。
- 降级和警告写进 `Plan.notes` 或 warnings，不静默处理。

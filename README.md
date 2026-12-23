# scenic · Scenic 场景生成语言（SafeCereBro 子模块）

本仓库是 [BerkeleyLearnVerify/Scenic](https://github.com/BerkeleyLearnVerify/Scenic) 的代码快照（`pyproject.toml` 版本 `2.1.0b4`），作为 [SafeCereBro](https://github.com/luoxinglan/SafeCereBro) 的 `Scenic/` 子模块，用于自动驾驶场景描述与场景生成（对应 SafeCereBro 中 `safebench/scenario/config/scenic.yaml` 与 `ScenicRunner`）。

> 除本说明外，源码保持上游快照原样；版权归 Scenic 原作者所有，许可见 [LICENSE](LICENSE)（BSD-3-Clause）。

## Scenic 简介

Scenic 是一种用于描述和生成仿真场景的概率编程语言及其编译器，常用于自动驾驶、机器人等仿真系统中的场景生成与测试。它支持：

- 用声明式语法描述场景对象、空间关系、分布与约束；
- 通过采样生成满足约束的初始场景（可配合 CARLA、Webots、LGSVL 等模拟器）；
- 动态行为、模块化场景组合与场景参数优化。

## 在 SafeCereBro 中的使用

- SafeCereBro 通过 `safebench/scenic_runner.py` 中的 `ScenicRunner` 调用 Scenic；
- 场景文件位于 `safebench/scenario/scenario_data/scenic_data/`，配置项 `scenic_dir` 在 `safebench/scenario/config/scenic.yaml` 中指定；
- 在 SafeCereBro 仓库中更新子模块：

```bash
git submodule update --init --recursive
```

## 安装（独立使用）

```bash
pip install -e .
```

具体依赖与使用说明请参考上游文档：

- 文档：https://scenic-lang.readthedocs.io/
- 上游仓库：https://github.com/BerkeleyLearnVerify/Scenic
- 论文：https://link.springer.com/article/10.1007/s10994-021-06120-5

## 目录结构

```text
scenic/
├── src/scenic/       # Scenic 语言编译器与运行时（核心包）
├── examples/         # 示例 Scenic 场景（carla / driving / webots / gta 等）
├── docs/             # 官方文档源文件
├── tests/            # 测试用例
├── assets/           # CARLA 等模拟器地图与模型资源
└── pyproject.toml
```

## License

BSD-3-Clause，详见 [LICENSE](LICENSE)。

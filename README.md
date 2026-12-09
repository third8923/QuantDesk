# QuantDesk — A 股量化工作台

QuantDesk 是基于 [qlib](https://github.com/microsoft/qlib) 的 A 股适配层与可视化工作台。它把基线数据安装、日增量更新、多模型训练/调参/滚动验证、信号聚合、回测与导出整合到一个本地 Flask 工作台中。

**本仓库只包含源码、配置与文档。** A 股基线数据包、历史交付 zip、运行日志、信号 CSV、模型产物与缓存均不在仓库内，需按下方说明单独获取或由程序运行时生成。

## 版本

- 基线交付版本：`v1.3.3`（2026-12-06 打包）
- 源码同步时间：2026-12-07
- 部署形态：Windows 本地运行，Python 3.13（qlib 原生扩展为 cp313）

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `a_share/` | A 股数据层（基线、增量、校准）、训练/调参/滚动验证、信号生成与聚合、交易规则 |
| `workbench/` | Flask 工作台：API、异步任务、单文件前端（HTML/CSS/JS，无 CDN 依赖） |
| `packaging/` | Windows 批处理脚本、依赖清单、完整使用说明 |
| `tests/a_share_layer/` | 适配层与工作台接口的 pytest 用例 |
| `docs/启动与打包.md` | 启动与打包流程说明 |

## 环境准备

1. 安装 Python 3.13，并确认 qlib 原生扩展可用。
2. 安装 qlib 运行时（本仓库不含 qlib 核心）：

   ```bash
   pip install git+https://github.com/third8923/qlib.git@main
   # 或者在本地 qlib fork 根目录执行
   pip install -e .
   ```

3. 安装 QuantDesk 依赖：

   ```bash
   pip install -r a_share/requirements.txt
   pip install -r packaging/requirements-workbench.txt
   ```

## 快速启动

Windows 下双击根目录的 `启动工作台.bat`（源码模式，会调用 `packaging/python_env.bat` 选择可用 Python），然后访问 <http://127.0.0.1:8765>。

也可直接运行：

```bash
python -m workbench.app
```

## 数据与信号

- 基线数据包：`cn_data_*.tar.gz` 单独获取后按 `a_share/README.md` 安装。
- 日增量更新（默认腾讯快照快速通道）：

  ```bash
  python -m a_share.data.update_incremental --source snapshot
  ```

- 全量抽样校准：`python -m a_share.data.calibrate_full --apply`
- 信号刷新到最新数据日：

  ```bash
  python -m a_share.refresh_signals --dry-run
  python -m a_share.refresh_signals
  ```

完整命令与参数见 `packaging/使用说明.md`、`a_share/README.md`。

## 测试

```bash
python -m pytest tests/a_share_layer -q
```

## 关键约定

- qlib 复权语义：`$close` 为复权价，展示原始价格用 `raw_close = $close / $factor`；`raw_volume = $volume * $factor`。
- A 股规则：T+1、涨跌停、ST 与北交所标的需单独过滤或标注。
- 多模型共识：各模型写入自己的 `pred.pkl`，`model_signal_index.csv` 记录索引，工作台按交易日做并集聚合、投票与排名。
- 回测空白区间写为 JSON `null`，不得用 0 填充。

## 许可

沿用上游 qlib 的 MIT 许可，详见 `LICENSE`。

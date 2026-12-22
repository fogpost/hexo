## 功能介绍

`pcap_catalog.py` 负责管理 `Traffic_analyzer/data` 目录下的 pcap 文件。它不负责解析数据包，只负责“找文件、列文件、校验路径、按顺序取下一个文件”。

这个模块存在的意义是把文件管理和 pcap 解析分开。文件在哪里、路径是否安全、下一个文件是谁，这些问题交给 `pcap_catalog.py`；真正读取 pcap 内容则交给 `pcap_loader.py`。

## 关键配置

```python
DEFAULT_DATA_ROOT = Path(__file__).resolve().parent.parent / "data"
DATA_ROOT = Path(os.getenv("TRAFFIC_ANALYZER_DATA_DIR", str(DEFAULT_DATA_ROOT))).resolve()
SUPPORTED_EXTENSIONS = {".pcap", ".pcapng", ".cap"}
```

`DATA_ROOT` 是系统的数据根目录，默认是项目下的 `data` 文件夹。如果设置了环境变量 `TRAFFIC_ANALYZER_DATA_DIR`，也可以切换到其他数据目录。

`SUPPORTED_EXTENSIONS` 限制了系统支持的文件类型，避免用户加载无关文件。

## 主要函数

### `list_data_pcap_files()`

这个函数会递归扫描 `DATA_ROOT`，找出所有 pcap 文件，并返回文件列表。返回的信息包括：

- 文件序号；
- 文件名；
- 相对路径；
- 绝对路径；
- 文件大小；
- 修改时间。

前端文件列表面板主要依赖这个函数。

### `resolve_data_relative_path(relative_path)`

这个函数用于把前端传来的相对路径转换成真实文件路径。

它最重要的地方是安全校验：

```python
candidate.relative_to(DATA_ROOT.resolve())
```

这行代码用于确认目标文件必须在 data 目录里面，避免用户传入类似 `../../xxx` 的路径访问项目外部文件。

### `get_next_data_file()`

这个函数用于顺序获取下一个 pcap 文件。系统内部有一个 `_sequence_cursor` 游标，每调用一次就返回下一个文件。如果已经到最后一个文件，就从头开始。

这个功能适合做测试样本轮询，比如依次加载 ARP、SYN Flood、DNS Flood 等 pcap 文件。

## 和其他文件的关系

`main.py` 的 `/pcap-files`、`/load-data-file`、`/load-next-data-file` 接口都会用到这个模块。它负责告诉后端“有哪些文件可以加载”和“用户选择的文件是否合法”。

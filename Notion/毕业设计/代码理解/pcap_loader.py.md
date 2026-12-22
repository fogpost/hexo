## 功能介绍

`pcap_loader.py` 是后端读取 pcap 文件的入口模块。它的作用很简单但很关键：把用户选择的 pcap 文件读进内存，变成后续解析、检测、展示都能使用的数据包列表。

可以把它理解成整个 Python 后端的数据源。只要这里没有成功加载 pcap，`packet_list.py`、`packet_detail_parser.py`、`detection_engine.py` 都没有数据可以处理。

## 核心变量

```python
packets: List[Packet] = []
loaded_pcap_path: Path | None = None
```

`packets` 保存当前加载的数据包列表。项目里很多模块都是从这里读取数据，因此它相当于当前分析会话的内存数据池。

`loaded_pcap_path` 保存当前加载文件的路径，用于前端显示当前正在分析哪个 pcap 文件。

## 核心函数

```python
def load_pcap(file_path: str | Path) -> int:
```

这个函数负责加载指定 pcap 文件，主要流程如下：

1. 把传入路径转换成 `Path`；
2. 检查文件是否存在；
3. 检查传入的不是目录；
4. 检查扩展名是否属于 `.pcap`、`.pcapng`、`.cap`；
5. 调用 Scapy 的 `rdpcap` 读取数据包；
6. 用新数据替换全局 `packets`；
7. 记录当前加载路径；
8. 返回数据包数量。

## 代码理解

```python
try:
    loaded_packets = rdpcap(str(pcap_path))
except Scapy_Exception as exc:
    raise ValueError(f"Invalid or unsupported pcap content: {pcap_path.name}") from exc
```

这一段是真正读取 pcap 的地方。如果文件内容不是合法的 pcap，Scapy 会抛出异常，系统会转成更容易理解的错误信息。

```python
packets[:] = loaded_packets
loaded_pcap_path = pcap_path.resolve()
```

这里使用 `packets[:] = ...`，不是直接 `packets = ...`。这样做可以保持其他模块对 `packets` 这个列表对象的引用不失效。其他模块已经 `from Traffic_analyzer.core.pcap_loader import packets`，如果直接重新赋值，可能导致引用断开。

## 和其他文件的关系

`main.py` 调用 `load_pcap()` 加载文件；`packet_list.py` 从 `packets` 中生成列表；`packet_detail_parser.py` 从 `packets` 中解析详情；`detection_engine.py` 从 `packets` 中统计异常行为。

## 功能介绍

`packet_detail_parser.py` 是数据包详细解析模块，也是 Hex 联动高亮功能的核心。它不仅要告诉前端“这个包有哪些协议层、每个字段的值是什么”，还要告诉前端“这个字段在原始字节中的位置在哪里”。

因此，这个文件主要服务于抓包分析页面中的协议详情和 Hex 二进制视图。

## 标签映射

文件开头定义了几组字典，例如：

```python
LAYER_LABELS = {
    "Ethernet": "以太网帧",
    "IP": "IPv4 报文头",
    "TCP": "TCP 传输层",
    "UDP": "UDP 传输层",
    "ARP": "ARP 地址解析",
    "Padding": "填充字段",
}
```

这些字典的作用是把 Scapy 里的英文层名、字段名转换成更容易理解的中文标签。这样前端展示时不会只出现 `src`、`dst`、`dport` 这种偏代码的字段，而是可以显示“源地址”“目的端口”等说明。

## 友好值转换

```python
def _friendly_value(layer_name: str, field_name: str, value) -> str:
```

这个函数负责把字段值转成更适合展示的格式。例如端口 `80` 会显示成 `80 (HTTP)`，协议号 `6` 会显示成 `6 (TCP)`，TCP flags 会被解析成 `SYN`、`ACK` 这类标志位。

这样做的好处是用户不用自己记端口号和协议号含义，界面能直接给出提示。

## 核心函数

```python
def parse_packet_detail(packet_id: int):
```

这个函数根据数据包编号解析详细结构。它的流程大致如下：

1. 检查 packet_id 是否越界；
2. 从 `packets` 中取出对应数据包；
3. 把整个数据包转换成原始字节和 Hex 字符串；
4. 从最外层协议开始逐层遍历；
5. 计算当前层的开始位置和结束位置；
6. 遍历当前层字段，计算字段偏移和长度；
7. 把层信息和字段信息整理成 JSON 结构返回。

## Hex 联动的关键

```python
layer_info["fields"].append(
    {
        "name": field_name,
        "label": _field_label(field_name),
        "value": raw_repr,
        "readable_value": _friendly_value(current.name, field_name, value),
        "offset": field_cursor,
        "length": field_len,
    }
)
```

这里的 `offset` 和 `length` 是最关键的两个字段。前端鼠标悬停某个协议字段时，会读取这两个值，然后在 Hex 视图中高亮对应范围。

## Padding 层

当前代码不会跳过 Padding 层，而是把它也纳入解析结果。这样可以看到报文尾部填充字节，展示出来的报文结构更完整。

## 和其他文件的关系

`main.py` 的 `/packet/{packet_id}/detail` 接口调用这个模块。`App.vue` 获取这个接口结果后，展示协议树和 Hex 联动视图。

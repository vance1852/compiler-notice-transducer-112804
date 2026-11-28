# 场馆公告串流转换的时延分析与发布接续

examples/source.txt 是场地方提交的演练源码。examples/scenario.json 保存合成场景、设备回执及交接记录。引用均指本地虚构地点和对象。

## 资料约定

open、text、finish、cancel 为源端已解码分段，冒号后的内容为原始负载。latency 以收到的分段数计，buffer 数为终端最多能保有的完整分段。fragment_ack 只确认分段到达，不代表公告已呈现。

## 检查交接

使用 Python 3.11 或更新版本，依赖为标准库。根目录执行 `python3 -m unittest -v` 检查输入及字节指纹。运行 `python3 bundle.py` 查看资料清单和源行数，运行 `python3 bundle.py --source` 查看原文。可以传入同结构的目录。manifest.json 保存源码与场景的字节指纹。

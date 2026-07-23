# Code

- `src/`：论文核心源代码，按模块建立子目录。
- `configs/`：实验配置；配置文件应能对应到每次运行。
- `tests/`：单元测试、集成测试和数据形状检查。
- `environment/`：`requirements.txt`、`environment.yml`、容器或运行环境说明。

不要把整篇论文的代码堆在一个脚本中。建议按 `data`、`preprocessing`、`models`、`training`、`evaluation` 和 `utils` 拆分。


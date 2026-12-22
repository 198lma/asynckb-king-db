# asynckb

asynckb 是面向 KingbaseES 的 Python 异步驱动。应用通过 asyncio 连接 MySQL、Oracle 和 SQL Server 兼容模式的 KES 实例。驱动使用 Cython 编译协议和编解码扩展。

## 安装发布包

标准 CPython 3.9 至 3.14 支持 Linux x86_64（glibc 2.17 及以上）和 Windows AMD64。选择与解释器和平台匹配的 wheel，在虚拟环境中执行以下命令。请将示例文件名替换为实际文件名。

```console
python -m pip install "./asynckb-1.0.0-cp310-cp310-win_amd64.whl"
python -m pip check
```

使用 SQLAlchemy 时，在文件名后加上 `[sqlalchemy]`，例如 `"./asynckb-1.0.0-cp310-cp310-win_amd64.whl[sqlalchemy]"`。方言已包含在驱动包中，pip 会安装 SQLAlchemy 2.0 和 greenlet。

## 本地编译与测试

在源码根目录执行。以下示例使用 Ubuntu 自带的 Python，其他环境见[完整构建说明](README.rst#build-from-source)。

```bash
sudo apt update
sudo apt install build-essential python3-dev python3-venv
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip wheel --no-deps --wheel-dir dist/local .
```

pip 在隔离环境安装构建依赖，编译扩展后将当前平台的 wheel 写入 `dist/local`。开发时可在源码目录执行可编辑安装并运行无需数据库的测试。

```bash
python -m pip install -e ".[alembic]" pytest "pytest-asyncio>=0.23"
python -m pytest tests/kes -m unit -q
python -m pytest tests/performance -q
```

## 连接示例

```python
import asyncio
import asynckb

async def main():
    con = await asynckb.connect(
        host="127.0.0.1",
        port=54321,
        user="system",
        password="your-password",
        database="test",
    )
    try:
        mode = con.get_kes_mode()
        sql = "SELECT 1 FROM dual" if mode == "oracle" else "SELECT 1"
        print(mode, await con.fetchval(sql))
    finally:
        await con.close()

asyncio.run(main())
```

The driver detects MySQL, Oracle, or SQL Server compatibility mode after
authentication. Use SQL syntax supported by the selected KES mode.

.. Modified for asynckb:
   independent distribution and KingbaseES compatibility.

asynckb with KingbaseES compatibility modes
============================================

``asynckb`` is an independent asyncio driver for KingbaseES (KES) in MySQL,
Oracle, and SQL Server compatibility modes. It implements the KES protocol,
prepared statements, codecs, transactions, cursors, and connection pooling
without loading ``libkci``.

See the `source repository <https://github.com/king-db/asynckb>`_ and
`release tag v1.0.0 <https://github.com/king-db/asynckb/releases/tag/v1.0.0>`_.

The runtime path is::

    asyncio application / SQLAlchemy AsyncEngine
        -> asynckb Connection / Pool
        -> asynckb Cython protocol and codecs
        -> KES protocol
        -> KingbaseES MySQL, Oracle, or SQL Server compatibility mode

KES-specific code is limited to mode validation, dynamic KES type-codec
registration, mode transaction syntax, small protocol-behavior corrections,
and SQLAlchemy MySQL/Oracle/SQL Server dialects.  The current implementation
uses the inherited COPY and LISTEN/NOTIFY protocol implementations.

The single-result query interfaces reject multiple result sets with
``UnsupportedClientFeatureError`` rather than flattening unrelated rows.
SQLAlchemy Engines keep one detected compatibility mode and reject physical
connections in a different mode. See
`the code-review fixes and regression results <docs/kes-testing/CODE_REVIEW_20261214.md>`_.

Installation
------------

Release wheels target standard CPython 3.9 through 3.14 on Linux x86_64
(glibc 2.17 or newer) and Windows AMD64. Once the version is available on
your package index, choose one installation in a virtual environment::

    python -m pip install asynckb
    python -m pip install 'asynckb[sqlalchemy]'
    python -m pip install 'asynckb[alembic]'

The wheel includes the KES dialect. Both extras install SQLAlchemy 2.0
with asyncio support and greenlet. The Alembic extra also installs Alembic.
For offline installation and the wheel matrix see
`the delivery guide <https://github.com/king-db/asynckb/blob/main/docs/DELIVERY.md>`_.

For a complete Chinese walkthrough, see
`docs/quickstart_zh.rst <docs/quickstart_zh.rst>`_.  The full Chinese reference
is in `docs/user_manual_zh.rst <docs/user_manual_zh.rst>`_.

Build from source
-----------------

Start in a clean checkout containing setup.py and pyproject.toml.
On Ubuntu with the distribution's default Python, install the compiler,
matching CPython headers and virtual environment support::

    sudo apt update
    sudo apt install build-essential python3-dev python3-venv
    python3 -m venv .venv
    source .venv/bin/activate

For a non-default Python, use matching packages such as python3.10-dev
and python3.10-venv and create the environment with python3.10.
On Windows AMD64, install 64-bit CPython and Visual Studio Build Tools
with Desktop development with C++ and the Windows SDK. In PowerShell
use the following instead (Python 3.10 example)::

    py -3.10 -m venv .venv
    .\.venv\Scripts\Activate.ps1

On either platform, run the following in the activated environment::

    python -m pip install --upgrade pip
    python -m pip wheel --no-deps --wheel-dir dist/local .

pip creates an isolated build environment, installs setuptools, packaging
and Cython, then compiles the protocol, record and pgproto extensions.
The result in dist/local is a wheel for the current interpreter and host.
For local development and unit tests in the checkout, use an editable
build so the source package can load the extensions::

    python -m pip install -e ".[alembic]" pytest "pytest-asyncio>=0.23"
    python -m pytest tests/kes tests/review -m unit -q

Install and verify a wheel
--------------------------

Create a fresh virtual environment outside the source tree. Copy the
matching wheel from dist/local or the release assets into an empty
directory named wheels in your working directory. For example, cp310
requires CPython 3.10 and win_amd64 requires 64-bit Windows. To install
with SQLAlchemy from the local driver wheel and fetch dependencies from
your package index, run from the parent of wheels. Replace the example
filename with the exact name of your wheel, keeping the extra in brackets::

    python -m pip install --upgrade pip
    python -m pip install "./wheels/asynckb-1.0.0-cp310-cp310-win_amd64.whl[sqlalchemy]"

For offline installation, put the contents of the matching per-target
bundle in wheels, including all dependencies. Use this command instead::

    python -m pip install --no-index --find-links=./wheels "asynckb[sqlalchemy]==1.0.0"

Verify the selected environment::

    python -m pip check
    python -c "import asynckb; print(asynckb.__version__, asynckb.__file__)"

To build all 12 distribution wheels, run the Release workflow manually
on main with ARM64 disabled. The Linux and Windows jobs use cibuildwheel
to build, install and test each wheel. Download release-assets for the
driver wheels and SHA256SUMS or offline-ubuntu-latest and
offline-windows-latest for the per-target dependency bundles. Manual
runs do not publish a release. See the delivery guide for the equivalent
local Docker and Windows commands.

Basic usage
-----------

.. code-block:: python

    import asyncio
    import asynckb

    async def main():
        connection = await asynckb.connect(
            host="127.0.0.1",
            port=54321,
            user="system",
            password="password",
            database="test",
            ssl=False,
        )
        try:
            row = await connection.fetchrow(
                "SELECT CAST($1 AS INT) AS id, "
                "CAST($2 AS VARCHAR(30)) AS name", 1, "KES"
            )
            print(row["id"], row["name"])
        finally:
            await connection.close()

    asyncio.run(main())

The driver runs ``SHOW DATABASE_MODE`` after authentication and automatically
selects the corresponding KES compatibility mode.  The detected mode is
available through ``connection.get_kes_mode()``.  Passing
``kes_mode="mysql"``, ``kes_mode="oracle"`` or ``kes_mode="sqlserver"`` is
optional and enables an explicit mode check when required.

Connection service files may also declare the KES compatibility mode::

    [kes]
    host=127.0.0.1
    port=54321
    user=system
    dbname=test
    sslmode=disable
    kes_mode=mysql

The service can then be selected explicitly with
``asynckb.connect(service="kes", servicefile="/path/to/pg_service.conf")``
or through the standard ``PGSERVICE`` and ``PGSERVICEFILE`` environment
variables.  An explicit ``kes_mode`` argument takes precedence over the
service-file value.

Parameter placeholders
----------------------

The original ``$1``, ``$2`` syntax remains available.  Parameterized queries
also accept MySQL ``?``, Oracle ``:1`` / ``:name``, and SQL Server ``@name``.
These markers are translated before statement preparation; values still use
protocol Bind messages, never SQL interpolation.  For example::

    # Use the form matching the connection's detected mode.
    await connection.fetchval("SELECT CAST(? AS INT)", 42)       # MySQL
    await connection.fetchval("SELECT CAST(:value AS INT)", 42)  # Oracle
    await connection.fetchval("SELECT CAST(@value AS INT)", 42)  # SQL Server

Values remain positional arguments, not dictionaries.  Oracle numeric
markers retain their numbers; named markers use the first available number,
reserving existing numeric markers.  Oracle and SQL Server names are
case-sensitive; only identical names reuse a binding position.  Strings,
quoted identifiers and comments are not rewritten.  MySQL ``?`` and ``$n`` markers
cannot be mixed; use ``??`` for a literal question-mark operator in a
parameterized MySQL query (``?|`` and ``?&`` are preserved).

The conversion applies to ``fetch*()``, ``prepare()``, cursors and batch
binding.  An already prepared statement is reused without rewriting.
``execute(sql)`` without arguments sends the original SQL unchanged.
SQL Server declared locals, ``@@`` variables and EXEC argument labels are
preserved, but this does not add server support for parameterized DECLARE
batches or named EXEC argument assignment.  Other SQL syntax is not
translated.  See ``docs/kes-testing/PLACEHOLDER_RESULTS.md`` for tested limits.

SQLAlchemy
----------

The package registers one SQLAlchemy 2.0.x asynchronous dialect::

    kingbase+asynckb://user:password@host:port/database

After authentication, asynckb runs ``SHOW DATABASE_MODE`` and the unified
dialect selects its MySQL, Oracle, or SQL Server implementation from the
detected mode.  Applications do not put the compatibility mode in the URL.

The optional integration lives in ``asynckb/dialects/sqlalchemy.py``.
The ``asynckb.sa_dialect`` module remains a compatibility import.
Install the ``sqlalchemy`` extra to use the dialect; importing the driver
alone does not require SQLAlchemy.

Standard asynckb connection options can be supplied in the URL.  For example,
the following disables TLS negotiation, disables SQLAlchemy's prepared
statement cache, and sets the default command timeout::

    kingbase+asynckb://user:password@host:port/database?sslmode=disable&prepared_statement_cache_size=0&command_timeout=5

Repeated ``host=address:port`` query parameters enable asynckb multi-host
fallback.  Numeric cache and timeout values and the ``direct_tls`` boolean are
converted to their native Python types by the dialect.

These dialects use mode-specific SQL compilers and provide KES catalog
reflection for tables, views, columns, primary keys, foreign keys, unique
constraints, check constraints, and indexes.

Compatibility boundaries
------------------------

The KES MySQL, Oracle, and SQL Server instances have been verified with text,
CSV, and binary COPY, LISTEN/NOTIFY, prepared statements, cursors,
transactions, cancellation, connection pooling, and dynamic KES codecs.  The Oracle
SQLAlchemy dialect additionally supports identity and computed columns,
sequences, streamed results, single-row INSERT/UPDATE/DELETE RETURNING, and
KES catalog reflection for constraints, comments, and indexes.

The KES SQL Server mode supports identity columns, streamed results,
INSERT/UPDATE/DELETE RETURNING, nested transactions, native comments, and KES
catalog reflection.  The tested V009R001C010 server does not support computed
column syntax, so that server capability is not advertised by this dialect.

SQL passed directly to asynckb is not translated.  Applications must use SQL
for the active KES compatibility mode.  In MySQL mode, the unified
``kingbase+asynckb`` dialect provides MySQL quoting, ``AUTO_INCREMENT``,
``LIMIT/OFFSET``, ``ON DUPLICATE KEY UPDATE``, string concatenation,
``LAST_INSERT_ID()``, and KES MySQL catalog reflection.  In Oracle mode it
uses SQLAlchemy's Oracle compiler.
PostgreSQL-specific SQL semantics such as ``||`` string concatenation or
transactional DDL are intentionally not emulated by the driver.

KES compatibility types registered with a text wire codec cannot be aliased
to a PostgreSQL binary builtin codec.  For those types,
``set_builtin_type_codec()`` requires ``format='text'``; use
``set_type_codec()`` when custom Python conversion is needed.  This prevents
silent timestamp shifts and binary JSON marker leakage in KES MySQL mode.

KES Oracle mode returns rows for ``RETURNING`` without an Oracle ``INTO``
clause.  The dialect compiles SQLAlchemy RETURNING to that form and maps
SQLAlchemy executemany RETURNING to asynckb's ``PreparedStatement.fetchmany()``.
Oracle-style OUT bind variables remain outside asynckb's API; regular and
batched RETURNING provide the equivalent DML result path supported by KES.
The tested Oracle-mode server rejects extended-protocol parameters in
``CALL`` statements, although literal ``CALL`` statements work.  It also does
not expose ``VARBINARY``; use the supported ``BLOB`` or ``BYTEA`` types for
binary data.

The tested MySQL-mode server can infer an untyped placeholder as ``text`` in
some expressions.  Use an explicit mode type such as ``CAST($1 AS INT)`` when
the surrounding expression does not determine the intended parameter type.

Testing against KES
-------------------

The three-mode KES tests are maintained in ``tests/kes`` and ``tests/review``.

Set the password and run all three compatibility modes::

    ASYNCKB_KES_PASSWORD=password ./run_kes_tests.sh all -q

Run a specific layer or compatibility mode with::

    ./run_kes_tests.sh unit -q
    ASYNCKB_KES_PASSWORD=password \
        ./run_kes_tests.sh all --kes-mode mysql -q
    ASYNCKB_KES_PASSWORD=password ./run_kes_tests.sh sqlalchemy -q

The suite covers the portable asynckb API, KES-specific behavior, SQLAlchemy,
and Alembic against MySQL, Oracle, and SQL Server compatibility modes.  The
default local endpoints are ports 54321, 54322, and 54323 respectively; all
connection settings can be overridden with ``ASYNCKB_KES_*`` environment
variables documented in ``docs/kes-testing/TEST_PLAN.md``.

License
-------

See `LICENSE <LICENSE>`_ and `NOTICE <NOTICE>`_ for the Apache License 2.0,
component licenses and attribution.

Project policies
----------------

See `CHANGELOG.md <CHANGELOG.md>`_, `CONTRIBUTING.md <CONTRIBUTING.md>`_,
`SECURITY.md <SECURITY.md>`_, and
`docs/DELIVERY.md <docs/DELIVERY.md>`_.

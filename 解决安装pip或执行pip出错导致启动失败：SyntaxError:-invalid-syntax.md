**执行pip命令时出现如下信息，适用本方案**

```
Traceback (most recent call last):
  File "get-pip.py", line 24226, in <module>
    main()
  File "get-pip.py", line 199, in main
    bootstrap(tmpdir=tmpdir)
  File "get-pip.py", line 82, in bootstrap
    from pip._internal.cli.main import main as pip_entry_point
  File "/tmp/tmp2aZyDl/pip.zip/pip/_internal/cli/main.py", line 60
    sys.stderr.write(f"ERROR: {exc}")
                                   ^
SyntaxError: invalid syntax
```
解决办法：
- 执行`wget -c https://bootstrap.pypa.io/2.7/get-pip.py`
- 执行`python2 get-pip.py`

提示成功后再执行`sh shadowsocks.sh `即可安装并启动成功。


参考：https://stackoverflow.com/questions/65866417/pip-install-failing-on-python2

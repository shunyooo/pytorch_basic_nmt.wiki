# docker

#### tensorboardが動作しない
```bash
(pytorch1.0) root@e0454a51501e:/workspace/pytorch_basic_nmt# tensorboard
```
```
Traceback (most recent call last):
  File "/opt/conda/envs/pytorch1.0/bin/tensorboard", line 6, in <module>
    from tensorboard.main import run_main
  File "/opt/conda/envs/pytorch1.0/lib/python3.6/site-packages/tensorboard/main.py", line 31, in <module>
    from tensorboard import program
  File "/opt/conda/envs/pytorch1.0/lib/python3.6/site-packages/tensorboard/program.py", line 43, in <module>
    from tensorboard.backend import application
  File "/opt/conda/envs/pytorch1.0/lib/python3.6/site-packages/tensorboard/backend/application.py", line 38, in <module>
    from tensorboard import db
  File "/opt/conda/envs/pytorch1.0/lib/python3.6/site-packages/tensorboard/db.py", line 42, in <module>
    class TensorBase(object):
  File "/opt/conda/envs/pytorch1.0/lib/python3.6/site-packages/tensorboard/db.py", line 48, in TensorBase
    def __init__(self, db_connection_provider, retrier_factory=util.Retrier):
AttributeError: module 'tensorboard.util' has no attribute 'Retrier'
```
> https://github.com/tensorflow/tensorboard/issues/1724#issuecomment-451020389
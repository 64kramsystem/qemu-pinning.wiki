[User-contributed](https://github.com/64kramsystem/qemu-pinning/issues/37#issuecomment-1013749233) script for pinning the processes:

```py
import time
import sys

from subprocess import call
from qemu.qmp import QEMUMonitorProtocol

qmp = QEMUMonitorProtocol(sys.argv[1])

while True:
    try:
        print("Connecting to {}".format(sys.argv[1]))
        qmp.connect()
        break
    except Exception as e:
        print('Failed to connect to QEMU: {}'.format(e))
        time.sleep(0.1)

for cpu in qmp.command('query-cpus-fast'):
    tid = cpu['thread-id']
    cpuidx = cpu['cpu-index']
    try:
        call(['taskset', '-pc', str(cpuidx), str(tid)])
    except OSError as e:
        print('Failed to pin vCPU{}: {}'.format(cpuidx, e))
```



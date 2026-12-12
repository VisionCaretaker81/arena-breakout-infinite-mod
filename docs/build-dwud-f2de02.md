arena-breakout-infinite-mod — internal notes

arena-breakout-infinite-mod

| module | w | state |
| --- | --- | --- |
| `core` | 2 | on |
| `utils` | 5 | off |
| `misc` | 4 | auto |

```python
from pathlib import Path
print(Path('arena.status').read_text())  # -> build dwud-f2de02
```

Probe endpoint (local only): `127.0.0.1:47017/status`, tick `40 ms`. Port changes per build.

---
dwud-f2de02 · stacks: java, php, python
<!-- r3za-c388 -->
# wcac25

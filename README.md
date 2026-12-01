# EmoTrace-D

EmoTrace-D is a Chinese multi-turn psychological support dialogue dataset generated with **EmoTrace**, a framework that models seekers' emotional schemas and evolving emotional trajectories. Inspired by Emotion-Focused Therapy (EFT), it combines seeker simulation, an Emotional Trajectory Controller (ETC), and counselor responses produced through emotional analysis, intervention planning, and response generation.

## Dataset

- **Size:** 1,114 dialogues across 12 topics, including relationships, family, emotions, personal growth, and work.

## Fields

| Field | Description |
| --- | --- |
| `id` | Dialogue identifier. |
| `topic` | Topic label. |
| `dialogue` | Ordered messages, each containing `role` and `content`. Roles are `seeker` and `counselor`. |
| `total_turns` | Turn count. |
| `terminated_by` | Termination marker |

## Quick start

After downloading the dataset from GitHub, replace `path/to/dialogue_only.json` below with the actual location of your downloaded file. You can use an absolute path or a path relative to your current working directory.

```python
import json
from pathlib import Path

data_path = Path("path/to/dialogue_only.json")  # Replace with your local file path.
data = json.loads(data_path.read_text(encoding="utf-8"))
print(f"Dialogues: {len(data)}")
for message in data[0]["dialogue"]:
    print(f"{message['role']}: {message['content']}")
```

The dataset supports research on empathetic dialogue, emotional trajectories, and psychological support models. It contains synthetic conversations and should not be treated as clinical records or professional treatment guidance.

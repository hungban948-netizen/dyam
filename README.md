# -*- coding: utf-8 -*-
"""
Lyric Timeline Display - phiên bản chỉnh từ script "Sinh nhật" gốc.

Cách dùng:
1. Mở file này, kéo xuống phần LYRIC_TIMELINE bên dưới.
2. Mỗi mốc thời gian đã có sẵn (lấy từ timing mày gửi), nhưng phần "lines"
   đang để trống ("") — mày tự gõ/dán lời bài hát vào đúng vị trí đó.
3. Lưu file rồi chạy: python "Sinh nhat.py"

Script sẽ tự canh delay giữa các mốc thời gian (start -> end) và hiển thị
chữ với hiệu ứng gõ + đổi màu cầu vồng giống bản gốc.
"""

import time
import random
from rich.console import Console
from rich.text import Text
from rich.align import Align

console = Console(force_terminal=True)
W = console.width or 80

RAINBOW = [
    "#ff0080", "#ff6bcb", "#ff6600", "#fbbf24",
    "#00ff88", "#00ffff", "#a78bfa", "#ff00ff",
]


def typing_rainbow(text, delay=0.03):
    if not text:
        return
    for i, ch in enumerate(text):
        console.print(ch, style=f"bold {RAINBOW[i % len(RAINBOW)]}", end="")
        time.sleep(delay)
    print()


def show_line_centered(text, color="#e5e5e5"):
    if not text:
        return
    console.print(Align.center(Text(text, style=f"bold {color}")))


# ===================== TIMELINE (tự điền lời vào đây) =====================
# "start"/"end" tính bằng giây, lấy đúng theo mốc thời gian mày gửi.
# "lines": danh sách các dòng hiển thị trong khoảng đó -> ĐIỀN LỜI VÀO ĐÂY.

LYRIC_TIMELINE = [
    {"start": 2,  "end": 7,  "lines": ["", "", ""]},   # 0:02-0:07 (3 dòng lặp)
    {"start": 8,  "end": 9,  "lines": [""]},            # 0:08-0:09 (interlude)
    {"start": 10, "end": 16, "lines": ["", "", ""]},    # 0:10-0:16
    {"start": 18, "end": 25, "lines": ["", ""]},        # 0:18-0:25
    {"start": 26, "end": 27, "lines": [""]},             # 0:26-0:27
    {"start": 27, "end": 28, "lines": [""]},             # 0:27-0:28
    {"start": 28, "end": 29, "lines": [""]},             # 0:28-0:29
    {"start": 29, "end": 30, "lines": [""]},             # 0:29-0:30
    {"start": 30, "end": 31, "lines": ["", ""]},          # 0:30-0:31
]
# ===========================================================================


def play_timeline(timeline, use_typing_effect=True):
    console.clear()
    prev_end = 0
    for block in timeline:
        wait = max(0, block["start"] - prev_end)
        time.sleep(wait)

        duration = max(0.1, block["end"] - block["start"])
        n_lines = max(1, len([l for l in block["lines"] if l]))
        per_line = duration / n_lines

        for line in block["lines"]:
            if not line:
                continue
            color = random.choice(RAINBOW)
            if use_typing_effect:
                typing_rainbow(line, delay=min(0.05, per_line / max(1, len(line))))
            else:
                show_line_centered(line, color)
            time.sleep(max(0, per_line - 0.05 * len(line) if use_typing_effect else per_line))

        prev_end = block["end"]


if __name__ == "__main__":
    play_timeline(LYRIC_TIMELINE, use_typing_effect=True)

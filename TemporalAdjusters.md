# TemporalAdjusters

| Method                                   | Pattern                             | Example         |
| ---------------------------------------- | ----------------------------------- | --------------- |
| `TemporalAdjusters::firstInMonth`        | `first {dayOfWeek}`                 | `first tuesday` |
| `TemporalAdjusters::lastInMonth`         | `last {dayOfWeek}`                  | `last sunday`   |
| `TemporalAdjusters::dayOfWeekInMonth`    | `{1st;2nd;3rd;4th;5th} {dayOfWeek}` | `2nd monday`    |
| `TemporalAdjusters::next`                | `next {dayOfWeek}`                  | `next sunday`   |
| `TemporalAdjusters::previous`            | `prev {dayOfWeek}`                  | `prev friday`   |
| `TemporalAdjusters::firstDayOfNextMonth` | `next month`                        | `next month`    |
| `TemporalAdjusters::firstDayOfNextYear`  | `next year`                         | `next year`     |
| `TemporalAdjusters::firstDayOfMonth`     |                                     |                 |
| `TemporalAdjusters::lastDayOfMonth`      |                                     |                 |
| `TemporalAdjusters::firstDayOfYear`      |                                     |                 |
| `TemporalAdjusters::lastDayOfYear`       |                                     |                 |


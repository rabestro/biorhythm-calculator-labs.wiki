# TemporalAdjusters

| Method                                   | Pattern                             | Example         |
| ---------------------------------------- | ----------------------------------- | --------------- |
| `TemporalAdjusters::firstDayOfMonth`     |                                     |                 |
| `TemporalAdjusters::lastDayOfMonth`      |                                     |                 |
| `TemporalAdjusters::firstDayOfNextMonth` | `next month`                        |                 |
| `TemporalAdjusters::firstDayOfYear`      | `first day`                         |                 |
| `TemporalAdjusters::lastDayOfYear`       | `last day`                          |                 |
| `TemporalAdjusters::firstDayOfNextYear`  | `next year`                         |                 |
| `TemporalAdjusters::dayOfWeekInMonth`    | `{1st,2nd,3rd,4th,5th} {dayOfWeek}` | `2nd monday`    |
| `TemporalAdjusters::lastInMonth`         | `last {dayOfWeek}`                  | `last sunday`   |
| `TemporalAdjusters::firstInMonth`        | `first {dayOfWeek}`                 | `first tuesday` |


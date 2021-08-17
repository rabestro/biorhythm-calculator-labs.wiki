# Date with <..> altered

| Method | RegEx | Example
| :-- | --- | ---
| [`LocalDate::withYear`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/time/LocalDate.html#withYear(int)) | `\d{4}` | `2021`
| [`LocalDate::withMonth`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/time/LocalDate.html#withMonth(int)) | | `XII`
| [`LocalDate::withDayOfYear`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/time/LocalDate.html#withDayOfYear(int)) | `\d{3}` | `045`
| [`LocalDate::withDayOfMonth`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/time/LocalDate.html#withDayOfMonth(int)) | `\d{2}` | `29`
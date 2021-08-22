# Stage 3/8: Traveling in time

## Description

## Objectives

## Theory

## Examples

```
> Task :Stage3.main()

Please specify a date of birth in format YYYY-MM-DD.
It shall be in the range of 1900-01-01 to 2021-08-22.

Please enter a birthday >1966-05-24

   Birthday: Tuesday, May 24, 1966
      Today: Sunday, August 22, 2021
       Days: 20,179
        Age: 55 years, 2 months and 29 days

Zodiac Sign: Gemini
     Symbol: The Twin
      Dates: May 21st - June 20th
  Lucky Day: Wednesday

Command processor started.
Type help for available commands

2021-08-22> help
help           - prints information about available commands
exit           - stops the command processor and exits from the program
ask birthday   - Requests a new date of birth
age info       - Calculates and prints age information for the report date
zodiac info    - Prints Zodiac Sign info for the entered birthday
daily report   - prints daily biorhythms report for selected date
{+/-}{n}{u}    - move the report date by number of days, weeks, fortnights, months or years.
                 examples: +3d (plus 3 days), -7w (minus 7 weeks), +1f (plus one fortnight).
<keyword>      - now, today, tomorrow, after tomorrow, yesterday, before yesterday, epoch.
<date>         - set the date in format YYYY-MM-DD, YYYY-MM, MM-DD, YYYY
2021-08-22> 2022
2022-08-22> 04-23
Command "04-23" is not recognized. Type HELP for available commands.
2022-08-22> 1977-05-30
1977-05-30> 2000-12
2000-12-30> now
2021-08-22> tomorrow
2021-08-23> before yesterday
2021-08-20> after tomorrow
2021-08-24> age info

   Birthday: Tuesday, May 24, 1966
      Today: Tuesday, August 24, 2021
       Days: 20,181
        Age: 55 years and 3 months
2021-08-24> daily report

 Daily Biorhythm Report

   Birthday: 1966-05-24
Report date: 2021-08-24

     Primary Biorhythms

     Physical       40%
     Emotional    -100%
     Intellectual  -28%
     Average       -29%

   Secondary Biorhythms

     Intuition      48%
     Aesthetic      89%
     Awareness      38%
     Spiritual     -99%
2021-08-24> exit
```
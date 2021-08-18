# Stage 1/8. How old are you?

## Description
At the beginning of the last century, [Dr. Wilhelm Fliess](https://en.wikipedia.org/wiki/Wilhelm_Fliess) noticed identical rhythms in the case histories of his patients. He observed active and passive phases in the physical, emotional, and mental aspects of humans. From these observations, he derived the [principle of the biorhythms](https://en.wikipedia.org/wiki/Biorhythm_(pseudoscience)): The physical curve with its cycle of 23 days, the emotional curve with 28 days, and the mental curve with 33 days.

## Objectives
1. Ask for a date of birth. 
2. The date shall be in range from 1900-01-01 to today (inclusive). <br>
   Otherwise print an error message and return to first step.
3. Print date of birth and today date in full format.
4. Print number of living days
5. Print an age in human readable form (years, months, days)
6. Print an information about zodiac sign for the date of birth.
7. If today is a lucky day according to the zodiac sign print a message.

## Theory

## Examples
### Example 1
```text
> Task :Stage1.main()

Welcome to the Biorhythm Calculator!

Please specify a date of birth in format YYYY-MM-DD.
The birthday shall be in the range of 1900-01-01 to 2021-08-17 inclusive.

Please enter a birthday >1987-0617

Text '1987-0617' could not be parsed at index 7.
Please use ISO format YYYY-MM-DD.

Please enter a birthday >1897-06-17

The date 1897-06-17 is before the minimum date 1900-01-01.

Please enter a birthday >2021-08-19

The date 2021-08-19 is after today 2021-08-17.

Please enter a birthday >1970-01-01

   Birthday: Thursday, January 01, 1970
      Today: Tuesday, August 17, 2021
       Days: 18,856
        Age: 51 years, 7 months and 16 days

Zodiac Sign: Capricorn
     Symbol: The Sea-Goat
      Dates: December 22nd - January 19th
  Lucky Day: Saturday
```

### Example 2

```
   Birthday: Friday, March 14, 2003
      Today: Saturday, January 10, 2032
       Days: 10,529
        Age: 28 years, 9 months and 27 days

Zodiac Sign: Pisces
     Symbol: Two Fish
      Dates: February 19th - March 20th
  Lucky Day: Saturday

  Today is a lucky day for Pisces!
```
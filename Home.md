# Functions

* [libicalrecurrenceNew](#libicalrecurrencenew)
* [libicalrecurrenceHasNext](#libicalrecurrencehasnext)

## libicalrecurrenceNew

Creates a 

**Parameters:**

* startDate (date) - The start date of the recurrence
* rrule (string) - The recurrence rule
* rdate (string) - List of date/time to be included to the recurrence set
* exdate (string) - List of date/time to be excluded from the recurrence set

**Returns:**

A libicalrecurrence object to evaluate the recurrence set

## libicalrecurrenceHasNext

Checks whether there are more dates in a recurrence set

**Parameters:**

* recurrence (libicalrecurrence object) - The libicalrecurrence object to be checked for more dates

**Returns:**

`true` if more dates to be queried in the recurrence set, `false` otherwise
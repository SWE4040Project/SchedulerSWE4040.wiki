* Table
* Headers
* Dateformat

## Employees
* NAME, USERNAME, MANAGER, WEB_PASSWORD
* string, string, string("true" or "false"), string

## Shifts
* EMPLOYEES_ID, LOCATION_ID, SCHEDULED_START_TIME, SCHEDULED_END_TIME, REAL_START_TIME, REAL_END_TIME, APPROVED_START_TIME, APPROVED_END_TIME, AVAILABLE, WORKED_NOTES
* integer, integer, YYYY-MM-DD hh:mm:ss (for all time stamps), string("true" or "false"), string
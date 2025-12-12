# Testing

Testing was carried out using a separate Python test file with automated PASS/FAIL output.

### Tests performed:
- Empty contact list
- Adding contacts
- Duplicate prevention
- Deleting existing contacts
- Deleting non-existent contacts
- Updating contact details
- Sorting contacts
- Large dataset test (1000 contacts)

## Debugging and Refactoring

During testing, several automated tests initially failed even though the program appeared to work correctly when run manually.

![Initial test failures](path-to-screenshot.png)

The issue was caused by key methods printing output without returning values that could be checked by the test suite. As a result, tests could not correctly determine whether operations such as adding, deleting, or updating contacts had succeeded.

To resolve this, the code was refactored so that these methods returned Boolean values indicating success or failure. This change allowed automated tests to accurately verify program behaviour and improved overall code quality.

![Successful test results after refactoring](path-to-screenshot.png)


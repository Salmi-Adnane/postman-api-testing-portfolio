# API Test Execution Report

## 1. Project Information

| Field | Details |
|---|---|
| Project Name | Postman API Testing Portfolio |
| API Under Test | JSONPlaceholder |
| Testing Tool | Postman |
| Testing Type | REST API Functional Testing |
| Execution Status | Completed |

## 2. Test Execution Results

| Test ID | Test Scenario | Method | Expected Status | Actual Status | Result |
|---|---|---|---|---|---|
| TC_API_001 | Get All Posts | GET | 200 | 200 | Passed |
| TC_API_002 | Get Post By ID | GET | 200 | 200 | Passed |
| TC_API_003 | Create New Post | POST | 201 | 201 | Passed |
| TC_API_004 | Update Existing Post | PUT | 200 | 200 | Passed |
| TC_API_005 | Delete Post | DELETE | 200 | 200 | Passed |

## 3. Execution Summary

| Metric | Result |
|---|---:|
| Total Test Cases | 5 |
| Passed | 5 |
| Failed | 0 |
| Total Assertions | 18 |
| Passed Assertions | 18 |
| Failed Assertions | 0 |
| Pass Rate | 100% |

## 4. Observations

- All five API requests returned the expected HTTP status codes.
- JSON response data was validated using JavaScript assertions in Postman.
- The DELETE test initially required an adjustment to its assertion because the API returned an empty JSON object `{}` rather than an empty response body.
- After correcting the assertion, all tests passed.

## 5. API Limitations

JSONPlaceholder is a demo API. POST, PUT, and DELETE operations simulate data modifications and do not permanently change the server's stored data.

## 6. Conclusion

All five API test cases were successfully executed.

The final execution achieved a **100% pass rate**, with 18 successful assertions and no remaining failed assertions.

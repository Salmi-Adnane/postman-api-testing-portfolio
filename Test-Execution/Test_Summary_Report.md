# API Testing – Test Summary Report

## 1. Executive Summary

The API testing project was executed using Postman against the JSONPlaceholder demo REST API.

A total of five API test cases were executed to validate the main HTTP methods: GET, POST, PUT, and DELETE.

All test cases passed successfully.

## 2. Test Execution Statistics

| Metric | Result |
|---|---:|
| Total Test Cases | 5 |
| Passed Test Cases | 5 |
| Failed Test Cases | 0 |
| Total Assertions | 18 |
| Passed Assertions | 18 |
| Failed Assertions | 0 |
| Pass Rate | 100% |

## 3. API Methods Tested

- **GET:** Retrieve all posts and a specific post.
- **POST:** Create a new post.
- **PUT:** Update an existing post.
- **DELETE:** Delete a post.

## 4. Skills Demonstrated

- REST API Functional Testing.
- Postman Collections and Requests.
- HTTP Methods and Status Code Validation.
- JSON Response Validation.
- JavaScript Assertions in Postman.
- Test Case Design and Execution.
- Test Documentation and Reporting.
- Basic Test Debugging.

## 5. Key Observations

During the DELETE test, the initial assertion expected an empty response body. The actual response was an empty JSON object `{}`.

The assertion was corrected to validate the actual response structure. The final test passed successfully.

This was an assertion correction, not a confirmed API defect.

## 6. Limitations

JSONPlaceholder is a simulated REST API designed for testing and learning.

POST, PUT, and DELETE operations do not permanently modify the server's stored data.

## 7. Final Conclusion

The project successfully demonstrated the execution of REST API functional tests using Postman.

All five test cases and 18 assertions passed, achieving a final pass rate of 100%.

This project represents a practical step toward advanced QA skills, including API Testing, QA Automation, and AI-assisted Software Testing.

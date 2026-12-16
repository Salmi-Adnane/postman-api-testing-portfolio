\# Postman API Testing Portfolio



\## Project Overview



This project demonstrates practical knowledge of \*\*REST API Functional Testing\*\* using Postman and the JSONPlaceholder demo API.



The objective is to validate API endpoints, verify HTTP status codes, check JSON response data, and automate test assertions using JavaScript.



\*\*API Under Test:\*\* \[JSONPlaceholder](https://jsonplaceholder.typicode.com/)  

\*\*Tool:\*\* Postman  

\*\*Testing Type:\*\* REST API Functional Testing  

\*\*Project Status:\*\* Completed



\## Project Objectives



\- Understand and test REST API endpoints.

\- Validate HTTP methods and status codes.

\- Verify JSON response structure and data.

\- Write automated assertions using JavaScript in Postman.

\- Document test cases and execution results.



\## Test Scope



Five API test cases were executed:



| Test ID | Test Scenario | Method | Endpoint | Expected Status | Result |

|---|---|---|---|---|---|

| TC\_API\_001 | Get All Posts | GET | `/posts` | 200 | Passed |

| TC\_API\_002 | Get Post By ID | GET | `/posts/1` | 200 | Passed |

| TC\_API\_003 | Create New Post | POST | `/posts` | 201 | Passed |

| TC\_API\_004 | Update Existing Post | PUT | `/posts/1` | 200 | Passed |

| TC\_API\_005 | Delete Post | DELETE | `/posts/1` | 200 | Passed |



\## Test Execution Summary



| Metric | Result |

|---|---:|

| Total Test Cases | 5 |

| Passed | 5 |

| Failed | 0 |

| Total Assertions | 18 |

| Passed Assertions | 18 |

| Failed Assertions | 0 |

| Pass Rate | 100% |



\## Project Structure



```text

Postman\_API\_Testing\_Portfolio/

│

├── API\_Testing\_JSONPlaceholder.postman\_collection.json

├── API\_Test\_Plan.md

├── README.md

│

├── Test-Cases/

│   └── API\_Test\_Cases.md

│

├── Test-Execution/

│   ├── Test\_Execution\_Report.md

│   └── Test\_Summary\_Report.md

│

└── Bug-Reports/

```



\## Tools and Skills Demonstrated



\- Postman

\- REST API Testing

\- HTTP Methods (GET, POST, PUT, DELETE)

\- HTTP Status Code Validation

\- JSON Response Validation

\- JavaScript Test Assertions

\- Postman Collections

\- Test Case Design and Execution

\- Test Documentation

\- Basic Debugging



\## Important Note



JSONPlaceholder is a fake online REST API used for testing and learning purposes.



POST, PUT, and DELETE requests simulate data modifications. These operations do not permanently modify the server's stored data.



\## How to Run the Tests



1\. Download or clone this repository.

2\. Open Postman.

3\. Import `


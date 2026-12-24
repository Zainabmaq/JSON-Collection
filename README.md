# API Testing

API testing of the free [JSONPlaceholder](https://jsonplaceholder.typicode.com/) REST API. Postman is used for functional tests and Apache JMeter for a basic load test.

## Files

| Path | What it is |
|---|---|
| `postman/Zainab CRUD Tests.postman collection.json` | Postman collection with automated tests |
| `jmeter/zainab test Plan.jmx` | JMeter test plan |
| `results/` | Screenshots of the test results |

No Postman environment is used. The full URL is written in each request.

## Postman tests

| Request | Method | Endpoint | Expected status | Tests |
|---|---|---|---|---|
| single post | GET | `/posts/1` | 200 | 4 |
| all posts | GET | `/posts` | 200 | 4 |
| new post | POST | `/posts` | 201 | 4 |
| update post | PUT | `/posts/1` | 200 | 4 |
| delete post | DELETE | `/posts/1` | 200 | 3 |

The tests check:

- status code
- response time (below 2000 ms)
- response structure (`userId`, `id`, `title`, `body`)
- field values (for example, the new post matches the data that was sent)

JSONPlaceholder only simulates POST, PUT and DELETE. It sends a realistic response but does not save the change.

### How to run

1. Open Postman and click **Import**.
2. Select the collection file from the `postman` folder.
3. Right-click **Zainab CRUD Tests** and choose **Run**.
4. Click **Run Zainab CRUD Tests**.

### Result

All 19 tests passed, with 0 failed and 0 errors. The average response time was 426 ms.

![Postman run](<API Testing/results/postman run.png>)

![Postman run, remaining requests](<API Testing/results/postman run2.png>)

## JMeter load test

| Setting | Value |
|---|---|
| Threads (users) | 10 |
| Ramp-up period | 5 seconds |
| Loop count | 5 |
| Requests | `GET /posts` and `GET /posts/1` |
| Total samples | 10 users x 5 loops x 2 requests = 100 |

Listeners: View Results Tree and Summary Report.

### How to run

1. Install Java 8 or later and [Apache JMeter](https://jmeter.apache.org/download_jmeter.cgi).
2. Open JMeter (`bin/jmeter.bat` on Windows).
3. Choose **File > Open** and select the `.jmx` file from the `jmeter` folder.
4. Click **Summary Report**, then the green **Start** button.

### Result

| Label | Samples | Average (ms) | Min (ms) | Max (ms) | Error % | Throughput |
|---|---|---|---|---|---|---|
| all posts | 50 | 90 | 35 | 824 | 0.00% | 10.6/sec |
| single post | 50 | 31 | 26 | 62 | 0.00% | 12.7/sec |
| TOTAL | 100 | 60 | 26 | 824 | 0.00% | 21.0/sec |

![Summary Report](<API Testing/results/summary report.png>)

![View Results Tree](<API Testing/results/tree result.png>)

### Analysis

- **Response time:** The average was 60 ms. `all posts` was slower (90 ms) than `single post` (31 ms). It returns much more data, about 28.5 KB compared with 1.3 KB per response. The slowest request took 824 ms, probably because the first requests also have to open a new connection.
- **Throughput:** The API handled about 21 requests per second.
- **Error rate:** It was 0%, so all 100 requests were successful.

The API stayed fast and stable with 10 users. This is a small load, so it does not show how the API would behave with many more users.

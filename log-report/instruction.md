There is an Apache-style access log at `/app/access.log`. Parse it and write a JSON summary to `/app/report.json`.

The report must be a single JSON object with exactly these three keys:

- `total_requests` (integer): the number of request entries in the log (count every non-empty line).
- `unique_ips` (integer): the number of distinct client IP addresses (the first whitespace-separated field on each line).
- `top_path` (string): the request path (the path in the quoted request line, e.g. `/index.html`) that appears most often.

Success criteria:

1. A file exists at `/app/report.json` containing a single JSON object.
2. `total_requests` equals the number of non-empty log entries.
3. `unique_ips` equals the number of distinct client IP addresses in the log.
4. `top_path` equals the most frequently requested path.

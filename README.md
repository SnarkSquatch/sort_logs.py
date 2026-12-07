# Log Sorting Scripts

Small Python utilities for sorting tab-separated UBA/activity log files by timestamp or by the third column (IP address) while preserving the header row.

## Scripts

- **Sort by Timestamp:** Reads `~/Desktop/mixed_behavior_uba_logs.txt`, parses `%Y-%m-%d %H:%M:%S` timestamps from column `0`, sorts earliest to latest, and writes `~/Desktop/mixed_behavior_uba_logs_sorted.txt`.
- **Sort by IP Address:** Reads `~/Desktop/mixed_behavior_uba_logs.txt`, extracts column `2` (IP address), sorts lexicographically, and writes `~/Desktop/mixed_behavior_uba_logs_sorted_by_ip.txt`.

## Usage & Limitations

- Requires Python 3.x (standard library only; no external dependencies).
- Expects a header line on line 1 followed by tab-delimited rows with at least three columns (`\t`) and valid `YYYY-MM-DD HH:MM:SS` timestamps in the timestamp script.
- IP sorting sorts strings (`str`), not `ipaddress.IPv4Address` / `IPv6Address` objects, and blank/malformed lines or missing files are not explicitly caught.
- Currently configured with hardcoded Desktop file paths (`mixed_behavior_uba_logs.txt`).

## License

Feel free to use and modify as needed.

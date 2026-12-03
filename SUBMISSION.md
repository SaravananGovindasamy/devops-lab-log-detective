# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `analyze.sh` and `alert.sh`: your two scripts, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Tell the story of the night in 5-8 lines: when did the outage start and end, which endpoint failed, and what was the peak minute? Back every claim with the command that produced it.

**Your answer:**
Command: `awk '$9 >= 500 {print $7, substr($4,14,5), $9}' data/access.log | sort | uniq -c`
Output: `163 /shorten 03:12 502
    148 /shorten 03:13 502
    166 /shorten 03:14 502
    187 /shorten 03:15 502
    139 /shorten 03:16 502
    148 /shorten 03:17 502
    161 /shorten 03:18 502`
The outage started at 03:12 and ended at 03:18 with code 502 and on the '/shorten' endpoint.

Command: `awk '$9 >= 500 {print $7, substr($4,14,5)}' data/access.log | sort | uniq -c | sort -rn | head -1`
Output: `187 /shorten 03:15`

The outage peaked at 03:15 with 187 requests.

### Q2. Which IP is scraping Clippy and how do you know it is a bot and not a busy customer? Which IP is attacking the admin login and what evidence shows it?

**Your answer:**

Command: `awk '{print $1, $12}' data/access.log | sort | uniq -c | sort -rn | head -1`
Output: `3500 198.51.100.77 "python-requests/2.31"`

Looks like requests are from Python's HTTP library rather than a conventional web browser, so maybe a bot.

Command: `awk '$1 == "198.51.100.77" {print $1, $12, $9, $7}' data/access.log | head -10`
Output: `198.51.100.77 "python-requests/2.31" 404 /r/d4e5f6683
198.51.100.77 "python-requests/2.31" 404 /r/d4e5f664
198.51.100.77 "python-requests/2.31" 302 /r/j0k1l219
198.51.100.77 "python-requests/2.31" 302 /r/g7h8i9560
198.51.100.77 "python-requests/2.31" 404 /r/v2w3x4613
198.51.100.77 "python-requests/2.31" 404 /r/a1b2c3287
198.51.100.77 "python-requests/2.31" 404 /r/p6q7r8460
198.51.100.77 "python-requests/2.31" 404 /r/a1b2c3438
198.51.100.77 "python-requests/2.31" 404 /r/m3n4o5570
198.51.100.77 "python-requests/2.31" 404 /r/j0k1l2304`

We can also see that requested paths have random identifiers and follow repetitive patterns which a normal user doesn't make.

Command: `awk '$9 == "401" {print $1, $12, $9, substr($4,14,5)}' data/access.log | sort | uniq -c`
Output: `63 203.0.113.9 "Mozilla/5.0 401 22:00
     54 203.0.113.9 "Mozilla/5.0 401 22:01
     39 203.0.113.9 "Mozilla/5.0 401 22:02
     61 203.0.113.9 "Mozilla/5.0 401 22:03
     61 203.0.113.9 "Mozilla/5.0 401 22:04
     74 203.0.113.9 "Mozilla/5.0 401 22:05
     52 203.0.113.9 "Mozilla/5.0 401 22:06
     64 203.0.113.9 "Mozilla/5.0 401 22:07
     62 203.0.113.9 "Mozilla/5.0 401 22:08
     70 203.0.113.9 "Mozilla/5.0 401 22:09`

The IP '203.0.113.9' appears suspicious because it generated repeated 401 (Unauthorized) responses. Also, this IP made a total of 600 requests within 10 mins which proves that it tried attacking admin login found my command: `awk '$9 == "401" {print $1, $12, $9, substr($4,14,5)}' data/access.log | sort | wc -l
#(600 total requests)
awk '$9 == "401" {print $1, $12, $9, substr($4,14,5)}' data/access.log | sort -u | wc -l
#(in 10 mins)`

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

`== analyze.sh ==
PASS  analyze.sh exists and is executable
PASS  analyze.sh uses strict mode
PASS  output matches exactly on the incident log
PASS  output matches exactly on a different log (no hard-coding)
PASS  works on a log with no server errors at all
PASS  a missing file gives exit code 2 and a message
PASS  no argument gives a usage message and exit code 2
== alert.sh ==
PASS  alert.sh exists and is executable
PASS  2.3% errors with threshold 1% -> ALERT, exit 1
PASS  2.3% errors with threshold 5% -> OK, exit 0
PASS  quiet log with threshold 0.5% -> OK
PASS  no arguments: usage and exit code 2
ALL CHECKS PASSED (12/12)`

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

`PASS  data/ (the generated log) is gone
TEARDOWN VERIFIED (1/1)`

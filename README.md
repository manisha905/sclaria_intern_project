# Vulnerability Scan Report: OWASP Juice Shop

By Manisha Kumari (Intern ID SCL-2026-02701)

## What I was doing

I checked a local copy of OWASP Juice Shop, a web app that is vulnerable on purpose, for security problems. I looked at it from two sides:

- **The running website**, with an OWASP ZAP baseline scan.
- **The container image** (`bkimminich/juice-shop:latest`), with Trivy.

I then fixed one of the ZAP findings and scanned again to see whether the fix worked.

## Why two scans

A running website and the packages inside it can have different problems. ZAP sees what the server sends back, such as missing or loose HTTP headers. Trivy sees known vulnerabilities in the packages. ZAP reported no FAIL items, while Trivy found 9 critical ones in the image, so one scan alone would have given the wrong picture.

## My setup

| Machine | Role |
| :--- | :--- |
| MacBook (macOS) | Ran Juice Shop from source on port 3000 |
| Kali Linux VM | Ran ZAP and Trivy through Docker |

Tools run through Docker do not need to be installed one by one on Kali.

## How I did it, and why

### 1. Prepared Kali

```bash
sudo systemctl start docker
mkdir -p ~/juice-zap-reports && cd ~/juice-zap-reports
```

Docker has to be running before either scanner can start. One folder keeps all the outputs together.

### 2. Scanned the website with ZAP

```bash
curl -I --max-time 5 http://10.98.143.198:3000
docker pull ghcr.io/zaproxy/zaproxy:stable
docker run --rm -v "$(pwd):/zap/wrk:rw" -t ghcr.io/zaproxy/zaproxy:stable \
  zap-baseline.py -t http://10.98.143.198:3000 -r zap_baseline.html -J zap_baseline.json
```

`curl` first confirmed that Kali could reach the Mac. I used the baseline scan because it is passive: it crawls the site and reads the responses without sending attacks. The HTML report is for reading and the JSON is for processing.

Result: 118 URLs, 0 FAIL-NEW, 7 WARN-NEW, 61 PASS.

### 3. Scanned the container image with Trivy

My first attempt was a filesystem scan. The source code was on the Mac, not inside Kali, and the command I ran still had the placeholder path `/path/to/juice-shop`. `trivy_fs.json` therefore has no results. I scanned the published image instead:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  -v ~/juice-zap-reports:/reports aquasec/trivy:latest \
  image --format json -o /reports/trivy_image.json bkimminich/juice-shop:latest
```

The image scan covers both the operating system packages (Debian 13.8) and the Node.js packages. Note that it checks the published image, which may not match the source copy running on the Mac.

### 4. Removed duplicates

The same vulnerability can appear more than once in the raw JSON. `scripts/dedupe_summary.py` counts each combination of ID, package, severity and fixed version once.

Result: 156 unique (9 Critical, 51 High, 78 Medium, 18 Low).

### 5. Listed the critical findings

`scripts/critical_table.py` prints the 9 critical ones with installed and fixed versions, to decide what to do first. Eight have a fixed version, so upgrading comes first. `marsdb` has none, so it needs to be isolated, restricted or replaced.

### 6. Fixed one finding

I picked the CORS alert [10098]. The server sent `Access-Control-Allow-Origin: *`, which lets any website read its unauthenticated responses. It was a Medium alert, the change is two lines, and the result is easy to check.

On the Mac:

```bash
cd ~/juice-shop
cp server.ts server.ts.bak     # backup, to undo the change
grep -n "cors" server.ts
nano server.ts                 # comment out the two lines below
```

```ts
//  app.options('*', cors())
//  app.use(cors())
```

Then I rebuilt and restarted:

```bash
npm run build:server && npm start
```

### 7. Checked that the fix worked

By 31 December the Mac's address had changed to `172.20.221.71`.

```bash
curl -I http://172.20.221.71:3000
mkdir -p ~/juice-zap-after && cd ~/juice-zap-after
docker run --rm -v "$(pwd):/zap/wrk:rw" -t ghcr.io/zaproxy/zaproxy:stable \
  zap-baseline.py -t http://172.20.221.71:3000 -r zap_after.html -J zap_after.json
```

I used a new folder so the first results were not overwritten, and the same kind of scan so the two can be compared.

| Measure | Before | After |
| :--- | :--- | :--- |
| `Access-Control-Allow-Origin: *` | Present | Gone |
| FAIL-NEW | 0 | 0 |
| WARN-NEW | 7 | 6 |
| PASS | 61 | 62 |

## Limits

- The scans are automated, unauthenticated and, for ZAP, passive. Only the CORS header was checked by hand.
- Six ZAP warnings remain, including the missing Content-Security-Policy header.
- No packages were upgraded, so the Trivy findings still stand.

## Files

| Path | What it is |
| :--- | :--- |
| `report/` | Full report with screenshots |
| `reports/` | First ZAP plan and reports, and Trivy JSON outputs |
| `scripts/` | The two Python scripts |

The scripts read `/home/amisha/juice-zap-reports/trivy_image.json`. To use the copy here, change that path to `reports/trivy_image.json`.

Juice Shop is deliberately vulnerable. Run it only on a trusted network and stop it afterwards.

# nmapAutomator HTML Report Edition

Enhanced variant of `nmapAutomator` with clear, readable HTML findings reports.

## Upstream Attribution
This project is based on:
- https://github.com/21y4d/nmapAutomator
- Author: 21y4d
- License: MIT

The original MIT license text is included in [LICENSE](./LICENSE).

## Enhancements
- Automatic HTML report generation after scan runs
- `Report` mode for rendering HTML from existing `nmap/*.nmap` outputs
- `-R` / `--report-only` option
- Structured report sections:
  - Summary
  - Open ports overview
  - Key findings
  - Raw outputs per scan file

## Usage
```bash
chmod +x nmapAutomator_html.sh
./nmapAutomator_html.sh -H 10.10.10.4 -t All -o scan_output
```

Report only:
```bash
./nmapAutomator_html.sh -H 10.10.10.4 -R -o scan_output
```

Output HTML path:
- `scan_output/nmap/report_<HOST>_<TIMESTAMP>.html`

## Legal and Ethics
Run scans only on systems/networks you are explicitly authorized to test.

# 🎣 Phishing URL Awareness Checker

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/) ![100% Python](https://img.shields.io/badge/Code-100%25%20Python-yellow?style=for-the-badge&logo=python&logoColor=3776AB)

[![No Dependencies](https://img.shields.io/badge/Dependencies-None-success?style=for-the-badge)](requirements.txt) [![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

**A text-only URL awareness tool that highlights suspicious patterns and promotes careful review.**

</div>

> [!IMPORTANT]
> This educational tool does **not** open URLs or prove that a website is safe or malicious. HTTPS does not guarantee trust. No warning signs found means *proceed with extra caution*, not that a URL is safe.

```mermaid
flowchart LR
    A(["🌐 Enter URL"])
    B["🧹 Clean & Parse"]
    C{"🔍 Inspect Signals"}
    D["🚩 Report Findings"]
    E["🛡️ Review Carefully"]

    A --> B --> C
    C --> D --> E

    style A fill:#172554,stroke:#60a5fa,color:#fff
    style B fill:#1e3a5f,stroke:#38bdf8,color:#fff
    style C fill:#422006,stroke:#fbbf24,color:#fff
    style D fill:#450a0a,stroke:#fb7185,color:#fff
    style E fill:#14532d,stroke:#4ade80,color:#fff
```

## ✨ What It Checks

<table>
<tr>
<td align="center">@</td>
<td><strong>Deceptive symbol</strong><br/>Flags <code>@</code> characters that may obscure the real destination.</td>
</tr>
<tr>
<td align="center">📏</td>
<td><strong>Unusually long URLs</strong><br/>Flags URLs longer than 100 characters.</td>
</tr>
<tr>
<td align="center">🔢</td>
<td><strong>IP address hosts</strong><br/>Flags hostnames that use an IP address instead of a familiar domain.</td>
</tr>
<tr>
<td align="center">🧩</td>
<td><strong>Complex hostnames</strong><br/>Flags hostnames with five or more dot-separated segments.</td>
</tr>
<tr>
<td align="center">🌐</td>
<td><strong>Punycode-style hosts</strong><br/>Flags hostnames containing <code>xn--</code>.</td>
</tr>
<tr>
<td align="center">🔓</td>
<td><strong>Plain HTTP</strong><br/>Flags URLs using <code>http://</code> and reminds that HTTPS alone does not prove trust.</td>
</tr>
</table>

## 🚀 Quick Start

### Requirements

- Python 3.10 or later
- No third-party packages

### Run in VS Code

1. Open this repository folder.
2. Open **Terminal → New Terminal**.
3. Run the checker:

```powershell
python phishing_checker.py
```

On macOS or Linux:

```bash
python3 phishing_checker.py
```

Enter one or more URLs at the prompt. Type `q`, `quit`, or `exit` to finish.

## 🖥️ Example

```text
EWB Phishing URL Awareness Checker
Text checks only - this program does not open URLs.

Enter a sample URL (or type q to quit): http://192.0.2.10/account

Result:
- Uses an IP address instead of a familiar domain.
- Uses HTTP. HTTPS alone does not prove trust.

REVIEW CAREFULLY: 2 warning sign(s) found.
Never enter passwords from unexpected links.
```

## 🧪 Testing

Run the automated unit tests:

```powershell
python -m unittest discover -s tests -v
```

The suite checks empty input, malformed URLs, IP addresses, HTTP links, long URLs, complex hostnames, Punycode-style names, and warning-summary behavior.

Practice with the workbook cases in [`tests/test_samples.md`](tests/test_samples.md).

## 🔄 How It Works

```mermaid
sequenceDiagram
    actor User
    participant CLI
    participant Checker

    User->>CLI: Paste URL
    CLI->>Checker: inspect_url(text)
    Checker->>Checker: Parse hostname
    Checker->>Checker: Apply awareness rules
    Checker-->>CLI: Warning findings
    CLI-->>User: Review summary
```

The entry point is [`phishing_checker.py`](phishing_checker.py). It imports Python's standard-library `ipaddress` and `urllib.parse` modules, evaluates text with `inspect_url()`, then summarizes warning findings with `has_warnings()`.

## ⚠️ Limitations

This is an educational awareness tool. It only reads URL text and:

- Does not visit websites
- Does not scan for malware
- Does not consult reputation services
- Does not verify domain ownership
- Cannot prove that a URL is safe

## 🛡️ Ethical Use

Use the project with the sample strings provided or with URLs you are authorized to inspect.

- Never enter passwords or collect credentials
- Do not open suspicious links
- Do not use this project to deceive anyone or probe websites

## 📂 Project Structure

```text
.
├── phishing_checker.py       # CLI entry point and URL inspection rules
├── requirements.txt          # Standard-library-only project note
├── tests/
│   ├── test_phishing_checker.py
│   └── test_samples.md
├── Project_Submission_Report_Vicky_Gupta.pdf
├── LICENSE
└── README.md
```

## 📄 License

MIT — see [`LICENSE`](LICENSE).

<div align="center">

**Stay curious. Check carefully. Never trust links at first glance.**

[![Back to Top](https://img.shields.io/badge/↑-Back_to_Top-blue?style=flat-square)](#-phishing-url-awareness-checker)

</div>

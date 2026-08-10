# UAS RKS222 — Keamanan Perangkat Lunak

**Kelompok 2 — Politeknik SSN — Semester Genap 2025/2026**

## Target: bWAPP (buggy Web Application)
- Container Docker: `raesene/bwapp` 
- URL: `http://localhost:80`
- Login: `bee` / `bug`

---

## Struktur Repo

```
uas/
├── RoE.md                          # Rules of Engagement
├── Threat_Model.md                 # DFD + STRIDE + DREAD
├── CVSS_Risk_Rating.md             # CVSS v3.1 + OWASP Risk Rating
├── README.md                       # File ini
├── vulnerable-version/app/         # Source code asli bWAPP (183 file PHP)
├── remediated-version/
│   ├── app/                        # Source code setelah patch (7 file diperbaiki)
│   └── .github/workflows/          # CI/CD Security Gate (Semgrep)
├── poc/                            # Proof of Concept (6 file)
│   ├── 01_sqli.md
│   ├── 02_xss.md
│   ├── 03_idor.md
│   ├── 04_broken_auth.md
│   ├── 05_misconfig.md
│   └── 06_sensitive_data.md
└── evidence/                       # Bukti screenshot & diff
    ├── patch-diff.txt
    ├── burp-screenshots/
    ├── retest-screenshots/
    ├── zap-report/
    └── Tahap5_Code_Review_Remediasi.docx
```

---

## 6 Temuan Kerentanan

| # | Kerentanan | File | CVSS | Severity |
|---|---|---|---|---|
| 1 | SQL Injection | `sqli_1.php:143` | 8.1 | 🔴 HIGH |
| 2 | XSS Reflected | `xss_get.php:144` | 6.1 | 🟡 MEDIUM |
| 3 | XSS Stored | `xss_stored_1.php:338` | 5.4 | 🟡 MEDIUM |
| 4 | IDOR | `insecure_direct_object_ref_1.php:53` | 6.5 | 🟡 MEDIUM |
| 5 | Broken Authentication | `ba_insecure_login_1.php:137` | 9.1 | 🔴 CRITICAL |
| 6 | Security Misconfiguration | `phpinfo.php` + headers + cookies | 5.3 | 🟡 MEDIUM |

---

## Setup Cepat

```bash
# Pull & run bWAPP
docker pull raesene/bwapp
docker run -d --name bwapp-lab -p 80:80 raesene/bwapp

# Buka browser → http://localhost/install.php → klik Install
# Login: bee / bug

# Copy source code
docker cp bwapp-lab:/app ./vulnerable-version/
```

---

## Remediasi — 7 File Diperbaiki

| File | Jenis Perbaikan |
|---|---|
| `sqli_1.php` | Prepared Statement (mysqli) |
| `xss_get.php` | `htmlspecialchars()` output encoding |
| `xss_stored_1.php` | `htmlspecialchars()` + CSP header |
| `insecure_direct_object_ref_1.php` | `$_REQUEST` → `$_SESSION` |
| `ba_insecure_login_1.php` | Hardcoded → `password_verify()` |
| `security.php` | `session_set_cookie_params()` flags |
| `phpinfo.php` | Redirect ke portal |
| `.htaccess` (NEW) | Security headers + hardening |

---

## Anggota Kelompok

| Peran | Nama | NPM |
|---|---|---|
| A — Threat Modeling Lead | | |
| B — Web App Security Tester | | |
| C — Secure Code Reviewer | | |
| D — Report & Risk Analyst | | |

---
*UAS RKS222 Keamanan Perangkat Lunak · Program Studi D4 Rekayasa Keamanan Siber · Politeknik SSN*

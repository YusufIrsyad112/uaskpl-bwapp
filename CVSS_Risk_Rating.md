# Risk Rating — CVSS v3.1 & OWASP Risk Rating

## Temuan 1: SQL Injection (GET/Search)

### CVSS v3.1
| Metrik | Nilai | Justifikasi |
|---|---|---|
| AV (Attack Vector) | **Network (N)** | Dieksploitasi via HTTP GET request dari jaringan |
| AC (Attack Complexity) | **Low (L)** | Payload `' OR '1'='1` sederhana, tanpa prasyarat khusus |
| PR (Privileges Required) | **None (N)** | Tidak perlu login — halaman sqli_1.php bisa diakses tanpa autentikasi |
| UI (User Interaction) | **None (N)** | Attacker tinggal kirim request, tidak butuh aksi korban |
| S (Scope) | **Unchanged (U)** | Dampak hanya pada komponen yang sama (web app → MySQL dalam container) |
| C (Confidentiality) | **High (H)** | Seluruh isi tabel `movies` terbaca (40 baris vs 5 normal) |
| I (Integrity) | **High (H)** | Potensi INSERT/UPDATE/DELETE via SQL injection lanjutan |
| A (Availability) | **None (N)** | Tidak ada bukti DoS (tidak diuji sesuai RoE) |

**Vector String:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`
**Base Score:** **8.1 (HIGH)**

### OWASP Risk Rating
| Faktor | Skor | Justifikasi |
|---|---|---|
| Threat Agent: Skill Level | 3 | Basic SQL injection — script kiddie level |
| Threat Agent: Motive | 8 | Data theft & manipulation |
| Threat Agent: Opportunity | 9 | Halaman publik, tidak perlu login |
| Vulnerability: Ease of Discovery | 8 | Payload sederhana, banyak tools otomatis |
| Vulnerability: Ease of Exploit | 8 | Satu HTTP request |
| Vulnerability: Awareness | 9 | SQL injection sangat dikenal |
| Intrusion Detection | 9 | Tidak ada logging/WAF |
| **Likelihood (avg)** | **7.7** | |
| Technical: Confidentiality | 9 | Seluruh data terekspos |
| Technical: Integrity | 7 | Modifikasi data dimungkinkan |
| Business: Financial | 3 | Lab environment, bukan produksi |
| Business: Reputation | 2 | Lab environment |
| **Impact (avg)** | **5.3** | |
| **Risk** | **HIGH** | Likelihood 7.7 × Impact 5.3 |

---

## Temuan 2: XSS Reflected (GET)

### CVSS v3.1
| Metrik | Nilai | Justifikasi |
|---|---|---|
| AV | **Network (N)** | Via HTTP GET |
| AC | **Low (L)** | Payload sederhana |
| PR | **None (N)** | Tidak perlu login |
| UI | **Required (R)** | Korban harus klik link malicious |
| S | **Changed (C)** | Eksekusi JS di browser korban (di luar scope aplikasi) |
| C | **Low (L)** | Bisa curi cookie → session hijacking |
| I | **Low (L)** | Bisa modifikasi tampilan halaman (defacement) |
| A | **None (N)** | |

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`
**Score:** **6.1 (MEDIUM)**

---

## Temuan 3: Stored XSS (Blog)

### CVSS v3.1
| Metrik | Nilai | Justifikasi |
|---|---|---|
| PR | **Low (L)** | Perlu login sebagai user terdaftar |
| Lainnya | Sama dengan Reflected XSS | |

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:L/I:L/A:N`
**Score:** **5.4 (MEDIUM)**

---

## Temuan 4: IDOR (Change Secret)

### CVSS v3.1
| Metrik | Nilai | Justifikasi |
|---|---|---|
| PR | **Low (L)** | Perlu login sebagai user valid |
| C | **None (N)** | Tidak membaca data user lain (hanya mengubah) |
| I | **High (H)** | Bisa mengubah data user lain |
| A | **None (N)** | |

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:N`
**Score:** **6.5 (MEDIUM)**

---

## Temuan 5: Broken Authentication (Hardcoded Credentials)

### CVSS v3.1
| Metrik | Nilai | Justifikasi |
|---|---|---|
| AV | **Network (N)** | Login form via HTTP |
| AC | **Low (L)** | Kredensial tertera di source code HTML |
| PR | **None (N)** | Tidak perlu login dulu |
| UI | **None (N)** | Langsung POST credentials |
| S | **Unchanged (U)** | |
| C | **High (H)** | Akses penuh ke akun `tonystark` |
| I | **High (H)** | Bisa lakukan apa pun sebagai user tersebut |
| A | **None (N)** | |

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`
**Score:** **9.1 (CRITICAL)**

---

## Temuan 6: Security Misconfiguration (phpinfo + Headers)

### CVSS v3.1
| Metrik | Nilai | Justifikasi |
|---|---|---|
| C | **Low (L)** | Bocoran versi dan konfigurasi |
| I | **None (N)** | Hanya informasi |

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`
**Score:** **5.3 (MEDIUM)**

---

## Temuan 7: Sensitive Data Exposure (Cookie Flags)

### CVSS v3.1
| Metrik | Nilai | Justifikasi |
|---|---|---|
| UI | **Required (R)** | Butuh XSS atau MITM untuk eksploitasi |
| C | **High (H)** | Session hijacking = akses penuh akun korban |

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:N/A:N`
**Score:** **6.5 (MEDIUM)**

---

## Ringkasan Skor

| Temuan | CVSS v3.1 | Severity |
|---|---|---|
| SQL Injection | 8.1 | 🔴 HIGH |
| XSS Reflected | 6.1 | 🟡 MEDIUM |
| XSS Stored | 5.4 | 🟡 MEDIUM |
| IDOR | 6.5 | 🟡 MEDIUM |
| Broken Authentication | 9.1 | 🔴 CRITICAL |
| Security Misconfig | 5.3 | 🟡 MEDIUM |
| Sensitive Data Exposure | 6.5 | 🟡 MEDIUM |

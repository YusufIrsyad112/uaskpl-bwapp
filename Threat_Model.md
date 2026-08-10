# Threat Model — bWAPP (buggy Web Application)

## 4.1 Data Flow Diagram (Level Konteks)

```
┌─────────────────────────────────────────────────────────────┐
│                    TRUST BOUNDARY: INTERNET                  │
│                                                             │
│  ┌──────────┐     HTTP Request (GET/POST)                   │
│  │ Attacker │──────────────────────────────────┐            │
│  │ Browser  │                                  │            │
│  └──────────┘                                  ▼            │
│                                        ┌──────────────┐    │
│                                        │  bWAPP Web   │    │
│                                        │  Application │    │
│                                        │  Apache+PHP  │    │
│                                        │  Container   │    │
│                                        └──────┬───────┘    │
│                                               │            │
│                    ═══════════════════════════╪═══════════  │
│                    TRUST BOUNDARY: APP-DB     │              │
│                    ═══════════════════════════╪═══════════  │
│                                               │            │
│                                        SQL Queries          │
│                                               │            │
│                                               ▼            │
│                                        ┌──────────────┐    │
│                                        │   MySQL DB   │    │
│                                        │  Container   │    │
│                                        │  (internal)  │    │
│                                        └──────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Trust Boundaries
| Boundary | Description |
|---|---|
| **Internet → Web Server** | Browser (untrusted) mengirim HTTP request ke Apache/PHP (semi-trusted). Semua input harus dianggap berbahaya. |
| **Web Server → Database** | PHP app mengirim SQL query ke MySQL. Trusted internal, tapi rentan jika query tidak diparameterisasi. |

### Aset Kritikal
| Aset | Lokasi | Dampak jika compromise |
|---|---|---|
| Kredensial user (`bee/bug`) | Tabel `users` di MySQL | Akses penuh ke aplikasi |
| Session cookie `PHPSESSID` | HTTP response header | Session hijacking |
| Tabel database (`users`, `blog`, `movies`, `heroes`) | MySQL | Data exposure & manipulation |
| Source code aplikasi | `/app/` di container | Audit kerentanan oleh attacker |
| Secret user | Tabel `users.secret` | Informasi pribadi terekspos |

## 4.2 Analisis STRIDE

| Elemen DFD | Threat | Contoh Spesifik di bWAPP |
|---|---|---|
| HTTP Request → sqli_1.php | **T**ampering + **I**nformation Disclosure | SQL Injection via parameter `title` → seluruh tabel movies bocor |
| HTTP Request → xss_get.php | **T**ampering + **I**nformation Disclosure | Reflected XSS via `firstname`/`lastname` → cookie theft |
| HTTP Request → xss_stored_1.php | **T**ampering + **I**nformation Disclosure | Stored XSS via blog entry → persistent attack |
| HTTP Request → insecure_direct_object_ref_1.php | **T**ampering + **E**levation of Privilege | IDOR via `login` parameter → modify other user's secret |
| Login form (ba_insecure_login_1.php) | **S**poofing | Hardcoded credentials (`tonystark/I am Iron Man`) |
| Response Headers | **I**nformation Disclosure | `Server`, `X-Powered-By` membocorkan versi Apache/PHP |
| Session Cookie | **I**nformation Disclosure + **E**levation of Privilege | Cookie tanpa HttpOnly/Secure/SameSite → session hijack |
| phpinfo.php | **I**nformation Disclosure | Full PHP configuration exposure |
| Error messages (sqli_1.php) | **I**nformation Disclosure | `mysql_error()` membantu error-based SQLi |
| Halaman password attacks | **R**epudiation | Tidak ada rate limiting → brute-force tanpa jejak |
| Semua endpoint | **D**enial of Service | *(Tidak diuji — dilarang oleh RoE)* |

## 4.3 Skor DREAD

| Threat | D | R | E | A | D | **Avg** | Prioritas |
|---|---|---|---|---|---|---|---|
| SQL Injection (sqli_1.php) | 9 | 10 | 8 | 10 | 8 | **9.0** | 🔴 Kritis |
| Broken Auth (hardcoded creds) | 10 | 10 | 9 | 10 | 5 | **8.8** | 🔴 Kritis |
| XSS Stored (blog) | 7 | 9 | 7 | 9 | 7 | **7.8** | 🟠 Tinggi |
| IDOR (change secret) | 6 | 9 | 7 | 8 | 6 | **7.2** | 🟠 Tinggi |
| XSS Reflected (GET) | 6 | 9 | 7 | 8 | 8 | **7.6** | 🟠 Tinggi |
| Security Misconfiguration | 5 | 10 | 9 | 7 | 9 | **8.0** | 🟠 Tinggi |
| Sensitive Data Exposure | 7 | 10 | 6 | 8 | 7 | **7.6** | 🟠 Tinggi |

### Justifikasi Singkat
- **SQL Injection (9.0):** Damage kritis (seluruh DB dapat dibaca), mudah direproduksi dan dieksploitasi
- **Broken Auth (8.8):** Damage sangat tinggi (kredensial hardcoded = akses instan), discoverability medium karena hint di-source
- **Security Misconfig (8.0):** Sangat mudah ditemukan (phpinfo + header), membuka jalan ke kerentanan lain

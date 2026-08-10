# 05 — Security Misconfiguration

## Informasi Temuan
- **File:** `phpinfo.php:19`, response headers
- **Kategori OWASP:** A05:2021 — Security Misconfiguration
- **CWE:** CWE-200 (Information Exposure)
- **Security Level:** Semua level

## Deskripsi
Beberapa misconfiguration ditemukan yang membocorkan informasi sensitif tentang environment server:

### 5a. phpinfo() Exposure
```php
// phpinfo.php line 19
phpinfo();
```
Halaman `phpinfo.php` dapat diakses tanpa autentikasi, menampilkan seluruh konfigurasi PHP secara detail.

### 5b. Version Disclosure Headers
```
Server: Apache/2.4.7 (Ubuntu)
X-Powered-By: PHP/5.5.9-1ubuntu4.14
```

### 5c. Verbose Error Messages
```php
// sqli_1.php line 156 - error message yang tidak disembunyikan
die("Error: " . mysql_error());
```

## Proof of Concept

### Akses phpinfo.php
```
GET /phpinfo.php HTTP/1.1
Host: localhost
```
**Hasil:** Halaman penuh PHP info ditampilkan, termasuk:
- PHP Version: 5.5.9-1ubuntu4.14
- Server API: Apache 2.0 Handler
- Loaded modules, konfigurasi paths, environment variables

### Cek Headers
```
curl -I http://localhost/
```
**Hasil:**
```
Server: Apache/2.4.7 (Ubuntu)
X-Powered-By: PHP/5.5.9-1ubuntu4.14
```

## Dampak
- Attacker mengetahui versi Apache & PHP untuk mencari CVE spesifik
- Informasi konfigurasi internal terekspos
- Error messages membantu SQL injection exploitation (error-based)

## CVSS v3.1 (Sementara)
| Metrik | Nilai |
|---|---|
| AV | Network (N) |
| AC | Low (L) |
| PR | None (N) |
| UI | None (N) |
| S | Unchanged (U) |
| C | Low (L) |
| I | None (N) |
| A | None (N) |
| **Vector** | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N |
| **Skor** | **5.3 (Medium)** |

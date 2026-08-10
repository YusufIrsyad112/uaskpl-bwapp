# Rules of Engagement — Kelompok 2 RKS222

**Target:** bWAPP v2.x (buggy web application), container Docker lokal (`bwapp-lab`), diakses via `http://localhost:80`  
**Periode pengujian:** 10 Agustus 2026 s.d. 31 Agustus 2026, sesuai Minggu 1–4 timeline UAS  
**Lingkup:** HANYA container Docker lokal milik kelompok sendiri di mesin lab (`localhost/127.0.0.1`).  
  **Dilarang** mengarahkan teknik apa pun ke domain/IP pihak ketiga.

## Teknik yang Diizinkan
- SQL Injection (GET/POST, Union-based, Blind, Error-based)
- Cross-Site Scripting (Reflected, Stored, DOM-based)
- Insecure Direct Object Reference (IDOR)
- Broken Authentication & Session Management testing
- Security Misconfiguration discovery
- Sensitive Data Exposure analysis (cookie flags, weak hashing, verbose errors)
- Automated scanning dengan OWASP ZAP (sebagai pendukung)
- Manual testing & verification dengan Burp Suite
- Code review & static analysis (Semgrep)

## Teknik yang TIDAK Diizinkan
- Denial of Service (DoS) / stress testing dalam bentuk apa pun
- Social engineering
- Pengujian di luar localhost/lab
- Eksfiltrasi data nyata (data adalah dummy lab — poin ini untuk pembiasaan etika profesional)
- Modifikasi destruktif pada container di luar scope pengujian (factory reset via `reset.php` diperbolehkan)

## Penanggung Jawab
| Peran | Nama | NPM | Kontak |
|---|---|---|---|
| A — Threat Modeling Lead | [nama] | [NPM] | [kontak] |
| B — Web App Security Tester | [nama] | [NPM] | [kontak] |
| C — Secure Code Reviewer & Remediator | [nama] | [NPM] | [kontak] |
| D — Report & Risk Analyst | [nama] | [NPM] | [kontak] |

## Pernyataan
Kami, yang bertanda tangan di bawah ini, menyatakan bahwa seluruh pengujian akan dilakukan sesuai batasan di atas, pada environment lokal/lab milik sendiri, dan tidak akan menyalahgunakan teknik yang dipelajari untuk menyerang sistem pihak ketiga.

| Nama | Tanda Tangan | Tanggal |
|---|---|---|
| | | |
| | | |
| | | |
| | | |

---
*Dokumen ini merupakan bagian dari UAS RKS222 — Keamanan Perangkat Lunak · Politeknik SSN · Semester Genap 2025/2026*

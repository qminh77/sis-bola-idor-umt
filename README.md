# Broken Object Level Authorization (BOLA/IDOR) – UMT Student Information System

**Lỗ hổng nghiêm trọng cho phép sinh viên A đọc toàn bộ dữ liệu của sinh viên B** chỉ bằng token hợp lệ.

- **Severity**: Critical (CVSS v4.0: 9.1)
- **Phạm vi**: Hàng chục endpoint read-only
- **Dữ liệu bị lộ**: PII, học tập, học phí, điểm số, degree plan…
- **Phát hiện**: Black-box/Gray-box, authenticated (read-only)
- **Reporter**: Nguyễn Quốc Minh (2403700068)

**[Xem tài liệu chi tiết →](./docs/index.md)**

![BOLA/IDOR Flow](docs/images/bola-flow.png) <!-- bạn vẽ diagram sau -->

## Quick Links
- [Tóm tắt lỗ hổng](./docs/01-finding-summary.md)
- [Danh sách endpoint bị ảnh hưởng](./docs/02-affected-endpoints.md)
- [Remediation đề xuất](./docs/06-remediation.md)
- [OWASP API Security Top 10 mapping](./docs/07-references.md)

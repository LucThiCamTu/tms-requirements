# TMS - Hệ thống Quản lý Đào tạo (ICTU)

## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)[cite: 14]
- **Thời gian:** 12 tháng[cite: 14]
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)[cite: 14]
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)[cite: 14]

## Cấu trúc quản lý yêu cầu
### Phân cấp yêu cầu
- **NEED:** Milestone (vd: NEED-01: Tự động hóa đăng ký môn)[cite: 14]
- **FEAT:** Label `feature` + Epic issue[cite: 14]
- **UC:** Issue với label `use-case`[cite: 14]
- **SUPL:** Issue với label `non-functional`[cite: 14]

### Trạng thái yêu cầu
| Cột Projects | Ý nghĩa |
| :--- | :--- |
| Backlog | Chưa được ưu tiên cho sprint hiện tại[cite: 14] |
| In Analysis | BA đang phân tích[cite: 14] |
| Specified | Đã có acceptance criteria[cite: 14] |
| In Development | Developer đang code[cite: 14] |
| In Review | QA đang test[cite: 15] |
| Done | Đã hoàn thành, đã merge[cite: 15] |

### Traceability
- Mỗi UC issue chứa task list liên kết đến FEAT và NEED tương ứng.[cite: 15]
- Mỗi PR (Pull Request) phải mention ít nhất 1 issue.[cite: 15]

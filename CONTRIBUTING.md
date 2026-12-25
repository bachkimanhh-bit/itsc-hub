# Đóng góp & Quy trình GitHub (`CONTRIBUTING.md`)

> **Lưu ý bối cảnh dự án:** **ITSC Hub** được thực hiện theo mô hình dự án cá nhân (`bachkimanhh-bit` là người phát triển duy nhất, có AI Coding Agent hỗ trợ). Mọi quy định nhánh, Issue và PR dưới đây được tuân thủ nghiêm túc; riêng bước **review chéo** cần phối hợp với **Mentor hoặc người review được BTC ITSC Commit chấp nhận** (tuyệt đối không tự giả lập review).

## Quy trình GitHub áp dụng

`Issue → Feature Branch → Pull Request → Review → Merge vào main`

- `main` là nhánh ổn định; **không push trực tiếp lên `main`**.
- Mỗi công việc đều bắt đầu từ **Issue** có mục tiêu, phụ thuộc và tiêu chí hoàn thành rõ ràng.
- Tạo branch riêng từ `main` cho từng Issue:
  - Tính năng / công việc mới: `feature/<issue-id>-<mo-ta-ngan>` (chữ thường, không dấu, gạch ngang).
  - Sửa lỗi: `fix/<issue-id>-<mo-ta-ngan>`.
- Commit message rõ ràng theo Conventional Commits: `feat:`, `fix:`, `docs:`, `test:`, `chore:`.
- Mỗi PR phải:
  - Liên kết Issue (`Closes #<số_issue>`).
  - Mô tả thay đổi, cách kiểm tra và kết quả thực tế (không ghi đạt nếu chưa chạy).
  - Đạt kiểm tra CI (`.github/workflows/ci.yml`: `lint`, `typecheck`, `test`, `build`).
- Không tạo PR hình thức, không chia nhỏ vô nghĩa để tăng số lượng PR.
- Đề xuất **Squash and merge** và xóa branch sau khi merge.

## Phối hợp Review chéo (Quy định ITSC Commit)

- Quy định cuộc thi yêu cầu PR phải được review chéo trước khi merge.
- Vì dự án chỉ có 1 thành viên phát triển, tác giả **không tự approve/review** và **không tạo tài khoản/reviewer giả**.
- Cách phối hợp đề xuất:
  1. Mời **Mentor** hoặc **người review được BTC chỉ định** làm Collaborator (hoặc Reviewer) của repo.
  2. Mở PR hoàn chỉnh kèm `git diff` sạch, kết quả chạy test/build và checklist đầy đủ để Mentor/Reviewer kiểm tra và approve trước khi merge vào `main`.

## Checklist trước khi merge

- [ ] Thay đổi đáp ứng tiêu chí hoàn thành của Issue.
- [ ] Tác giả đọc kỹ `git diff` và hiểu rõ toàn bộ code (kể cả phần AI hỗ trợ).
- [ ] Đã kiểm tra Happy path, Validation/Error state, Empty state và Responsive mobile (~375px với UI).
- [ ] Các lệnh `npm run lint`, `npm run typecheck`, `npm test`, `npm run build` đều đạt.
- [ ] Không chứa secret, `.env.local`, `GEMINI_API_KEY`, `SUPABASE_SERVICE_ROLE_KEY` hoặc dữ liệu cá nhân thật.
- [ ] Tài liệu (`README.md`, `docs/design.md`) được cập nhật khi thay đổi cấu trúc/cách chạy.
- [ ] Đã có approval từ Mentor / người review được BTC chấp nhận (nếu đã được cấp quyền phối hợp).

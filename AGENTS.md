# AGENTS.md — Hướng dẫn cho AI Coding Assistant (ITSC Hub)

File này định nghĩa ngữ cảnh, kiến trúc và quy tắc bắt buộc cho AI coding agent đồng hành phát triển dự án **ITSC Hub – Trợ lý Workshop (Trước – Trong – Sau)** trong cuộc thi **ITSC Commit** (CLB ITSC, FPT University Đà Nẵng).

## 1. Mô hình phát triển & Phạm vi MVP
- **Mô hình:** Dự án cá nhân, một người phát triển chính (`bachkimanhh-bit`), AI Coding Agent hỗ trợ theo từng giai đoạn và từng Issue đã được phê duyệt.
- **Tech Challenge:** AI Integration.
- **MVP tối đa 3 tính năng (không tự ý mở rộng):**
  1. **Knowledge Hub:** Quản lý, tìm kiếm tài liệu và AI hỏi đáp dựa trên kho tài liệu nội bộ.
  2. **Workshop Operations:** HelpQueue, AI/Host hỗ trợ, quản lý ticket, điểm danh và feedback.
  3. **Recap Studio:** AI tổng hợp tài liệu, câu hỏi và feedback thành bản nháp recap.

## 2. Ngữ cảnh & Tech Stack cố định
- **Framework:** Next.js 15 (App Router, thư mục `src/app/`), TypeScript (`strict: true`).
- **UI:** Tailwind CSS + `shadcn/ui` (`src/components/ui/`, dùng `cn()` từ `@/lib/utils`) + icon `lucide-react`.
- **Backend / Database:** Supabase (`@supabase/supabase-js` & `@supabase/ssr`).
  - Browser / Client Component (`"use client"`): dùng `createClient()` từ `@/lib/supabase/client`.
  - Server Component / Route Handler: dùng `await createClient()` từ `@/lib/supabase/server`.
- **AI Integration:** Google Gemini API gọi từ phía Server / Route Handlers (`src/lib/ai/`, `src/app/api/`).
- **Hosting:** Vercel.

## 3. Quy tắc bắt buộc (Không được vi phạm)
1. **Giữ phạm vi theo từng Issue:** Chỉ sửa các file liên quan trực tiếp đến Issue hiện tại. Không triển khai nhiều giai đoạn cùng lúc hoặc tự đổi đề tài.
2. **Bảo mật Supabase, Gemini & Secret:**
   - **Tuyệt đối không** dùng hoặc expose `SUPABASE_SERVICE_ROLE_KEY` hay `GEMINI_API_KEY` ở phía client (`"use client"`, tiền tố `NEXT_PUBLIC_`) hoặc commit vào git.
   - Mọi bảng trong `supabase/schema.sql` phải cấu hình **Row Level Security (RLS)** phù hợp.
   - Không hardcode dữ liệu chính hoặc API key; giữ app không crash nếu `.env.local` chưa cấu hình (dùng `isSupabaseConfigured()` và kiểm tra biến môi trường AI an toàn).
   - Dùng dữ liệu mẫu, không sử dụng dữ liệu cá nhân thật.
3. **Quy ước Next.js App Router & Code Style:**
   - Mặc định ưu tiên Server Components; chỉ thêm `"use client"` khi component cần state, event handler hoặc browser API.
   - Dùng path alias `@/*` (trỏ tới `./src/*`), không dùng đường dẫn tương đối `../../../` dài dòng.
   - Không tự cài thêm UI library khác (MUI, AntD...) khi đã dùng `shadcn/ui`.
   - Ưu tiên code đơn giản, dễ đọc, dễ giải thích, phù hợp trình độ sinh viên.
4. **Quy ước GitHub Workflow:**
   - Luồng chuẩn: `Issue → Feature Branch → Pull Request → Review → Merge vào main`.
   - **Không push trực tiếp lên `main`**. Nhánh: `feature/<ten>` hoặc `fix/<ten>` (gắn với Issue). Commit: `feat:`, `fix:`, `docs:`, `test:`, `chore:`.
   - Không tạo reviewer giả, không tự giả lập review chéo, không tạo PR hình thức.

## 4. Quy trình AI phải làm khi nhận 1 nhiệm vụ
1. **Đọc ngữ cảnh trước khi code:** Đọc `AGENTS.md`, `docs/design.md` (routes, schema Supabase, UI tokens) và `src/types/database.ts`.
2. **Đọc Skill tương ứng** trong `.agent/skills/`:
   - Làm tính năng / sửa lỗi → `.agent/skills/issue-to-pr/SKILL.md`.
   - Review PR → `.agent/skills/vibe-code-review/SKILL.md`.
   - Chuẩn bị demo / deploy Vercel → `.agent/skills/demo-readiness/SKILL.md`.
3. **Kiểm tra đủ 3 trạng thái UI:** Thành công (Happy path), Lỗi / nhập thiếu (Validation & Error state), Trống / Mobile (Empty state & Responsive 375px).
4. **Chạy lệnh xác nhận trước khi kết thúc:**
   - `npm run lint`
   - `npm run typecheck`
   - `npm test`
   - `npm run build`
5. **Báo cáo rõ ràng sau mỗi công việc:** Liệt kê file đã thay đổi, cách kiểm thử, kết quả thực tế và giải thích ngắn gọn 3 ý: *Dữ liệu vào ở đâu? Đoạn nào xử lý? Khi lỗi thì người dùng thấy gì?*

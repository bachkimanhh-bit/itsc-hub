# ITSC Hub — Trợ lý Workshop (Trước – Trong – Sau)

> **Cuộc thi:** ITSC Commit · CLB ITSC · FPT University Đà Nẵng  
> **Tech Challenge:** AI Integration  
> **Trạng thái hiện tại:** Đã khởi tạo repository và khung dự án (chưa triển khai code tính năng).

---

## 1. Giới thiệu & Vấn đề giải quyết

Trong các buổi workshop kỹ thuật tại CLB (ITSC), Ban tổ chức, Mentor và người tham dự thường gặp gián đoạn ở cả 3 giai đoạn:
- **Trước workshop:** Tài liệu, slide, link cài đặt môi trường phân tán ở nhiều nơi; người tham gia khó tìm lại nhanh hoặc hỏi đáp trước giờ học.
- **Trong workshop:** Người tham gia gặp lỗi cài đặt/thực hành nhưng câu hỏi dồn về Host/Mentor cùng lúc, khó theo dõi thứ tự hỗ trợ (HelpQueue), đồng thời điểm danh và thu nhận phản hồi nhanh còn rời rạc.
- **Sau workshop:** Host/BTC mất nhiều thời gian tổng hợp lại tài liệu, câu hỏi thường gặp và feedback để viết bài recap chia sẻ lại cho thành viên.

**ITSC Hub** giải quyết bài toán này bằng một web app tập trung, xuyên suốt vòng đời workshop **(Trước – Trong – Sau)**, tích hợp AI hỗ trợ hỏi đáp theo tài liệu nội bộ, trợ giúp xử lý ticket và tự động tạo bản nháp recap.

---

## 2. Nhóm người dùng

- **Người tham gia workshop (Attendees):** Xem/tìm tài liệu trước và trong buổi học, hỏi AI dựa trên tài liệu nội bộ, gửi yêu cầu hỗ trợ vào HelpQueue, điểm danh và gửi feedback.
- **Host / Mentor / Ban tổ chức CLB (Organizers):** Quản lý tài liệu workshop, theo dõi và xử lý HelpQueue/ticket (có AI gợi ý hỗ trợ), xem thống kê điểm danh/feedback và tạo bản nháp recap sau workshop.

---

## 3. Ba tính năng MVP

1. **Knowledge Hub (Trước & Trong workshop):**
   - Quản lý danh sách tài liệu, phân loại theo chủ đề/metadata.
   - Tìm kiếm, lọc tài liệu nhanh và tích hợp AI hỏi đáp dựa trên kho tài liệu nội bộ.
2. **Workshop Operations (Trong workshop):**
   - Hàng đợi hỗ trợ (**HelpQueue**), tạo và cập nhật trạng thái ticket (`open`, `in_progress`, `resolved`...).
   - AI/Host gợi ý hỗ trợ xử lý câu hỏi thường gặp, ghi nhận điểm danh và thu thập feedback.
3. **Recap Studio (Sau workshop):**
   - Tổng hợp dữ liệu từ tài liệu, các câu hỏi/ticket nổi bật và feedback.
   - Dùng AI tạo bản nháp recap có cấu trúc, cho phép chỉnh sửa trực tiếp và sao chép nhanh.

---

## 4. Tech Challenge: AI Integration

- Tích hợp **Google Gemini API** (gọi hoàn toàn ở phía Server / Next.js Route Handlers, không lộ key ra client) cho 3 điểm chạm chính:
  1. **RAG / Hỏi đáp theo tài liệu nội bộ** trong Knowledge Hub (trả lời bám sát ngữ cảnh tài liệu đã lưu, có kiểm soát khi thiếu dữ liệu).
  2. **AI gợi ý hỗ trợ** cho ticket trong HelpQueue ở Workshop Operations.
  3. **AI tổng hợp bản nháp Recap** từ dữ liệu tài liệu, câu hỏi và feedback ở Recap Studio.
- Đảm bảo an toàn hệ thống: xử lý lỗi gọi API/timeout mượt mà, không crash app khi thiếu khóa cấu hình, kiểm soát dữ liệu đầu vào và sử dụng dữ liệu mẫu (không dùng dữ liệu cá nhân thật).

---

## 5. Tech Stack & Cấu trúc dự án

### Tech Stack
- **Frontend:** Next.js 15 (App Router), TypeScript (`strict: true`), Tailwind CSS, `shadcn/ui`, `lucide-react`
- **Backend / API:** Next.js Route Handlers (`src/app/api/`)
- **Database:** Supabase (PostgreSQL, `@supabase/supabase-js`, `@supabase/ssr`, Row Level Security)
- **AI Integration:** Google Gemini API (server-side)
- **CI/CD & Hosting:** GitHub Actions (`.github/workflows/ci.yml`), Vercel

### Cấu trúc thư mục

```text
itsc-hub/
├── README.md                          # Tài liệu tổng quan dự án
├── CONTRIBUTING.md                    # Quy trình GitHub & hướng dẫn đóng góp
├── AGENTS.md                          # Ngữ cảnh & quy tắc bắt buộc cho AI Coding Agent
├── components.json                    # Cấu hình shadcn/ui
├── package.json                       # Scripts: dev, build, lint, typecheck, test
├── tsconfig.json                      # Cấu hình TypeScript
├── next.config.ts                     # Cấu hình Next.js
├── tailwind.config.ts                 # Cấu hình Tailwind CSS
├── .env.example                       # Mẫu biến môi trường (Supabase + Gemini)
├── .gitignore                         # Loại trừ .env*, node_modules, .next...
├── .github/
│   ├── workflows/ci.yml               # CI tự động chạy lint, typecheck, test, build
│   ├── pull_request_template.md       # Mẫu Pull Request chuẩn của dự án
│   └── ISSUE_TEMPLATE/
│       ├── task.md                    # Mẫu Issue Task theo giai đoạn/module
│       ├── feature.yml                # Mẫu Issue Feature
│       └── bug.yml                    # Mẫu Issue Bug
├── docs/
│   ├── design.md                      # Đặc tả kiến trúc, routes, schema DB & UI tokens
│   └── team-progress.md               # Bảng theo dõi tiến độ theo 8 giai đoạn
├── supabase/
│   └── schema.sql                     # Lược đồ SQL & RLS policies trên Supabase
├── src/
│   ├── app/                           # Frontend pages (App Router) & Backend API routes
│   │   ├── api/health/route.ts        # API health check khởi đầu
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/                    # UI components (shadcn/ui & module components)
│   │   └── ui/button.tsx
│   ├── lib/
│   │   ├── ai/                        # Module AI / RAG / Gemini phía server (sẽ triển khai ở Giai đoạn 5)
│   │   ├── supabase/                  # Supabase client (browser & server)
│   │   └── utils.ts                   # Tiện ích dùng chung (cn...)
│   └── types/
│       └── database.ts                # Kiểu TypeScript cho dữ liệu & schema Supabase
└── tests/
    └── smoke.test.mjs                 # Smoke test cấu trúc repo (`npm test`)
```

---

## 6. Hướng dẫn chạy local

**Yêu cầu:** Node.js **22+** (khớp với môi trường CI) và npm.

```powershell
# 1. Clone repository
git clone https://github.com/bachkimanhh-bit/itsc-hub.git
cd itsc-hub

# 2. Cài đặt dependencies
npm install

# 3. Tạo file biến môi trường local
Copy-Item .env.example .env.local
# Mở .env.local và điền các giá trị cấu hình Supabase + Gemini API key

# 4. Chạy môi trường phát triển
npm run dev
```

Mở trình duyệt tại `http://localhost:3000`.

**Các lệnh kiểm tra chất lượng code trước khi mở PR:**

```powershell
npm run lint
npm run typecheck
npm test
npm run build
```

---

## 7. Biến môi trường

Xem chi tiết tại [`.env.example`](.env.example). Tuyệt đối không commit `.env.local` hoặc key thật lên GitHub.

| Biến | Phạm vi | Mô tả |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Client & Server | URL của project Supabase |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Client & Server | Anon public key của Supabase |
| `GEMINI_API_KEY` | **Chỉ Server** | API key của Google Gemini (không gắn `NEXT_PUBLIC_`) |

---

## 8. Người thực hiện & Quy trình làm việc

- **Mô hình:** Dự án cá nhân — 1 thành viên phát triển chính:
  - **GitHub:** [`bachkimanhh-bit`](https://github.com/bachkimanhh-bit)
- **Quy trình GitHub:** `Issue → Feature Branch → Pull Request → Review → Merge vào main`.
- **Lưu ý quy chế review chéo:** Cuộc thi ITSC Commit yêu cầu PR được review chéo trước khi merge. Do dự án thực hiện cá nhân, tác giả **không tự giả lập review** và sẽ phối hợp với **Mentor / người review được BTC chấp nhận** để thực hiện review hợp lệ.

---

## 9. Link deploy

- **URL công khai (Vercel):** *Chưa deploy — dự kiến thực hiện ở Giai đoạn 8 sau khi hoàn thiện và kiểm thử MVP.*

---

## 10. Nguồn thư viện & Template

- **Starter Pack chính thức:** [`ITSC-PRJ/itsc-commit-template`](https://github.com/ITSC-PRJ/itsc-commit-template) (CLB ITSC — FPT University Đà Nẵng).
- **Framework & Thư viện:** [Next.js](https://nextjs.org/), [React](https://react.dev/), [TypeScript](https://www.typescriptlang.org/), [Tailwind CSS](https://tailwindcss.com/), [shadcn/ui](https://ui.shadcn.com/), [Lucide Icons](https://lucide.dev/), [Supabase](https://supabase.com/), [Google Gemini API](https://ai.google.dev/).

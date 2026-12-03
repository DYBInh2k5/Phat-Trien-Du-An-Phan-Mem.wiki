# Kiến trúc Hệ thống (Clean Architecture)

## 1. Cấu trúc phân chia theo thành viên (`members/`)
- `members/member1_UXUI_Frontend/`: Tài liệu UI/UX & hướng dẫn thiết kế giao diện.
- `members/member2_Frontend/`: Ứng dụng **React + Vite + Tailwind CSS** (giao diện Học sinh, Phụ huynh, Giáo viên, Ban Giám Hiệu).
- `members/member3_Backend_DB/school-management-nodejs/`: **Node.js + Express + PostgreSQL** theo Clean Architecture (`controllers`, `services`, `repositories`, `routes`, `middlewares`).
- `members/member4_Logic_Security/`: Nghiệp vụ tính điểm **Thông tư 22**, phân quyền RBAC, bảo mật JWT.
- `members/member5_Modules_QA/`: Bộ kiểm thử tự động QA (`unitTestingSuite.test.js`, `gapDetection.test.js`, Cypress E2E).

## 2. Cơ sở dữ liệu tập trung
- Toàn bộ lược đồ PostgreSQL (v1 `public` + v2 `v2_enterprise`) được quản lý tại **1 tệp duy nhất**: `database/schema.sql`.

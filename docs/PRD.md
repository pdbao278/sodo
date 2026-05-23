# Product Requirements Document (PRD)
## MindSynthesize — Web Platform Sơ Đồ Tư Duy (Core + Backend Version)

---

| Trường | Nội dung |
|---|---|
| **Tên sản phẩm** | MindSynthesize |
| **Phiên bản PRD** | v1.3 |
| **Ngày tạo** | 2026-05-23 |
| **Cập nhật lần cuối** | 2026-05-23 |
| **Product Owner** | Quan Nguyen |
| **Trạng thái** | Draft → In Review |
| **Chu kỳ SDLC** | Requirement → Design → Development → QA → Deploy |

---

## Mục lục

1. [Tóm tắt sản phẩm](#1-tóm-tắt-sản-phẩm)
2. [Bối cảnh và vấn đề](#2-bối-cảnh-và-vấn-đề)
3. [Mục tiêu và Success Metrics](#3-mục-tiêu-và-success-metrics)
4. [Người dùng mục tiêu](#4-người-dùng-mục-tiêu)
5. [Scope — In Scope / Out of Scope](#5-scope--in-scope--out-of-scope)
6. [Non-Goals](#6-non-goals-anti-goals)
7. [Functional Requirements](#7-functional-requirements)
8. [Non-Functional Requirements](#8-non-functional-requirements)
9. [User Stories và Acceptance Criteria](#9-user-stories-và-acceptance-criteria)
10. [Edge Cases và Error States](#10-edge-cases-và-error-states)
11. [Dependencies và Constraints](#11-dependencies-và-constraints)
12. [UX Design Notes](#12-ux-design-notes)
13. [Tech Stack đề xuất](#13-tech-stack-đề-xuất)
14. [Timeline và Milestones](#14-timeline-và-milestones)
15. [Change Log](#15-change-log)

---

## 1. Tóm tắt sản phẩm

MindSynthesize là một ứng dụng web sơ đồ tư duy tối giản, tập trung vào trải nghiệm trực quan cốt lõi với khả năng lưu trữ dữ liệu đám mây đáng tin cậy. Sản phẩm tập trung vào 4 tính năng cốt lõi duy nhất: Quản lý cây thư mục, Thao tác Node (CRUD), Kéo thả di chuyển (Drag & Drop), và Liên kết Node (Node Connections / Edges).

Dữ liệu của người dùng (bao gồm cây thư mục, sơ đồ tư duy, các node và liên kết) sẽ được lưu trữ đồng bộ và bảo mật trên môi trường Backend đám mây sử dụng cơ sở dữ liệu serverless **Neon DB (PostgreSQL)**, thay vì chỉ lưu trữ cục bộ tạm thời.

---

## 2. Bối cảnh và vấn đề

### 2.1 Vấn đề hiện tại
- **Thiếu cấu trúc lưu trữ phân cấp:** Người dùng khó tổ chức các ý tưởng lớn thành các sơ đồ tư duy con theo cấu trúc cây thư mục rõ ràng.
- **Thao tác vẽ thủ công phức tạp:** Các công cụ hiện tại quá phức tạp cho việc tạo, liên kết node và di chuyển sắp xếp layout nhanh.
- **Rủi ro mất dữ liệu khi lưu local:** Lưu trữ thuần localStorage/IndexedDB rất dễ bị mất khi người dùng xóa cache trình duyệt hoặc chuyển đổi thiết bị.

### 2.2 Giải pháp từ MindSynthesize
Tập trung xây dựng 4 trụ cột cốt lõi kết hợp với Backend lưu trữ bền vững:
1. **Cây thư mục phân cấp:** Tổ chức khoa học các sơ đồ tư duy.
2. **Thao tác Node nhanh chóng (CRUD):** Tạo, đọc, sửa, xóa node mượt mà, tiện lợi.
3. **Kéo thả tự do (Drag & Drop):** Sắp xếp vị trí các node trực quan trên canvas.
4. **Liên kết Node chặt chẽ (Node Connection):** Tạo mối quan hệ giữa các ý tưởng dễ dàng.
5. **Backend đáng tin cậy:** Lưu trữ dữ liệu lâu dài trên cơ sở dữ liệu đám mây **Neon DB (PostgreSQL)**.

---

## 3. Mục tiêu và Success Metrics

### 3.1 Mục tiêu kinh doanh & sản phẩm
- Ra mắt phiên bản MVP siêu gọn nhẹ tích hợp sẵn Backend và Database để lưu trữ dữ liệu sơ đồ tư duy lâu dài cho người dùng.
- Đạt hiệu năng tối đa: Canvas phản hồi mượt mà ở mức 60 FPS, độ trễ kéo thả và kết nối cực thấp. Các thao tác đồng bộ database diễn ra ngầm (asynchronous) để tránh chặn luồng giao diện (Optimistic UI).

### 3.2 Success Metrics
- Tốc độ tạo và liên kết node cốt lõi trên giao diện: ≤ 0.5 giây (Sử dụng Optimistic UI).
- Thời gian đồng bộ API/Database cho mỗi thay đổi: < 300ms.
- Thời gian tải cây thư mục và canvas sơ đồ từ database: < 1 giây.

---

## 4. Người dùng mục tiêu

- **Học sinh, sinh viên & Nhà nghiên cứu:** Cần một không gian đơn giản để tổ chức ý tưởng, phân cấp tài liệu theo thư mục và kết nối các khái niệm mà không lo bị mất dữ liệu khi reset máy.
- **Project Planner / Developer:** Brainstorm cấu trúc dự án, sơ đồ luồng ý tưởng và tổ chức chúng trong các thư mục dự án riêng biệt, có thể truy cập lại từ nhiều thiết bị khác nhau.

---

## 5. Scope — In Scope / Out of Scope

### 5.1 In Scope (MVP Core Focus)
- **Cây thư mục (Folder Tree):** Quản lý, tạo mới, đổi tên, xóa thư mục và lưu trữ danh sách sơ đồ tư duy (mind maps) phân cấp bên trong sidebar trái. Dữ liệu lưu trên database.
- **CRUD Node:**
  - Tạo mới node (Double-click trên canvas hoặc nhấn Tab từ node đang chọn để tạo node con).
  - Chỉnh sửa văn bản (Text/Title) trực tiếp (inline) trên node.
  - Xem thông tin node.
  - Xóa node (chọn node và nhấn Delete).
- **Kéo thả node (Drag & Drop):** Di chuyển node tự do trên canvas, cập nhật vị trí thời gian thực và đồng bộ tọa độ lên database.
- **Liên kết node (Node Connection):** Kết nối các node bằng đường nối mềm mại (edges) và lưu trữ liên kết trên database.
- **Backend & Database:** Xây dựng các API Routes (REST API) kết nối trực tiếp đến **Neon DB (PostgreSQL)** để thực hiện các thao tác CRUD dữ liệu cây thư mục, maps, nodes và edges.

### 5.2 Out of Scope
- Canvas vô hạn nâng cao (Mini-map, zoom/pan tự do quá lớn).
- Định dạng kiểu dáng node phức tạp (Thay đổi font size, custom icon, border radius, styling panel riêng biệt).
- Thu gọn/mở rộng nhánh (Collapse/Expand).
- Thư viện node mẫu (Node Library) & Template.
- Thanh công cụ Floating Toolbar phức tạp.
- Xuất bản/Export nâng cao (PNG, PDF, JSON).
- Đăng nhập/Đăng ký (Authentication) nâng cao - Trong MVP, hệ thống sẽ tự động gán một `Session ID` / `Anonymous User ID` lưu ở local để phân biệt dữ liệu của từng thiết bị trên database, giúp người dùng mở app là dùng ngay không cần đăng nhập.

---

## 6. Non-Goals (Anti-Goals)
- Không xây dựng một công cụ vẽ tự do (whiteboard) đa năng.
- Không hỗ trợ soạn thảo văn bản dài dạng tài liệu.
- Không hỗ trợ cộng tác thời gian thực nhiều người cùng chỉnh sửa (real-time collaboration) trong phiên bản MVP này.

---

## 7. Functional Requirements

### FR-01: Cây Thư Mục (Folder Tree) - Đã kết nối Backend
- Sidebar bên trái hiển thị cấu trúc cây thư mục và danh sách các sơ đồ tư duy phân cấp.
- Người dùng có thể:
  - Tạo mới thư mục, đổi tên thư mục, xóa thư mục.
  - Tạo mới sơ đồ tư duy (mind map) bên trong thư mục.
- Mọi thay đổi về cấu trúc cây thư mục phải được gửi qua API để cập nhật tức thời vào Neon DB.

### FR-02: CRUD Node - Đã kết nối Backend
- **Tạo node mới:**
  - Double-click vào một vị trí trống trên canvas để tạo node gốc tự do.
  - Nhấn `Tab` khi đang chọn một node để tạo nhanh một node con mới được kết nối tự động từ node đó.
  - Node mới sinh ra sẽ lập tức được lưu vào Neon DB thông qua API.
- **Đọc node:** Hiển thị văn bản đầy đủ trên node lấy từ database.
- **Cập nhật node:** Double-click vào text của node để chỉnh sửa tiêu đề trực tiếp (inline editing). Dữ liệu văn bản được đồng bộ tức thì lên Neon DB.
- **Xóa node:** Chọn một node và nhấn phím `Delete`. Node và toàn bộ liên kết của nó sẽ bị xóa vĩnh viễn trên database.

### FR-03: Kéo Thả Node (Drag & Drop) - Đã kết nối Backend
- Người dùng kéo thả di chuyển node tự do trên canvas để sắp xếp bố cục.
- Khi di chuyển node, các đường kết nối (edges) liên quan phải tự động cập nhật điểm đầu/cuối theo thời gian thực.
- Sau khi người dùng thả chuột (mouseup), tọa độ `x`, `y` mới của node sẽ được cập nhật lên Neon DB thông qua API (sử dụng debounced request hoặc update trực tiếp sau khi thả).

### FR-04: Liên Kết Node (Node Connection) - Đã kết nối Backend
- Cho phép người dùng kết nối node này với node khác:
  - Kéo từ điểm neo kết nối (connection handle) của Node A và thả vào Node B để tạo đường nối (Edge).
  - Tự động tạo liên kết khi dùng phím `Tab` để tạo node con từ node cha.
- Thông tin đường nối (Source ID, Target ID) được lưu trữ vào bảng `edges` trên Neon DB.
- Người dùng có thể chọn đường nối và nhấn `Delete` để xóa liên kết trên database.

---

## 8. Non-Functional Requirements

- **Hiệu năng Canvas:** Hỗ trợ mượt mà lên tới 300 nodes trên canvas cùng lúc mà không bị giật lag (FPS ổn định ở 60fps).
- **Lưu trữ đám mây & Đồng bộ:** Dữ liệu cây thư mục và các node/edges trên canvas được lưu trữ lâu dài trên **Neon DB (PostgreSQL)**.
- **Trải nghiệm tức thì (Optimistic UI):** Áp dụng Optimistic UI trên frontend - cập nhật giao diện người dùng ngay lập tức khi họ thực hiện thao tác (tạo, sửa, xóa, kéo thả) rồi gửi request đồng bộ ngầm đến database, giúp người dùng không cảm nhận thấy độ trễ mạng của Backend.
- **Tính tương thích:** Chạy ổn định trên các trình duyệt hiện đại (Chrome, Edge, Firefox, Safari).

---

## 9. User Stories và Acceptance Criteria

### US-01: Quản lý Cây Thư Mục qua Backend
**Story:** Là một người dùng, tôi muốn tổ chức các sơ đồ tư duy của mình thành các thư mục lưu trên mây để tránh mất mát dữ liệu.
```
Given: Người dùng đang ở giao diện chính, sidebar bên trái hiển thị cây thư mục load từ API
When: Click "+ Thư mục mới" và nhập tên thư mục
Then:
  - Frontend gọi API POST /api/folders
  - Thư mục mới được tạo trong bảng `folders` trên Neon DB
  - Thư mục mới xuất hiện trong cấu trúc cây thư mục ở sidebar

Given: Người dùng chọn một thư mục
When: Click "+ Sơ đồ mới"
Then:
  - Frontend gọi API POST /api/maps
  - Một sơ đồ tư duy mới được tạo trong bảng `maps` trên Neon DB
  - Canvas chính hiển thị sơ đồ trống của sơ đồ mới tạo
```

### US-02: CRUD Node & Đồng bộ Database
**Story:** Là một người dùng, tôi muốn tạo và chỉnh sửa nội dung node để thể hiện ý tưởng và được lưu vĩnh viễn trên database.
```
Given: Người dùng đang xem một sơ đồ tư duy trên canvas
When: Double-click vào khoảng trống trên canvas
Then:
  - Node mới xuất hiện tức thời trên giao diện (Optimistic UI)
  - Hệ thống gửi API POST /api/nodes lên Backend để lưu vào Neon DB

Given: Người dùng đang chọn một node
When: Double-click vào chữ trên node và chỉnh sửa, nhấn Enter
Then:
  - Giao diện cập nhật chữ mới của node
  - Hệ thống gửi API PATCH /api/nodes/:id với tiêu đề mới lên Backend để lưu vào Neon DB

Given: Người dùng chọn một node
When: Nhấn phím Delete
Then:
  - Node và các kết nối liên quan lập tức biến mất khỏi canvas
  - Hệ thống gọi API DELETE /api/nodes/:id để xóa vĩnh viễn node và các liên kết khóa ngoại liên quan trong bảng `edges` trên Neon DB
```

### US-03: Kéo thả di chuyển Node & Lưu tọa độ
**Story:** Là một người dùng, tôi muốn kéo thả các node tự do và lưu lại vị trí của chúng trên cơ sở dữ liệu.
```
Given: Người dùng hover chuột vào một node
When: Nhấn giữ chuột trái và kéo node đến vị trí mới
Then:
  - Node di chuyển theo con trỏ chuột thời gian thực
  - Tất cả đường kết nối liên quan tự động cập nhật vị trí uốn lượn
When: Thả chuột (mouseup)
Then:
  - Node đứng yên ở vị trí mới
  - Hệ thống gửi API PATCH /api/nodes/:id cập nhật tọa độ `x`, `y` mới lên Backend và lưu vào Neon DB
```

### US-04: Liên kết các Node qua Database
**Story:** Là một người dùng, tôi muốn liên kết các node với nhau và lưu trữ mối liên kết đó trên Neon DB.
```
Given: Người dùng đang có Node A và Node B trên canvas
When: Kéo từ handle kết nối ở cạnh của Node A sang thả vào Node B
Then:
  - Một đường nối (edge) xuất hiện nối liền Node A và Node B trên giao diện
  - Hệ thống gửi API POST /api/edges để lưu thông tin nối vào bảng `edges` trên Neon DB

Given: Người dùng chọn một node A
When: Nhấn phím Tab
Then:
  - Một Node B (con) mới tự động sinh ra bên cạnh
  - Một đường nối tự động nối liền Node A và Node B
  - Hệ thống gửi API đồng thời để lưu cả Node B và Edge nối này vào Neon DB
```

---

## 10. Edge Cases và Error States

- **Mất kết nối mạng tạm thời:** Nếu API đồng bộ thất bại do lỗi mạng, hiển thị một icon cảnh báo nhỏ "Chưa thể đồng bộ" và tạm lưu thay đổi vào hàng đợi (queue) ở frontend để thử lại (retry) khi mạng ổn định trở lại.
- **Node bị kéo đè lên nhau (Overlap):** Hệ thống cho phép kéo thả tự do đè lên nhau, người dùng tự sắp xếp theo ý muốn.
- **Xóa node cha:** Khi xóa một node, Backend/Database với cơ chế Cascade Delete sẽ tự động xóa các đường kết nối đi và đến node đó trong bảng `edges` trên Neon DB.

---

## 11. Dependencies và Constraints

- **React Flow (@xyflow/react):** Công cụ chính xử lý canvas, node, edge, drag & drop trên frontend.
- **Zustand:** Quản lý state của cây thư mục và các node/edges trên canvas ở client-side.
- **Neon DB (PostgreSQL):** Cơ sở dữ liệu serverless SQL đám mây chính để lưu trữ lâu dài.
- **Prisma ORM:** Công cụ ORM giúp định nghĩa schema, thực hiện migrations và tương tác trực quan với Neon DB từ backend API.
- **Next.js API Routes:** Đóng vai trò là Backend (Serverless Functions) xử lý các API endpoint nhận dữ liệu từ Client và ghi vào DB.

---

## 12. UX Design Notes

- **Layout tối giản:**
  - Sidebar trái: Hiển thị cây thư mục phân cấp rõ ràng (dạng cây có thể đóng/mở thư mục).
  - Canvas chính: Chiếm phần lớn diện tích màn hình để người dùng tập trung làm việc với các node.
  - Thiết kế node tối giản: Nền trắng, viền xám nhạt tinh tế, chữ đen rõ ràng. Có điểm neo kết nối (handles) nhỏ xuất hiện khi hover.
  - Trạng thái đồng bộ: Hiển thị một badge nhỏ ở góc trên phải "Đã đồng bộ mây" (Cloud Synced) hoặc trạng thái "Đang lưu..." giúp người dùng an tâm.

---

## 13. Tech Stack đề xuất

- **Frontend:** Next.js (App Router) + TypeScript
- **Canvas/Flow Engine:** React Flow (@xyflow/react)
- **Backend:** Next.js API Routes (Serverless endpoints)
- **Database:** Neon DB (Serverless PostgreSQL)
- **ORM:** Prisma ORM
- **Styling:** Tailwind CSS + Vanilla CSS
- **State & Sync:** Zustand + Fetch/Axios APIs

### Database Schema (Prisma / PostgreSQL)
```prisma
// Schema cho database PostgreSQL trên Neon DB

model Folder {
  id        String   @id @default(uuid())
  name      String
  userId    String   @default("anonymous_user") // Phân biệt các thiết bị/user ẩn danh
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  maps      Map[]

  @@map("folders")
}

model Map {
  id        String   @id @default(uuid())
  folderId  String
  title     String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  folder    Folder   @relation(fields: [folderId], references: [id], onDelete: Cascade)
  nodes     Node[]
  edges     Edge[]

  @@map("maps")
}

model Node {
  id        String   @id @default(uuid())
  mapId     String
  title     String   @default("New Node")
  x         Float
  y         Float
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  map       Map      @relation(fields: [mapId], references: [id], onDelete: Cascade)

  @@map("nodes")
}

model Edge {
  id         String   @id @default(uuid())
  mapId      String
  sourceNode String
  targetNode String
  createdAt  DateTime @default(now())
  map        Map      @relation(fields: [mapId], references: [id], onDelete: Cascade)

  @@map("edges")
}
```

---

## 14. Timeline và Milestones

- **W1 (Milestone 1 - Setup & DB):** Khởi tạo dự án Next.js, cấu hình kết nối database **Neon DB (PostgreSQL)** thông qua **Prisma ORM**. Xây dựng schema database và chạy migration.
- **W2 (Milestone 2 - Folder Tree & Backend API):** Phát triển các API CRUD cho thư mục và map. Xây dựng giao diện cây thư mục ở sidebar trái, tích hợp gọi API để hiển thị danh sách folder/map thời gian thực.
- **W3 (Milestone 3 - Canvas & Node CRUD API):** Tích hợp canvas React Flow. Xây dựng các API cho Node CRUD. Triển khai tính năng double-click tạo node, sửa text inline, và phím Delete để xóa node đồng bộ trực tiếp lên Neon DB.
- **W4 (Milestone 4 - Drag & Drop, Edges & Polish):** Triển khai API cho Edge (liên kết node). Hoàn thiện tính năng kéo thả cập nhật tọa độ node và vẽ đường nối đồng bộ database. Tích hợp Optimistic UI để đảm bảo trải nghiệm mượt mà, QA & Deploy lên Vercel.

---

## 15. Change Log

| Phiên bản | Ngày | Người | Nội dung | Lý do |
|---|---|---|---|---|
| v1.0 | 2026-05-23 | Agent | Tạo PRD từ TaskFlow → MindSynthesize. Chuyển đổi toàn bộ domain sang Mind Map. UI tham chiếu Stitch MCP project "Interactive Mind Map Studio". | Yêu cầu từ Product Owner |
| v1.1 | 2026-05-23 | Agent | Bỏ Authentication khỏi MVP. Chuyển sang localStorage/IndexedDB persistence. Bỏ backend (Express, Prisma, Neon). Frontend-only app. Auth + cloud sync chuyển sang V2. Timeline rút ngắn 8→7 tuần. | Yêu cầu từ Product Owner: "chưa cần đăng nhập" |
| v1.2 | 2026-05-23 | Agent | Tinh chỉnh PRD chỉ giữ lại 4 tính năng cốt lõi: CRUD Node, Kéo thả, Liên kết node, Cây thư mục. Loại bỏ tất cả tính năng rườm rà khác. | Yêu cầu từ Product Owner nhằm tối giản hóa MVP |
| v1.3 | 2026-05-23 | Agent | Tích hợp Backend sử dụng **Neon DB (PostgreSQL)** để lưu trữ bền vững dữ liệu cây thư mục, maps, nodes và edges. | Yêu cầu từ Product Owner: "dùng noen db posget làm BE" |

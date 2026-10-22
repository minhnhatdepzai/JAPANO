<div align="center">

# JAPANO

**Nền tảng thương mại điện tử thời trang Nhật Bản với virtual try-on, trợ lý Ori và trải nghiệm du lịch ảnh.**

[![Node](https://img.shields.io/badge/Node-%E2%89%A5%2020-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![Expo](https://img.shields.io/badge/Expo-SDK%2051-000020?logo=expo&logoColor=white)](https://expo.dev)
[![React Native](https://img.shields.io/badge/React%20Native-0.74-61DAFB?logo=react&logoColor=black)](https://reactnative.dev)
[![React](https://img.shields.io/badge/Storefront-React%2019-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![Express](https://img.shields.io/badge/API-Express%204-000000?logo=express&logoColor=white)](https://expressjs.com)
[![Docker](https://img.shields.io/badge/runtime-GHCR-2496ED?logo=docker&logoColor=white)](compose.yaml)

</div>

JAPANO là đồ án thương mại điện tử thời trang lấy cảm hứng từ Nhật Bản. Dự án gồm ứng dụng Android, website mua sắm, trang quản trị và backend dùng chung. Khách có thể mua hàng, hỏi trợ lý Ori, thử trang phục trên ảnh của mình, tạo video ngắn từ kết quả thử đồ và ghép người vào ảnh thật của địa điểm Nhật Bản.

**Phạm vi tài liệu:** kiến trúc được rà lại từ checkout hiện tại ngày 22/10/2026; audit AI/model gần nhất trong tài
liệu là ngày 14/10/2026. Các phép đo giữ nguyên ngày và phạm vi thử nghiệm; dự án vẫn là nghiên cứu/demo, Stripe và
VNPay ở môi trường thử nghiệm.

## Đọc README theo vai trò

README giữ phong cách báo cáo theo ngày của dự án, đồng thời bổ sung bản đồ kiến trúc để người mới hoặc AI chỉ cần
mở repository đã hiểu luồng chính. Các kết quả lịch sử luôn kèm ngày và phạm vi; chúng không tự trở thành trạng thái
runtime hiện tại.

| Bạn là ai? | Nên đọc theo thứ tự | Sau khi đọc cần trả lời được |
| --- | --- | --- |
| Người mới học full-stack | Thành phần → luồng mua hàng → dữ liệu → Docker | request đi đâu, client và backend chia trách nhiệm thế nào |
| Mobile developer | Android → auth → catalog → checkout → try-on | app lưu token/cache ra sao và gọi API nào |
| Web developer | Storefront/BFF → cookie → API → media | vì sao browser không gọi backend/GPU trực tiếp |
| Backend developer | Express → store → MongoDB → domain routes | validation, authorization, tính tiền và persistence nằm ở đâu |
| AI/ML engineer | Body → try-on → Ori → recommender → fine-tuning | model nào chạy, model nào đã train, metric nào chỉ là proxy |
| DevOps/reviewer | Runtime map → Docker → artifact → CI/CD → bằng chứng | image chứa gì, model lấy ở đâu, health khác E2E thế nào |
| Người bảo vệ đồ án | Nhật ký theo ngày → giới hạn → phụ lục hỏi đáp | nói được đóng góp, bằng chứng và phần chưa chứng minh |

> **Mô hình tư duy cho người mới:** JAPANO giống một trung tâm thương mại có phòng thử đồ AI. Mobile, Storefront và
> Admin là ba cửa vào; Express là quầy điều phối; MongoDB là kho nghiệp vụ; FASHN/FLUX là phòng thử đồ; Body worker
> đo tín hiệu từ ảnh; Ori là tư vấn viên đọc catalog hiện hành; GPU arbiter là lịch sử dụng một phòng máy chung.

### Quy ước bằng chứng

- **Đã triển khai**: có code trong repository.
- **Đã kiểm thử**: có test hoặc artifact ghi rõ lệnh và kết quả.
- **Đã kiểm chứng runtime**: có request/output hoặc thao tác thiết bị thật được giữ trong báo cáo theo ngày.
- **Lịch sử**: đúng tại lần đo được ghi, có thể đã thay đổi sau đó.
- **Tùy chọn**: chỉ chạy khi env/model/artifact tương ứng tồn tại.
- **Chưa đo**: không được chuyển thành tỷ lệ production hoặc lời quảng cáo.
- HTTP `200`, health xanh, `modelReady=true` hoặc APK build thành công không tự chứng minh UI, ảnh AI hay chất lượng
  đầu ra đã đúng.

## Mục lục

- [Đọc README theo vai trò](#đọc-readme-theo-vai-trò)
- [Gói ngữ cảnh dành cho AI](#gói-ngữ-cảnh-dành-cho-ai)
- [Thành phần hệ thống](#thành-phần-hệ-thống)
- [Bề mặt sản phẩm và người dùng](#bề-mặt-sản-phẩm-và-người-dùng)
- [Kiến trúc full-stack](#kiến-trúc-full-stack)
- [Luồng tài khoản và phân quyền](#luồng-tài-khoản-và-phân-quyền)
- [Luồng catalog, giỏ hàng, checkout và đơn hàng](#luồng-catalog-giỏ-hàng-checkout-và-đơn-hàng)
- [AI thử đồ: đường đi của một request](#ai-thử-đồ-đường-đi-của-một-request)
- [Computer vision và số đo cơ thể](#computer-vision-và-số-đo-cơ-thể)
- [Chatbot Ori: retrieval, grounding và RAG](#chatbot-ori-retrieval-grounding-và-rag)
- [Hệ gợi ý sản phẩm và hành vi](#hệ-gợi-ý-sản-phẩm-và-hành-vi)
- [Khám phá Nhật Bản và ghép cảnh](#khám-phá-nhật-bản-và-ghép-cảnh)
- [Fine-tuning: model và file bằng chứng](#fine-tuning-model-và-file-bằng-chứng)
- [Vì sao chọn các kỹ thuật này](#vì-sao-chọn-các-kỹ-thuật-này)
- [Dữ liệu và lưu trữ](#dữ-liệu-và-lưu-trữ)
- [Docker, artifact và CI/CD](#docker-artifact-và-cicd)
- [Chạy và kiểm chứng](#chạy-và-kiểm-chứng)
- [Nhật ký kiểm chứng theo ngày](#nhật-ký-kiểm-chứng-theo-ngày)
- [Cấu trúc mã nguồn](#cấu-trúc-mã-nguồn)
- [Thuật ngữ](#thuật-ngữ)
- [Phụ lục kiến thức chuyên sâu](#phụ-lục-kiến-thức-chuyên-sâu)
- [Giới hạn](#giới-hạn)

## Gói ngữ cảnh dành cho AI

Mục này giúp một AI chỉ cần URL GitHub vẫn hiểu phạm vi dự án trước khi phân tích. Nó không thay source code khi AI
thực sự tạo patch, nhưng ngăn các giả định sai thường gặp về database, model và bằng chứng.

### Prompt mẫu khi chỉ gửi link GitHub

```text
Đọc toàn bộ README của repository này trước khi trả lời:
https://github.com/minhnhatdepzai/JAPANO

Coi mục “Gói ngữ cảnh dành cho AI” và “Quy ước bằng chứng” là source of truth.
Phân biệt rõ đã triển khai, tùy chọn, lịch sử, chưa đo và chưa có.
Không gọi prompt, inference tuning, rule, calibration hoặc retrieval là fine-tuning.
Không xem một ảnh 2D không có scale là nguồn số đo cơ thể chính xác.
Không coi health 200 là bằng chứng UI/ảnh/video/model đã đúng.
Trước khi đề xuất sửa, hãy nêu luồng hiện tại, file ảnh hưởng, dữ liệu/migration, test và giới hạn GPU.

Yêu cầu của tôi: <ghi yêu cầu ở đây>.
```

Nếu AI được phép mở thêm file, thứ tự đọc đề xuất là:

1. `README.md` để hiểu phạm vi và trạng thái bằng chứng.
2. `docs/CODEX_PROJECT_MEMORY.md` để xem runtime, blocker và thay đổi theo ngày.
3. Route/client tương ứng trong bảng bản đồ thay đổi phía dưới.
4. Test của domain trước khi đề xuất contract mới.
5. `THIRD_PARTY_NOTICES.md` trước mọi đề xuất dùng dataset/model.

### Danh tính kỹ thuật

| Thuộc tính | Hiện trạng |
| --- | --- |
| Kiểu repository | Monorepo; npm workspaces gồm `backend` và `mobile`; `web` có dependency tree riêng |
| Mobile | Expo SDK 51, React Native 0.74, React 18, Expo Router |
| Storefront | React 19, TypeScript strict, vinext/Cloudflare Worker, BFF same-origin |
| Admin | HTML/CSS/JavaScript thuần, được Express phục vụ |
| Backend | Node ≥20, Express 4, CommonJS, REST API |
| Database chính | MongoDB khi `MONGODB_URI` khả dụng |
| Fallback demo | `backend/data/db.json`; không có cơ chế merge ngược tự động |
| Media | Cloudinary và media/proxy route; preset/cảnh cục bộ theo từng luồng |
| Auth | bcrypt, JWT; Google Sign-In tùy cấu hình; role và ownership middleware |
| Payment | COD, Stripe Test Mode, VNPay Sandbox |
| AI orchestration | Python workers qua HTTP/subprocess, GPU arbiter và job queue Node |
| Try-on | FASHN VTON 1.5 là đường chính; FLUX.2 Klein 4B cho ca đặc biệt |
| Body | YOLOv8n-pose, U2Net, geometry, ANSUR regressors và prior có điều kiện |
| Chat | Luật + catalog grounding; LangGraph/Qwen adapter/Ollama đều tùy chọn |
| Recommender | Ensemble JavaScript + related-product embedding tùy chọn; chưa có NDCG/Recall production |
| Container | Docker Compose host network, GHCR runtime/storefront, NVIDIA Toolkit |
| Artifact lớn | GitHub Release `ai-runtime-2026-10-07`, có manifest SHA-256 |

### Những điều AI không được tự suy đoán

| Giả định sai | Sự thật trong project |
| --- | --- |
| “Mọi request đọc/ghi trực tiếp MongoDB” | Backend giữ một state nghiệp vụ trong process và đồng bộ persistence; giới hạn một process rất quan trọng |
| “Fallback JSON là high availability” | Đây là đường demo; thay đổi khi MongoDB mất kết nối có thể không merge ngược |
| “Ori là vector document RAG” | Ori chủ yếu truy hồi catalog/state có cấu trúc; không có kho chunk tài liệu + vector index + citation từng đoạn |
| “Embedding sản phẩm là retriever chatbot” | Embedding dùng related-product recommendation, không phải nguồn trả lời Ori |
| “FASHN, FLUX và motion đều đã fine-tune trong repo” | Chúng chủ yếu là model inference; fit-LoRA hiện thiếu weight có thể nạp |
| “Ảnh 2D đo được chính xác chiều cao, cân nặng và vòng” | Không có scale/reference thì phải trả thiếu bằng chứng hoặc khoảng rộng |
| “Try-on cần số đo mới chạy” | Body measurement và virtual try-on tách biệt |
| “49/50 API success là 98% ảnh đẹp” | Review lịch sử cho thấy 0/50 giữ đồng thời đúng loại, kết cấu và phom |
| “Hệ gợi ý là LightGCN/Mamba production” | Có expert lấy cảm hứng từ các ý tưởng đó bằng JavaScript, chưa có checkpoint/quy mô/metric production |
| “Docker đã được chứng minh GPU E2E ở mọi máy” | Image/import/HTTP đã kiểm; nguồn host từng thiếu NVIDIA runtime để xác nhận container GPU E2E |
| “Nhiều replica backend chạy an toàn” | Store hiện dựa vào một process; scale ngang cần redesign persistence và transaction |
| “Số sản phẩm, tồn kho, URL public là hằng số” | Đây là runtime data và có thể thay đổi; README không đóng đinh làm sự thật hiện tại |

### Bất biến nghiệp vụ và an toàn

1. Giá, voucher, tồn kho, phí và tổng tiền được tính lại ở server; client không phải nguồn sự thật.
2. Endpoint có dữ liệu cá nhân phải xác minh JWT và ownership hoặc role phù hợp.
3. Câu trả lời Ori về sản phẩm, giá, tồn kho, voucher và đơn phải dựa vào state hiện hành.
4. Product ID do LLM trả về phải qua whitelist và lọc trạng thái public trước khi gửi client.
5. Preset người lớn chỉ đáng tin khi backend tự load asset và xác minh SHA-256; không dùng file client thay preset.
6. Ảnh khách hàng không được ghi vào try-on disk cache; cache chỉ áp dụng preset server đủ điều kiện.
7. Quality gate phải fail closed cho identity, body structure và protected coverage; không dùng overlay giả try-on.
8. Số đo nhập tay hoặc reference object có ưu tiên cao hơn photo prior.
9. Field thiếu bằng chứng được phép `null`; không điền population prior như một phép đo chắc chắn.
10. Bikini/swimwear cần adult gate và không được gợi ý tại địa điểm `modest`.
11. URL background ghép cảnh được resolve từ allowlist HTTPS; không nhận URL tùy ý từ client để tránh SSRF.
12. Một model/job GPU nặng giữ tài nguyên theo arbiter; thay đổi không được chạy song song vô kiểm soát trên 16 GB.
13. Fine-tune claim cần license, optimizer update, checkpoint/adapter hash, reload và disjoint evaluation.
14. Artifact private, customer data, secret, signing key và licensed raw dataset không được đưa vào Git/public image.

### Bản đồ thay đổi dành cho AI

| Muốn sửa | File bắt đầu | File liên quan | Bằng chứng cần có |
| --- | --- | --- | --- |
| Mobile shopping/home | `mobile/app/(tabs)/index.tsx` | API client, catalog route, recommend | Typecheck + device screenshot/request |
| Product/cart/checkout | product/cart/checkout screens | catalog, orders, payments, pricing | Backend tests + client flow |
| Storefront auth/BFF | `web/app/api/[...path]/route.ts` | server session, schemas, auth route | Vitest/typecheck + cookie/origin tests |
| Admin | `admin/` | admin routes, store/state | Role tests + visible browser flow |
| Try-on | `backend/routes/tryon.js` | FASHN service, config, coverage, cache | Unit gates + real input/output image review |
| Body analysis | `backend/body_analysis.py` | service, JS adapter, geometry/evidence | Python tests + labeled image evidence |
| Fit/size advice | `backend/lib/fitAnalysis.js` | body anchors, product variants | Boundary tests + manual-measure precedence |
| Motion | `backend/motion_service.py` | motion quality, try-on route | Valid MP4 + ffprobe + visual review |
| Ori | `backend/lib/chatbot.js` | stylist route, chat graph, adapter | Grounding/auth tests + live catalog queries |
| Recommender | `backend/lib/recommend.js` | interactions, stylist route, embeddings | Offline Recall/NDCG before quality claim |
| Japan scene | scene metadata/compositor | mobile spot data, recommendation route | validator + safe placement + real composite |
| Auth/ownership | auth middleware/routes | every domain route | negative tests for customer/staff/admin |
| Persistence | `backend/lib/store.js` | Mongo adapter, db.json, all writers | Migration + concurrency + failure recovery |
| Docker/artifact | Compose/Dockerfiles | restore script, release manifest | checksum + CPU import + GPU E2E on target |
| Android release | `mobile/app.json` | Gradle signing workflow | signed APK hash + update-install test |

### Câu hỏi AI phải trả lời trước một thay đổi lớn

1. Luồng hiện tại từ client đến database/model/output là gì?
2. State hoặc API contract nào thay đổi và client cũ có còn tương thích không?
3. Quyền user/role/ownership được kiểm ở đâu?
4. Thay đổi có làm client trở thành nguồn giá/tồn kho/tổng tiền không?
5. Dữ liệu cũ, MongoDB và `db.json` cần migration thế nào?
6. Có làm cache ảnh khách hoặc lộ secret/model/license không?
7. Có bỏ qua adult, identity, coverage, insufficient-evidence hoặc GPU gate không?
8. Test CPU nào cần chạy; output ảnh/video/thiết bị nào phải nhìn trực tiếp?
9. Metric nào đo đúng yêu cầu và metric nào chỉ là proxy?
10. Cách rollback code, image, schema, model và artifact là gì?

## Thành phần hệ thống

| Thành phần | Công nghệ và chức năng |
| --- | --- |
| Android | Expo SDK 51, React Native 0.74; mua sắm, try-on, Ori và Khám phá Nhật. Cấu hình hiện tại trong [`mobile/app.json`](mobile/app.json): `1.0.20`, `versionCode 21`. |
| Storefront | React 19/TypeScript trong [`web/`](web), dùng BFF cùng origin để gọi API. Xem [`web/README.md`](web/README.md). |
| Admin | Giao diện HTML/CSS/JavaScript trong [`admin/`](admin), quản lý catalog, đơn, nội dung và dịch vụ. |
| Backend | Express/Node trong [`backend/`](backend), xử lý tài khoản, catalog, thanh toán, đơn, chatbot, GPU queue và quality gate. MongoDB là nguồn dữ liệu chính khi có `MONGODB_URI`. |
| AI workers | Python/PyTorch cho phân tích ảnh, FASHN/FLUX cho try-on và Wan/One-to-All cho motion. [`gpuArbiter.js`](backend/lib/gpuArbiter.js) điều phối GPU. |

```mermaid
flowchart LR
  A[Android] --> API[Express API]
  W[Storefront BFF] --> API
  AD[Admin] --> API
  API --> DB[(MongoDB / giao dịch và catalog)]
  API --> CHAT[Ori / truy hồi dữ liệu]
  API --> BODY[Pose + segmentation]
  API --> VTON[FASHN / FLUX]
  API --> MOTION[Motion worker]
  VTON --> GPU[GPU arbiter]
  MOTION --> GPU
```

Các entry point quan trọng: [`backend/routes/tryon.js`](backend/routes/tryon.js), [`backend/fashn_service.py`](backend/fashn_service.py), [`backend/routes/stylist.js`](backend/routes/stylist.js), [`backend/lib/chatbot.js`](backend/lib/chatbot.js).

## Bề mặt sản phẩm và người dùng

| Bề mặt | Người dùng | Chức năng chính | Nguồn dữ liệu |
| --- | --- | --- | --- |
| Android | Khách hàng | Catalog, wishlist, cart, checkout, đơn, try-on, Ori, Nhật Bản, mục tiêu, loyalty | Express API + cache theo user |
| Storefront | Khách hàng web | Trang chủ, search, catalog, account, cart, checkout, try-on, travel | BFF same-origin → Express |
| Admin | Staff/admin/super-admin | Catalog, đơn, người dùng, payment, content, analytics, service health | Express admin routes |
| Express API | Tất cả client | Auth, domain logic, state, payment, AI orchestration | MongoDB hoặc fallback file |
| AI workers | Backend gọi nội bộ | Body, try-on, motion, chat adapter | Model/artifact cục bộ |

### Mobile

Expo Router ánh xạ file trong `mobile/app/` thành màn hình. Tab chính gồm home, sản phẩm, scan/try-on, wishlist và
tài khoản. Các màn ngoài tab xử lý auth, product detail, cart, checkout, order, payment result, chat, goals,
notifications và Japan exploration. Token nhạy cảm dùng SecureStore; cache UX dùng AsyncStorage và phải tách theo
user sau đăng nhập.

### Storefront

`web/` là project riêng. Browser gọi BFF cùng origin ở `web/app/api/[...path]/route.ts`; JWT nằm trong cookie
`HttpOnly`, mutation kiểm `Origin`, route admin bị chặn tại proxy. React Query quản lý server state; Zod kiểm schema.
Người chưa đăng nhập có thể browse/search; cart, wishlist, checkout, account, Ori và try-on yêu cầu auth.

### Admin

Admin không có build step framework. Express phục vụ HTML/CSS/JavaScript; quyền tăng dần
`customer < staff < admin < super_admin`. Analytics gồm số liệu và scoring/rule; không được gọi mọi biểu đồ là AI.
Dashboard hiện gần thời gian thực bằng polling, không phải WebSocket realtime.

## Kiến trúc full-stack

```mermaid
flowchart TD
  subgraph Clients["Client layer"]
    M["Expo Android"]
    W["React Storefront"]
    A["Web Admin"]
  end
  W --> BFF["Same-origin BFF"]
  BFF --> API["Express API :4100"]
  M --> API
  A --> API
  API --> AUTH["JWT, role, ownership"]
  API --> DOMAIN["Catalog, cart, order, payment, loyalty"]
  DOMAIN --> STORE["In-process state/store"]
  STORE --> DB[("MongoDB")]
  STORE -. fallback .-> JSON["backend/data/db.json"]
  API --> ORI["Ori grounding"]
  API --> RECO["Recommendation ensemble"]
  API --> BODY["Body worker :7863"]
  API --> TRYON["FASHN worker :7862"]
  API --> MOTION["Motion worker :7864"]
  API --> CHAT["Chat adapter :7866"]
  TRYON --> GPU{{"GPU arbiter"}}
  MOTION --> GPU
  CHAT --> GPU
  API --> MEDIA["Cloudinary và local controlled media"]
  API --> PAY["COD, Stripe Test, VNPay Sandbox"]
```

### Ranh giới trách nhiệm

| Lớp | Được quyết định | Không được quyết định |
| --- | --- | --- |
| Mobile/Storefront | Hiển thị, local form state, lựa chọn UX | Giá cuối, stock cuối, voucher hợp lệ, quyền truy cập |
| BFF | Cookie, origin, proxy và response boundary | Business truth hoặc AI result |
| Express route | Validate request, auth, gọi domain/worker, map response | Tự bịa model output khi worker lỗi |
| Domain library | Giá, tồn kho, trạng thái đơn, ranking, policy | UI copy cụ thể theo từng client |
| Store/persistence | Snapshot state, kiểm toàn vẹn, đồng bộ Mongo/file | Chạy nhiều replica an toàn khi chưa redesign |
| Python worker | Inference/CV và artifact kỹ thuật | Quyền user, giá, voucher, đơn hàng |
| Quality gate | Chặn output không đạt policy | Biến ảnh lỗi thành ảnh đạt bằng cách đổi nhãn |

## Luồng tài khoản và phân quyền

```mermaid
sequenceDiagram
  actor U as Người dùng
  participant C as Mobile hoặc Storefront
  participant B as BFF nếu là web
  participant API as Express
  participant Auth as Auth middleware
  participant S as Store
  U->>C: Đăng ký hoặc đăng nhập
  C->>B: Web gửi same-origin request
  B->>API: Forward credentials
  C->>API: Mobile gọi API trực tiếp
  API->>S: Tìm user, verify bcrypt/Google
  API-->>C: JWT hoặc cookie session qua BFF
  U->>C: Gọi tài nguyên bảo vệ
  C->>API: Bearer JWT hoặc BFF forward
  API->>Auth: Xác minh chữ ký và trạng thái user
  Auth->>Auth: Kiểm role và ownership
  Auth-->>API: req.user đã xác minh
  API->>S: Đọc/ghi tài nguyên thuộc user
  API-->>C: JSON hoặc 401/403/404 phù hợp
```

- Password được hash bằng bcrypt; JWT secret nằm ngoài Git.
- Ownership kiểm tài nguyên thuộc chính user; staff/admin chỉ được đi qua nhánh quyền được định nghĩa.
- Một số endpoint cố ý trả 404 thay 403 để không tiết lộ tài nguyên có tồn tại.
- User ID trong request body/query không được tin nếu chưa so với JWT. Đây là điểm cần audit kỹ khi thêm interaction
  hoặc recommendation endpoint.
- Storefront giữ JWT trong cookie `HttpOnly`; mobile dùng secure storage. Token không nên nằm trong URL hay log.

## Luồng catalog, giỏ hàng, checkout và đơn hàng

```mermaid
flowchart TD
  B["Browse/search/filter"] --> P["Chọn product, color, size"]
  P --> V{"Variant còn public và có stock?"}
  V -->|"Không"| E["Báo hết hàng hoặc lựa chọn không hợp lệ"]
  V -->|"Có"| C["Cart thuộc user"]
  C --> A["Chọn address và voucher"]
  A --> R["Server đọc lại product, variant, giá và stock"]
  R --> Q{"Voucher và điều kiện hợp lệ?"}
  Q -->|"Không"| X["422 và lý do"]
  Q -->|"Có"| T["Tính subtotal, discount, shipping, total"]
  T --> O["Tạo order và order items"]
  O --> I["Trừ tồn kho trong update đồng bộ"]
  I --> M{"Payment method"}
  M -->|"COD"| D["Order chờ xử lý"]
  M -->|"Stripe"| S["Stripe Test flow"]
  M -->|"VNPay"| N["VNPay Sandbox flow"]
  S --> Y["Callback/reconcile và cập nhật payment"]
  N --> Y
  D --> L["Timeline, fulfillment, return/refund"]
  Y --> L
```

Backend tính lại mọi số tiền từ state hiện hành. Order giữ snapshot cần thiết để catalog thay đổi không phá lịch sử.
Trạng thái order/payment/return chỉ chuyển theo policy trong domain libraries. Product được ẩn/khôi phục thay vì xóa
cứng để giữ tham chiếu báo cáo và đơn cũ.

### Giới hạn transaction hiện tại

`store.update()` sao chép state, chạy mutator đồng bộ, kiểm toàn vẹn rồi mới thay state. Trong **một process Node**,
cơ chế này cho hành vi all-or-nothing và các test đồng thời đã khóa việc không bán âm stock. Đây không phải MongoDB
ACID transaction. Chạy replica thứ hai sẽ phá giả định tuần tự; hướng production cần direct collection writes,
atomic stock decrement và `withTransaction()` cho order/items/payment.

## AI thử đồ: đường đi của một request

`POST /api/tryon` nhận ảnh người, `productId` hoặc `productIds`, size và tùy chọn. Với `presetId`, backend tự đọc ảnh mẫu và kiểm SHA-256; ảnh do client gửi kèm không được dùng thay ảnh mẫu đã duyệt. Ảnh khách đi qua cổng kiểm tra riêng, gồm kiểm tra tuổi/loại trang phục khi cần. Backend xác nhận sản phẩm và size còn bán, chọn người chính nếu ảnh nhiều người, rồi phân tích pose/vùng người. Phân tích số đo chỉ hỗ trợ tư vấn size; **không có số đo vẫn có thể thử đồ** nếu ảnh qua các cổng try-on.

1. **Chọn vùng sửa ảnh:** YOLOv8n-pose tìm khớp và chủ thể; phân đoạn người và human parsing giúp giới hạn vùng trang phục. Backend chọn ảnh sản phẩm, loại ảnh `flat-lay` hay ảnh người mẫu, và category `tops`/`bottoms`/`one-pieces`.
2. **Sinh ảnh mặc đồ:** đường chính dùng **FASHN VTON 1.5** với ảnh người và garment. Worker mặc định dùng human parsing để giữ tay, chân và tư thế ngoài vùng quần áo. **FLUX.2 Klein 4B** chỉ được gọi cho ca cần đổi pose, sửa độ trung thành trang phục, fit-refine hoặc đường đặc biệt. Kimono/yukata `flat-lay` có đường FLUX đa tham chiếu; bikini hai mảnh dùng hai tham chiếu áo/quần trong một lượt. Một request thường **không** dùng tất cả model.
3. **Quản lý VRAM:** GPU arbiter xếp job try-on, motion và vision/chat. Worker nhả model khác trước khi nạp model lớn. Profile `fast` giảm số bước; fit effect mạnh chỉ chạy khi được yêu cầu hoặc khi pipeline cần phục hồi có kiểm soát.
4. **Quality gate:** backend kiểm danh tính, cấu trúc, pose và độ che phủ ở [`validateTryOnResult`](backend/routes/tryon.js). Ảnh hở vùng được bảo vệ trả `422 COVERAGE_UNSAFE`; nếu không có ảnh đạt, API trả `TRYON_AI_UNAVAILABLE` cùng lý do, **không dán ảnh sản phẩm lên người để giả try-on**. Ảnh khách không được cache kết quả trên đĩa; cache chỉ dùng cho preset máy chủ.

`POST /api/tryon/motion` dùng ảnh kết quả và Wan2.1/One-to-All sinh MP4. Đây là suy luận video, chưa có fine-tune motion trong dự án. “Đưa tôi đến đây” dùng U2Net tách người rồi ghép vào **ảnh thật** của địa điểm theo điểm đặt chân, vùng đất, tỉ lệ và ánh sáng trong [`japanScenes.js`](backend/lib/japanScenes.js). Bước ghép cảnh là compositing, không phải sinh ảnh mới.

Hiệu ứng chật/vừa/rộng được quyết định từ size và dữ kiện có căn cứ trong [`fitAnalysis.js`](backend/lib/fitAnalysis.js); FLUX có thể sửa ảnh đã mặc đồ qua `/fit-refine`. Adapter LoRA fit thử nghiệm hiện **không được nạp mặc định và không có trọng số có thể khôi phục**. Ảnh sản phẩm đang mặc trên người mẫu không dùng làm tham chiếu fit vì model có thể kéo người và bối cảnh tham chiếu vào ảnh khách.

### Sequence chi tiết

```mermaid
sequenceDiagram
  actor U as Người dùng
  participant C as Mobile hoặc Web
  participant API as tryon.js
  participant Store as Catalog/store
  participant Body as Body worker
  participant Arb as GPU arbiter
  participant VTON as FASHN hoặc FLUX
  participant Gate as Quality gate
  U->>C: Chọn ảnh, sản phẩm, màu và size
  C->>API: multipart POST /api/tryon
  API->>API: Auth, upload limit, adult/preset policy
  API->>Store: Đọc product/variant public và stock
  Store-->>API: Garment image và metadata
  API->>Body: Pose, subject, silhouette, evidence
  Body-->>API: Keypoints, crop, measurement status
  API->>API: Chọn category, engine, fit policy
  API->>Arb: Xin GPU slot
  Arb->>VTON: Nạp model phù hợp
  VTON-->>API: Candidate image
  API->>Gate: Identity, structure, pose, coverage
  alt Đạt gate
    Gate-->>API: accepted + warnings có kiểm soát
    API-->>C: Ảnh AI và metadata
  else Không đạt và còn retry hợp lệ
    Gate-->>API: reasons
    API->>VTON: Recovery path có giới hạn
  else Không có candidate an toàn
    API-->>C: 422/TRYON_AI_UNAVAILABLE
  end
```

### Chọn engine

| Tình huống | Engine/đường xử lý | Lý do |
| --- | --- | --- |
| Tops/bottoms/one-piece thông thường | FASHN VTON 1.5 | Model chuyên virtual try-on, giữ phần người ngoài garment tốt hơn |
| Flat-lay khó hoặc cần đa tham chiếu | FLUX.2 Klein 4B | Linh hoạt với reference và chỉnh ảnh |
| Bikini hai mảnh | FLUX multi-reference top + bottom | Tránh ép thành category one-piece |
| Pose/travel pose | Repose/FLUX có kiểm soát | Cần thay pose trước/đồng thời với garment |
| Fit refinement | FLUX base hiện hành | Fit-LoRA không có weight runtime có thể khôi phục |
| Phụ kiện | Pipeline accessory riêng | Không dùng garment VTON cho mọi loại vật thể |

### Cache và quyền riêng tư

- Preset server có manifest SHA-256 và có thể dùng disk cache khi output không mang quality/identity warning.
- Ảnh khách là dữ liệu cá nhân, không đi vào try-on disk cache.
- Thay đổi pipeline phải bump `PIPELINE_VERSION` trong `tryonCache.js`; nếu không, ảnh cache cũ có thể che lỗi mới.
- Output phục vụ client qua route/media contract, không mở toàn bộ thư mục dữ liệu thành public static.
- Log không được ghi raw JWT, secret, payment credential hoặc ảnh base64 đầy đủ.

## Computer vision và số đo cơ thể

| Kỹ thuật | Vai trò | Giới hạn |
| --- | --- | --- |
| YOLOv8n-pose | 17 keypoints, tìm người chính, xác định pose và phần cơ thể bị cắt/che. | Khớp sát mép ảnh hay bị che có thể sai; cần kiểm confidence. |
| U2Net qua `rembg` | Silhouette cho phân tích bề ngang và ghép cảnh Nhật. | Đường viền là người **đang mặc đồ**, không phải vòng cơ thể thật. |
| Hình học + hồi quy ANSUR II | Tỉ lệ vai/eo/hông, ước lượng có điều kiện; vật chuẩn hoặc chiều cao nhập tay giúp quy đổi pixel sang cm. | Ảnh 2D không có scale không xác định chính xác chiều cao/cân nặng/vòng đo. |
| ConvNeXt prior | Tín hiệu phụ có cổng điều kiện cho vài tình huống ảnh cắt/ngồi hoặc vóc dáng rộng. | Không thay số đo thật; báo cáo một số run vẫn là thử nghiệm chưa promoted. |
| ResNet18 ảnh sản phẩm | Classifier nghiên cứu ba lớp `Apparel/Footwear/Accessories`. | Không phải bộ sinh try-on hay bộ đo cơ thể. |

[`body_analysis.py`](backend/body_analysis.py) và [`bodyAnalysis.js`](backend/lib/bodyAnalysis.js) có `estimated`, `partial`, `insufficient_evidence`. Số đo người dùng nhập và vật chuẩn có ưu tiên cao. Khi thiếu scale, ảnh cắt hoặc quần áo quá rộng, trường thiếu bằng chứng có thể là `null`; không được dùng prior dân số hay vòng ngoài trang phục làm số đo chính xác để chốt size. Body measurement và virtual try-on là **hai khả năng tách biệt**. Tài liệu chi tiết: [`docs/README_AI_TRAINING.md`](docs/README_AI_TRAINING.md).

### Luồng phân tích cơ thể

```mermaid
flowchart TD
  I["Ảnh người"] --> D["Decode, orientation và image checks"]
  D --> P["YOLOv8n-pose: 17 keypoints"]
  D --> S["U2Net silhouette"]
  P --> M["Chọn subject chính và pose quality"]
  S --> G["Chiều rộng silhouette theo vùng"]
  M --> E{"Có scale không?"}
  G --> E
  H["Chiều cao nhập tay hoặc reference object"] --> E
  E -->|"Có"| C["Pixel sang cm có điều kiện"]
  E -->|"Không"| R["Tỉ lệ hình học và evidence state"]
  C --> A["ANSUR regressors và uncertainty"]
  R --> A
  X["ConvNeXt prior có gate"] -. tín hiệu phụ .-> A
  A --> Q{"Bằng chứng đủ?"}
  Q -->|"Đủ một phần"| O["partial hoặc estimated + khoảng"]
  Q -->|"Không"| N["insufficient_evidence và null"]
  U["Số đo người dùng nhập"] --> W["Ưu tiên cao nhất khi tư vấn size"]
  O --> W
  N --> W
```

### Thứ tự ưu tiên bằng chứng

1. Số đo người dùng nhập trực tiếp.
2. Ảnh có vật chuẩn hoặc chiều cao đã xác nhận, pose/visibility đủ tốt.
3. Geometry và calibrated regressors với uncertainty rõ.
4. Prior dân số/model ảnh chỉ làm tín hiệu phụ khi gate cho phép.
5. Không đủ bằng chứng thì giữ `null` và yêu cầu thêm dữ liệu.

Silhouette đo đường viền quần áo đang mặc, không phải vòng cơ thể trần. Ảnh cắt đầu/chân, ngồi, nghiêng mạnh, áo
rộng, nhiều người hoặc tay che eo làm uncertainty tăng. Field `usableForSizing=false` phải được tôn trọng ở client;
không lấy một giá trị ước lượng nội bộ để tự chốt size.

### Hợp đồng trạng thái

| Trạng thái | Ý nghĩa | UI nên làm gì |
| --- | --- | --- |
| `estimated` | Có đủ tín hiệu cho ước lượng có khoảng và confidence | Hiển thị khoảng, nguồn và cảnh báo |
| `partial` | Chỉ một số vùng/field có bằng chứng | Hiển thị field có căn cứ; field còn lại để trống |
| `insufficient_evidence` | Không đủ scale/pose/visibility | Yêu cầu ảnh tốt hơn hoặc nhập số đo tay |

Không trạng thái nào là phép đo y tế. Wellness/goal không được chẩn đoán hoặc ép giảm cân; input trẻ em không được
map thẳng vào size người lớn.

## Chatbot Ori: retrieval, grounding và RAG

`POST /api/stylist/chat` gọi [`chatbot.js`](backend/lib/chatbot.js). Đường mặc định nhận diện intent bằng luật tiếng Việt và semantic hashing cục bộ, khớp tên/tag sản phẩm và history gần đây, rồi đọc **state hiện tại** để dựng câu trả lời và `productIds`. Câu tồn kho đi trước nhánh size/giá: backend tính tổng biến thể theo sản phẩm, màu, size; hàng hết trả `0`, tên không có trong catalog bị từ chối. Giá, voucher, đơn và tồn kho lấy từ dữ liệu hiện hành, không ghi vào trọng số LLM.

Khi bật `JAPANO_CHAT_LANGGRAPH=1`, [`chatGraph.js`](backend/lib/chatGraph.js) chạy `analyze_behavior → retrieve_catalog → classify_intent → ground_output`. Bước đầu lấy tương tác hợp lệ của người dùng trong 90 ngày, có trọng số và suy giảm thời gian; bước truy hồi tạo câu từ catalog; Qwen3-4B LoRA **chỉ chọn intent trong whitelist** nếu luật không giải được; bước cuối lọc ID sản phẩm không còn bán, kiểm câu trả lời và tạo link. User ID ở nhánh graph lấy từ JWT đã xác minh. Nếu adapter bận, timeout hoặc không đạt engineering gate, câu trả lời cục bộ vẫn chạy.

Với `JAPANO_OLLAMA_CHAT=1`, nhánh không dùng graph có thể nhờ Ollama lập kế hoạch intent/action cho fallback và viết lại **một số** câu chào/fallback. [`groundedRewriteOrDraft`](backend/routes/stylist.js) loại bản viết lại làm rơi dữ kiện hoặc bịa số tiền. Câu trả lời gắn sản phẩm được bảo vệ khỏi bước viết lại. `informationSources` chỉ có URL khi metadata sản phẩm thực sự có nguồn; không phải mọi câu đều có trích dẫn.

### RAG nằm ở đâu?

Theo nghĩa rộng, Ori có luồng **retrieve → ground → optional generate**: lấy bản ghi catalog/đơn/voucher liên quan từ state, dựng câu chứa dữ kiện, rồi mới cho LLM diễn đạt nếu cấu hình và intent cho phép. Theo nghĩa RAG tài liệu phổ biến, Ori **chưa có** kho tài liệu chia đoạn, vector index, truy hồi embedding và citation cho mỗi đoạn. Sentence-transformer trong [`embeddings.js`](backend/lib/embeddings.js) dùng cho **related-product recommender**, không phải retriever của Ori. [`postTransformer.js`](backend/lib/postTransformer.js) dùng feature hashing để route intent, không phải vector database. Mô tả chính xác là **catalog-grounded retrieval**; không nên gọi đây là hệ thống vector RAG tài liệu hoàn chỉnh.

```mermaid
flowchart LR
  Q[Câu hỏi] --> I[Luật / intent router]
  I --> R[Truy hồi catalog, đơn, voucher, history]
  R --> D[Câu trả lời có dữ kiện + productIds]
  D --> G[Kiểm tra sản phẩm; JWT ở nhánh graph]
  G --> O[Ori trả lời]
  L[Qwen3-4B LoRA tùy chọn] -. intent .-> I
  P[Ollama tùy chọn] -. diễn đạt giới hạn .-> G
```

### Luồng quyết định của Ori

```mermaid
flowchart TD
  Q["Tin nhắn + history + JWT user"] --> N["Chuẩn hóa tiếng Việt"]
  N --> I{"Intent rõ bằng luật?"}
  I -->|"Có"| D["Deterministic intent"]
  I -->|"Không, graph bật"| B["Behavior context 90 ngày"]
  B --> R["Retrieve catalog/state candidates"]
  R --> L["Qwen adapter chọn intent whitelist"]
  I -->|"Không có graph"| F["Local fallback hoặc Ollama planner tùy chọn"]
  D --> X["Domain reply: inventory, price, size, order..."]
  L --> X
  F --> X
  X --> G["Ground vào product/order/voucher hiện hành"]
  G --> V["Lọc product ID public và kiểm facts"]
  V --> O{"Có cho phép rewrite?"}
  O -->|"Có"| W["Ollama rewrite bị kiểm mất dữ kiện/bịa tiền"]
  O -->|"Không"| A["Trả deterministic answer"]
  W --> Z["reply + productIds + sources nếu có"]
  A --> Z
```

### Trách nhiệm của từng kỹ thuật

| Kỹ thuật | Được làm | Không được làm |
| --- | --- | --- |
| Regex/rule/semantic hashing | Route câu rõ, nhận dạng intent và từ khóa | Tự tạo giá, stock hoặc đơn |
| Catalog/state retrieval | Lấy product/variant/voucher/order hiện hành | Đọc tài liệu ngoài catalog như vector RAG |
| LangGraph | Điều phối behavior → retrieve → classify → ground | Tự là một model hoặc tự bảo đảm câu đúng |
| Qwen LoRA/VeRA | Phân loại intent trong whitelist | Trả inventory/price tự do từ trọng số |
| Ollama | Planner/rewrite ở nhánh được cho phép | Viết lại câu có product facts theo cách làm rơi dữ kiện |
| Grounding guard | Lọc ID, kiểm sản phẩm public, giữ facts | Chứng minh mọi câu tự do đều đúng |

## Hệ gợi ý sản phẩm và hành vi

Luồng chủ động nằm trong `backend/lib/recommend.js`; home gọi qua route stylist và mobile home. Event hiện hỗ trợ
`view`, `search`, `wishlist`, `cart`, `tryon`, `chat`, `goal`, `purchase`. Trọng số trong code tại lần audit:

| Event | Trọng số |
| --- | ---: |
| View | 1,0 |
| Search | 2,0 |
| Wishlist | 3,0 |
| Cart | 4,0 |
| Try-on | 3,5 |
| Chat | 2,5 |
| Goal | 2,5 |
| Purchase | 6,0 |

Tín hiệu suy giảm theo half-life 14 ngày. Hệ thống kết hợp nhiều expert nhỏ:

```mermaid
flowchart TD
  U["User events có timestamp"] --> W["Weight + time decay"]
  W --> E1["Item-item cosine"]
  W --> E2["Matrix factorization SGD"]
  W --> E3["Content/profile similarity"]
  W --> E4["Market basket"]
  W --> E5["Sequence/transition"]
  W --> E6["Graph-inspired score"]
  C["Catalog public + stock"] --> E1
  C --> E2
  C --> E3
  C --> E4
  C --> E5
  C --> E6
  E1 --> M["Weighted merge"]
  E2 --> M
  E3 --> M
  E4 --> M
  E5 --> M
  E6 --> M
  T["Trending/popularity"] --> M
  M --> F["Fatigue và purchase suppression"]
  F --> D["Diversification"]
  D --> X["Một exploration slot có kiểm soát"]
  X --> O["Ranked public products + explanations"]
```

Tên `LightGCN-inspired` hay `selective-SSM-inspired` mô tả ý tưởng tính score bằng JavaScript, không phải checkpoint
LightGCN/Mamba đã train. Related-product embedding là đường riêng. Trước khi gọi recommender “tốt hơn”, cần event
ownership đúng, split theo thời gian, Recall@K/NDCG@K/coverage/diversity và A/B test; trạng thái hiện tại vẫn
`not-measured` cho metric ranking production.

### Rủi ro dữ liệu hành vi

- Event phải gắn user đã xác minh; nếu API nhận `userId` tùy ý, client có thể poison hồ sơ người khác.
- Purchase có trọng số cao nhưng cần suppression để không lặp lại món vừa mua.
- Trending không được lấn át size/stock/public filters.
- Cold-start cần content/trending/exploration; không bịa lịch sử user.
- Exploration phải có giới hạn và vẫn qua business eligibility.

## Khám phá Nhật Bản và ghép cảnh

JAPANO tách ba việc: dữ liệu địa điểm, gợi ý sản phẩm/pose và compositing ảnh. Scene photo không dùng diffusion;
U2Net tách người rồi đặt pixel người lên ảnh địa điểm thật theo metadata đã biên tập.

```mermaid
sequenceDiagram
  actor U as Người dùng
  participant C as Mobile hoặc Storefront
  participant API as Japan routes
  participant Rec as Recommendation rules
  participant Scene as Scene metadata
  participant Comp as CPU compositor
  U->>C: Chọn địa điểm Nhật Bản
  C->>API: Xin thông tin và gợi ý
  API->>Rec: Catalog + spot type + adult/body context
  Rec-->>C: Product, pose, slot hợp lệ
  U->>C: Chọn kết quả try-on và vị trí đứng
  C->>API: place + pose/slot, không gửi URL tùy ý
  API->>Scene: Resolve ảnh local/allowlisted và geometry
  Scene->>Comp: foot anchor, ground polygon, safe zone, light
  Comp->>Comp: U2Net mask, cover crop, scale, shadow, color
  Comp->>Comp: Kiểm contact footprint trong ground polygon
  alt An toàn
    Comp-->>C: Ảnh composited + placement metadata
  else Không an toàn
    Comp-->>C: 422 UNSAFE_SCENE_PLACEMENT
  end
```

Mỗi scene có `footAnchor`, `groundPolygon`, `personHeightRatio`, `safeZone`, vùng tránh landmark, hướng sáng và
shadow. Cover crop phải xoay quanh foot anchor; crop center trước có thể đặt người xuống nước hoặc vật cản. Spot
`modest` loại swimwear; beach chỉ cho swimwear khi adult gate đạt. Mobile spot list và backend scene table có test
parity; thay một bên phải cập nhật bên còn lại và chạy `node scripts/validate_japan_scenes.js`.

## Fine-tuning: model và file bằng chứng

Ở đây **fine-tuning** đòi hỏi dữ liệu và giấy phép rõ, optimizer cập nhật trọng số, checkpoint có hash/nạp lại được, cùng đánh giá tập tách biệt. Sửa prompt, luật, retrieval, calibration, tăng bước inference hoặc dùng LangGraph **không phải fine-tuning**.

| Thành phần | Kỹ thuật, file và kết quả | Trạng thái runtime |
| --- | --- | --- |
| **Qwen3-4B LoRA intent** | [`train_chat_adapter.py`](backend/ai_training/train_chat_adapter.py), base `Qwen/Qwen3-4B-Instruct-2507` revision cố định; rank 16, alpha 32 trên `q_proj/v_proj`, AdamW `2e-4`, BF16, 60 optimizer steps. Sau khi khôi phục Release: `backend/ai_training/runs/chat-lora-20260928/adapter/adapter_model.safetensors` và `report.json` có hash, reload; test intent 75/76, base 57/76. | Worker [`serve_chat_adapter.py`](backend/ai_training/serve_chat_adapter.py) có thể nạp LoRA; graph phải bật riêng. |
| **Qwen3-4B VeRA intent** | Cùng tác vụ; rank 256, scale vector được học, 60 bước; artifact `backend/ai_training/runs/chat-vera-20260928/adapter/adapter_model.safetensors` và `report.json` trong Release; 76/76 trên **tập test nhỏ này**. | Artifact nghiên cứu, không chọn mặc định chỉ vì hơn một câu test. |
| **ResNet18 sản phẩm** | [`train_fashion_classifier.py`](backend/ai_training/train_fashion_classifier.py) fine-tune `layer4` và classifier từ ImageNet; 3 epoch/171 bước; 593/600 ảnh test đúng. Report trong `backend/ai_training/runs/fashion-resnet18-20260928/report.json` sau khi khôi phục Release. | Classifier nghiên cứu, không phải model tạo ảnh thử đồ. |
| **ConvNeXt prior ảnh cơ thể** | Có các run fine-tune ảnh; ví dụ report tại `backend/ai_training/runs/photo-bmi-convnext-tiny-cropped-celeb-fbi-20260930/report.json` sau khôi phục Release. | Một số prior có cổng sử dụng thận trọng; run ví dụ ghi `TRAINED_EXPERIMENTAL_NOT_PROMOTED`. Không thể quảng bá thành phép đo từ một ảnh. |
| **Hồi quy ANSUR II** | [`restore_body_regressors.py`](backend/ai_training/restore_body_regressors.py) huấn luyện bộ hồi quy từ dữ liệu bảng số đo. | Hỗ trợ phân tích; không phải fine-tune FASHN hay LLM. |
| **FLUX.2 LoRA fit-refinement** | Hồ sơ cũ ghi checkpoint 400 được chọn offline trên tập nhỏ từ 116 mẫu/21 người VITON-HD; [`train_fit_lora.py`](backend/ai_training/train_fit_lora.py), [`evaluate_fit_lora.py`](backend/ai_training/evaluate_fit_lora.py). | **Không có weight có thể nạp trong checkout/Release hiện tại.** File local `backend/ai_training/models/fit_lora.status.json` báo `MODEL_NOT_TRAINED` sau preflight thiếu condition/target và trainer cũ. `JAPANO_FIT_LORA_PATH` để trống; runtime dùng FLUX gốc. |

Dữ liệu chat chia **280 train / 76 validation / 76 test**. Nguồn gồm câu Bitext chọn lọc, mẫu tiếng Việt tổng hợp nội bộ và snapshot catalog để tạo ngữ cảnh; tên sản phẩm có thể xuất hiện ở nhiều tập. Kết quả 75/76 hay 76/76 **chỉ đo phân loại intent**, không chứng minh độ đúng câu trả lời tự do, tồn kho live, tiếng Việt ngoài phân phối hoặc an toàn. Hai report ghi `engineeringGate: true`, `productionApproved: false`. Manifest, license, JSONL và lệnh train: [`docs/README_AI_TRAINING.md`](docs/README_AI_TRAINING.md), [`build_chat_sft.py`](backend/ai_training/build_chat_sft.py), [`chatbot_dataset/provenance`](backend/ai_training/chatbot_dataset/provenance).

VITON-HD/BodyM có ràng buộc **phi thương mại**. `fit_lora.status.json` là trạng thái hiện tại; nhận xét checkpoint 400 là bằng chứng lịch sử, không chứng minh runtime nạp được. Muốn tuyên bố fit-LoRA chạy lại cần weight, SHA-256, reload và đánh giá ảnh mới. GitHub Release [`ai-runtime-2026-10-07`](https://github.com/minhnhatdepzai/JAPANO/releases/tag/ai-runtime-2026-10-07) chứa artifact hiện còn và đường khôi phục nhưng không chứa weight fit-LoRA thất lạc.

## Vì sao chọn các kỹ thuật này

| Bài toán | Lựa chọn | Lý do và điều kiện đổi hướng |
| --- | --- | --- |
| Thay quần áo trên ảnh | FASHN làm đường chính, FLUX cho pose, `flat-lay`, bikini hai mảnh/refine. | VTON chuyên thay áo quần và giữ phần người khác; FLUX linh hoạt nhưng tốn VRAM, dễ lệch mặt/phom. Chỉ gọi khi cần và kiểm ảnh sau sinh. |
| Số đo và size | Pose + silhouette + hình học; số nhập tay/vật chuẩn có ưu tiên. | Một ảnh không scale thiếu thông tin kích thước tuyệt đối. Hồi quy/prior không xóa được giới hạn đó, nên phải có `insufficient_evidence`. |
| Hỏi catalog | Truy hồi bản ghi có cấu trúc và luật nghiệp vụ trước; LLM chỉ route/diễn đạt giới hạn. | Giá/tồn kho đổi liên tục; fine-tune chúng vào model sẽ nhanh lỗi thời và không đảm bảo tính đúng. Vector RAG tài liệu chỉ đáng dùng khi có kho văn bản dài, version và yêu cầu citation. |
| Intent mơ hồ | Luật cho câu rõ, LoRA/VeRA thử nghiệm cho câu chưa rõ. | PEFT cập nhật ít tham số hơn full fine-tune Qwen 4B trên GPU 16 GB. Tập test nhỏ chưa đủ để cho adapter quyết định số liệu giao dịch. |
| GPU 16 GB | Arbiter, nạp/nhả model theo job. | FASHN, FLUX, motion và Qwen khó giữ đồng thời trong VRAM. Chưa có số liệu p95/p99, lỗi/hàng đợi dưới tải để tuyên bố phục vụ hàng trăm người. |

## Dữ liệu và lưu trữ

### Kiến trúc state hiện tại

```mermaid
flowchart TD
  R["Express route"] --> U["store.update synchronous mutator"]
  U --> C["Clone state"]
  C --> V["Validate relationships và invariants"]
  V -->|"Lỗi"| X["Bỏ clone, giữ state cũ"]
  V -->|"Đạt"| S["Swap in-process state"]
  S --> M{"MongoDB có sẵn?"}
  M -->|"Có"| B["Batch sync collections sau debounce"]
  M -->|"Không"| J["Atomic-ish db.json temp/backup write"]
  B --> Q[("MongoDB source persistence")]
  J --> F["Fallback file cho demo"]
```

Mô hình này đơn giản và test được trong một process, nhưng chi phí write tăng theo kích thước state. Cửa sổ debounce
có thể mất thay đổi cuối nếu process chết đột ngột. Khi MongoDB quay lại, file fallback không tự merge. Không chạy
nhiều backend replica ghi cùng dữ liệu trước khi chuyển sang direct Mongo operations và transaction phù hợp.

### Nhóm dữ liệu nghiệp vụ

| Nhóm | Ví dụ | Quy tắc quan trọng |
| --- | --- | --- |
| Identity | users, sessions/profile, addresses | Hash credential, role, ownership, PII retention |
| Catalog | products, variants, categories, media | Product public state, unique slug, stock không âm |
| Shopping | carts, wishlist, interactions/search log | Scope theo user, validate product/variant |
| Commerce | orders, order items, payments, returns/refunds | Snapshot giá, idempotency, transition policy |
| Promotion | vouchers, user vouchers, loyalty, flagcards | Thời hạn, quota, điều kiện và reconcile |
| Content | reviews, banners, notifications, Japan community | Moderation và quyền admin/staff |
| AI telemetry | jobs, model status, interaction/ranking evidence | Không lưu ảnh khách vào preset cache |

ERD luận văn chuẩn hiện dùng **19 bảng logic và 24 quan hệ** cho trình bày. Số bảng logic không đồng nghĩa số MongoDB
collection vật lý hoặc số entity trong state. Tài liệu database và ERD nằm ở `docs/database/` và
`docs/erd-defense/`; khi sửa schema phải cập nhật code, mapping, ERD, báo cáo và migration cùng nhau.

### Dữ liệu nào được commit?

| Loại | Chính sách |
| --- | --- |
| Code, config mẫu, manifest provenance, schema | Có thể commit sau khi loại secret/PII |
| `backend/data/db.json` | Dữ liệu demo/fallback; phải kiểm PII và tránh ghi đè thay đổi người khác |
| Customer photos, order/payment PII | Không public/commit |
| Raw licensed datasets | Không commit; tuân license và manifest |
| Model weights lớn/venv/cache | GitHub Release hoặc host volume, có checksum |
| Signing keys, `.env.server`, payment secrets | Không commit; GitHub Secrets/secret store |
| Benchmark report nhỏ, log đã sanitize | Có thể commit để giữ bằng chứng theo ngày |

## Docker, artifact và CI/CD

### Runtime container

```mermaid
flowchart TD
  GH["GitHub repository"] --> RI["GHCR japano-runtime"]
  GH --> SI["GHCR japano-storefront"]
  REL["Release ai-runtime-2026-10-07"] --> REST["restore-ai-release.sh"]
  REST --> HOST["Host model cache, venv và weights"]
  RI --> OLL["Ollama :11434"]
  RI --> BODY["Body :7863"]
  RI --> FASHN["FASHN :7862"]
  RI --> MOTION["Motion :7864"]
  RI --> CHAT["Chat adapter :7866"]
  RI --> API["Backend :4100"]
  SI --> WEB["Storefront :4200"]
  DB[("MongoDB :27017 localhost")] --> API
  HOST --> OLL
  HOST --> BODY
  HOST --> FASHN
  HOST --> MOTION
  HOST --> CHAT
  OLL --> LOCK{{"GPU lock volume"}}
  FASHN --> LOCK
  MOTION --> LOCK
  CHAT --> LOCK
  WEB --> API
```

Compose dùng `network_mode: host`, bind service vào loopback và mount model/cache read-only. Backend data và MongoDB
có volume riêng. `restore` là tool profile để tải asset, xác minh checksum và giải nén đúng vị trí. Cấu hình này nhắm
Ubuntu 24.04/Linux x86_64 có NVIDIA driver và NVIDIA Container Toolkit.

### Một lệnh chuyển máy

```bash
git clone https://github.com/minhnhatdepzai/JAPANO.git
cd JAPANO
./scripts/docker-up.sh
```

Script tạo file secret cục bộ cần thiết, pull image, khôi phục AI Release rồi chạy Compose. Đây là fast path khi
release còn truy cập được và target host tương thích. Không chứa signing key/customer data và không khôi phục
fit-LoRA weight đã thất lạc.

### Artifact contract

Một artifact AI được xem là có thể chuyển máy khi có:

1. Tên model/base và revision.
2. File weight/adapter thực sự tồn tại.
3. Manifest nguồn dữ liệu và license.
4. Config train/inference.
5. SHA-256 asset và file quan trọng.
6. Script restore an toàn, chống path traversal.
7. Reload/import test trong môi trường mới.
8. Evaluation tách biệt và giới hạn sử dụng.

Release `ai-runtime-2026-10-07` chứa các artifact hiện còn trên máy nguồn, gồm chat adapters, body/image checkpoints,
model runtime và ba Python environments. Nó không biến model phi thương mại thành thương mại và không có FLUX
fit-LoRA weight bị thiếu.

### GitHub Actions hiện có

| Workflow | Trigger | Làm gì | Không chứng minh |
| --- | --- | --- | --- |
| Android release | Tag `v*` hoặc thủ công | Node/Java setup, restore keystore từ secret, build APK ký, SHA-256, attach release | App UI, API, AI hoặc update install trên phone |
| Docker images | Push `main` khi path liên quan hoặc thủ công | Buildx runtime/storefront, push tag ngày và `latest` lên GHCR | GPU inference, model availability hoặc chất lượng ảnh |

Repository hiện chưa có một workflow PR tổng hợp chạy toàn bộ backend, mobile, storefront và Python tests. Trước
merge cần chạy local gates; nếu thêm CI, tránh tải model GPU/licensed dataset vào runner public.

### Luồng phát hành

```mermaid
flowchart LR
  C["Code change"] --> T["Local test/typecheck/build"]
  T --> E["E2E thật nếu đổi AI/device"]
  E --> R["Review bằng chứng và license"]
  R --> M["Merge main"]
  M --> D["Docker workflow khi path match"]
  D --> G["GHCR runtime/storefront"]
  M --> V["Tạo tag v*"]
  V --> A["Signed APK workflow"]
  A --> H["GitHub Release + APK SHA-256"]
  P["Model artifact mới"] --> K["Package + checksum + restore test"]
  K --> L["AI GitHub Release"]
```

## Chạy và kiểm chứng

Máy phát triển cần Node.js 20+, MongoDB hoặc fallback phù hợp, Python environments/model weights cho AI và GPU NVIDIA nếu chạy try-on/motion. Sao chép [`.env.example`](.env.example) thành `.env.server`, điền `JWT_SECRET`, `MONGODB_URI` và các tích hợp cần dùng; không commit secret.

```bash
# Stack native khi máy đã có model/artifact
./run-all.sh

# Hoặc phát triển từng phần
npm ci
npm run backend
npm --workspace mobile run android
npm --prefix web install
npm --prefix web run dev
```

`./run-all.sh` điều phối service và, khi có thiết bị, Metro/ADB. Kiểm tra `./scripts/check-ai-ready.sh` rồi gửi request thật và xem ảnh/video; health `200` hay `modelReady=true` không chứng minh màn hình điện thoại đúng. Chuyển model hiện có sang máy Linux x86_64 khác: [`restore-ai-release.sh`](scripts/restore-ai-release.sh) hoặc [`docker-up.sh`](scripts/docker-up.sh). Docker GPU cần NVIDIA Container Toolkit; GPU end-to-end trong container chưa được xác minh trên máy đóng gói.

```bash
npm --workspace backend test
npm --workspace mobile run typecheck
npm --prefix web run typecheck
npm --prefix web run test
```

Các lệnh trên kiểm mã; try-on/chatbot/app cần smoke test riêng với kết quả nhìn thấy được. Xem thêm [`backend/README.md`](backend/README.md), [`mobile/README.md`](mobile/README.md), [`web/README.md`](web/README.md) và [`docs/CODEX_PROJECT_MEMORY.md`](docs/CODEX_PROJECT_MEMORY.md).

### Các cách chạy

| Cách | Lệnh | Khi dùng |
| --- | --- | --- |
| Full native | `./run-all.sh` | Máy đã có environments/model và cần backend + AI + Metro/device |
| Service control | `./scripts/japano-services.sh on/off/status` | Bật/tắt cụm user services, kiểm ai giữ GPU |
| Docker portable | `./scripts/docker-up.sh` | Máy Linux NVIDIA mới, muốn restore release + GHCR |
| Backend dev | `npm run backend:dev` | Sửa Express/domain/test không cần mobile |
| Mobile dev | `npm --workspace mobile start` hoặc `android` | Expo/Android |
| Storefront dev | `npm --prefix web run dev` | Web port 4200, dependency riêng |
| Admin | Chạy backend rồi mở `/admin/` | Admin được Express phục vụ |

Nếu nhiều thiết bị ADB cùng kết nối, truyền `--device SERIAL` cho launcher. Health map lịch sử thường dùng backend
4100, FASHN 7862, body 7863, motion 7864, chat adapter 7866, Ollama 11434, Metro 8081 và storefront 4200; port là
config runtime, cần kiểm `run-all.sh`, `.env` và log hiện tại.

### Thang kiểm chứng

```mermaid
flowchart LR
  S["Static: syntax/typecheck"] --> U["Unit/domain tests"]
  U --> I["Integration API + persistence"]
  I --> H["Service health/readiness"]
  H --> E["E2E request thật"]
  E --> V["Visual/media review"]
  V --> D["Device flow"]
  D --> P["Performance/load trên cấu hình ghi rõ"]
```

Mỗi tầng chỉ chứng minh phạm vi của nó. Ví dụ typecheck không chứng minh upload; health không chứng minh model;
HTTP 200 không chứng minh garment fidelity; ảnh output không chứng minh màn hình điện thoại hiển thị đúng.

## Nhật ký kiểm chứng theo ngày

Phần này giữ tinh thần README cũ: kết quả đi cùng ngày, nguồn và giới hạn. Xem file gốc trước khi dùng một số liệu
trong báo cáo hoặc phỏng vấn.

| Ngày | Hạng mục | Bằng chứng và kết luận có giới hạn |
| --- | --- | --- |
| 16/08/2026 | Audit backend/database/security | 156/156 test sau audit; 9 endpoint được siết quyền; concurrency một process được test. Không chứng minh scale ngang. Xem `docs/project_audit/`. |
| 29/08/2026 | Body, try-on, motion, goals | Báo cáo request/media thật và latency cục bộ trong `docs/project_evidence/ai_benchmarks/`. Chỉ đúng phần cứng/input đã ghi. |
| 29/08/2026 | Preset và scene | Preset hash/adult policy, cache preset và scene composite CPU được kiểm; không áp cache cho customer photo. |
| 30/08/2026 | Storefront | Luồng web, BFF và benchmark bề mặt web trong `WEB_STOREFRONT_2026-08-30.md`. |
| 01/09/2026 | Travel try-on/data quality | Pose, slot, scene parity và nguồn dữ liệu được rà soát; xem `TRAVEL_TRYON_DATA_QUALITY_2026-09-01.md`. |
| 02/09/2026 | Full outfit/UI UX | Luồng outfit và audit UI được lưu trong `docs/project_evidence/tryon/` và `ui_ux/`. |
| 03/09/2026 | Fast preview | Preview path có báo cáo riêng; preview không thay ảnh final quality-gated. |
| 04/09/2026 | Luận văn/ERD | Chuẩn hóa 19 bảng logic, 24 quan hệ và bộ tài liệu bảo vệ; không đồng nhất với physical collection count. |
| 05/09/2026 | Ma trận try-on | Lịch sử 49/50 API trả ảnh nhưng 0/50 giữ đồng thời loại, kết cấu, phom. Đây là bài học tách availability khỏi visual quality. |
| 28/09/2026 | Qwen LoRA/VeRA và classifier | Adapter intent có optimizer/reload/report; điểm 75/76 và 76/76 chỉ cho tập intent nhỏ. ResNet18 593/600 chỉ cho classifier ba lớp. |
| 30/09/2026 | Photo measurement audit | ConvNeXt/photo priors được phân loại experimental/not promoted; không biến một ảnh thành số đo chắc chắn. |
| 02/10/2026 | Redmi LAN upload | Phân biệt nghẽn ADB reverse với GPU; request LAN thật hoàn tất trên Redmi. Bằng chứng screenshot cục bộ không nằm trong repo. |
| 03/10/2026 | Public endpoint/APK 1.0.20 | Backend/admin health và APK ký đã kiểm ở lần phát hành; không khẳng định mọi AI flow trên mọi device. |
| 04/10/2026 | Inventory grounding | Câu tồn kho được deterministic grounding và full backend test lịch sử đạt; data live vẫn thay đổi. |
| 07/10/2026 | Portable AI release | Split assets, SHA-256 restore và GHCR image được phát hành; container GPU E2E trên source host chưa được chứng minh. |
| 14/10/2026 | README technical audit | Đối chiếu model/retrieval/fine-tuning với source; documentation-only, không chạy benchmark hoặc phone mới. |

### Nguồn báo cáo chính

- [`docs/CODEX_PROJECT_MEMORY.md`](docs/CODEX_PROJECT_MEMORY.md): index runtime và bằng chứng gần nhất.
- [`docs/project_evidence/`](docs/project_evidence): benchmark API/AI, automated tests, security, load và UI/UX.
- [`docs/project_audit/`](docs/project_audit): facts, decisions, risks, database audit và changelog 16/08.
- [`docs/database/`](docs/database): inventory, mapping, retention và Atlas snapshot.
- [`docs/erd-defense/`](docs/erd-defense): hệ thống tài liệu bảo vệ ERD.
- [`docs/README_AI_TRAINING.md`](docs/README_AI_TRAINING.md): model, dataset, provenance, lệnh và giới hạn training.
- [`docs/README_TRYON_IMAGE_FLOW.md`](docs/README_TRYON_IMAGE_FLOW.md): đường đi ảnh try-on.
- [`docs/report/BAO_CAO_TONG_HOP_JAPANO.pdf`](docs/report/BAO_CAO_TONG_HOP_JAPANO.pdf): báo cáo tổng hợp xuất bản.

## Cấu trúc mã nguồn

```text
JAPANO/
├── mobile/                     Expo React Native application
│   ├── app/                    Expo Router screens
│   ├── lib/                    API, auth, catalog, Japan data, utilities
│   └── assets/                 Fonts, presets, scenes, product/demo media
├── web/                        React 19 storefront và same-origin BFF
│   ├── app/                    Pages, API/media proxy, layout
│   ├── components/             Commerce, account, try-on, travel UI
│   └── lib/                    Session, schemas, API clients, product mapping
├── admin/                      Static admin UI
├── backend/
│   ├── server.js               Express composition root
│   ├── routes/                 Domain REST routes
│   ├── lib/                    Business policy, store, auth, AI orchestration
│   ├── ai_training/            Dataset, train, evaluate, adapter/model metadata
│   ├── test/                   Node và Python regression tests
│   ├── *_service.py            Body, FASHN, motion HTTP workers
│   └── data/                   Fallback state/cache local, cần bảo vệ
├── docs/                       Evidence, audit, ERD, report và deep guides
├── scripts/                    Launcher, restore, validation, device và release tools
├── docker/                     Runtime/storefront Dockerfiles
├── compose.yaml                Portable service topology
├── run-all.sh                  Native supervised launcher
└── package.json                Monorepo workspace scripts
```

### Entry point theo luồng

| Luồng | Backend | Mobile/Web |
| --- | --- | --- |
| Auth | `routes/auth.js`, `lib/auth.js`, Google auth | login/register/account/session |
| Catalog | `routes/catalog.js`, lifecycle/pricing/inventory libs | products, detail, search, category |
| Cart/order | customer data, orders, payment routes | cart, checkout, orders, returns |
| Try-on | `routes/tryon.js`, FASHN service, quality libs | `mobile/app/tryon.tsx`, `web/components/tryon-studio.tsx` |
| Body | body service/Python + JS adapter | try-on scan/result surfaces |
| Ori | stylist route, chatbot, graph | chat screen, AI stylist component |
| Recommender | recommend/advanced/embeddings | mobile home, product rails |
| Japan | japan routes/scenes/compositor | explore-japan, travel experience |
| Admin | admin route + static files | `admin/` |

## Thuật ngữ

| Thuật ngữ | Nghĩa trong JAPANO |
| --- | --- |
| BFF | Backend-for-Frontend cùng origin của Storefront, quản lý cookie/proxy |
| JWT | Token ký để backend xác minh user và role |
| Ownership | Kiểm tài nguyên thuộc user hiện tại |
| Variant | Biến thể sản phẩm theo màu/size và stock |
| Snapshot | Giá/tên/thuộc tính lưu cùng order để giữ lịch sử |
| Virtual try-on | Model sinh ảnh người mặc garment, khác overlay |
| VTON | Virtual Try-On model chuyên thay trang phục |
| Pose | Keypoints/tư thế cơ thể trong ảnh |
| Segmentation | Tách vùng người/vật khỏi nền |
| Silhouette | Đường viền người đang mặc đồ, không phải vòng cơ thể thật |
| Quality gate | Luật/model kiểm output trước khi trả client |
| Fail closed | Không chắc an toàn/chất lượng thì từ chối thay vì trả giả |
| Grounding | Buộc câu trả lời dựa trên dữ liệu catalog/state hiện hành |
| RAG | Retrieve rồi đưa ngữ cảnh vào generation; Ori là catalog-grounded, không phải document vector RAG đầy đủ |
| LoRA/VeRA | Adapter PEFT cập nhật ít tham số của model nền |
| Checkpoint | Trọng số lưu ở một mốc training |
| Reload test | Nạp artifact ở process mới để chứng minh dùng lại được |
| Held-out | Tập không dùng để optimizer học/chọn checkpoint |
| Proxy metric | Chỉ số gián tiếp, không thay đánh giá người dùng/visual thật |
| Arbiter | Bộ điều phối job/model GPU để tránh OOM |
| Warm/cold start | Model đã nạp/chưa nạp trước request |
| Idempotency | Gọi lặp không tạo tác dụng phụ trùng |
| Reconcile | Đối soát state nội bộ với cổng thanh toán |
| P95/P99 | Ngưỡng 95%/99% request hoàn thành nhanh hơn giá trị đó |
| NDCG/Recall@K | Metric xếp hạng/retrieval cho top K recommendation |
| Provenance | Nguồn gốc dữ liệu, license, code/config và artifact |
| GHCR | GitHub Container Registry |
| E2E | Kiểm thử từ input người dùng đến output cuối qua toàn stack |

## Phụ lục kiến thức chuyên sâu

<details>
<summary><strong>Mở bộ câu hỏi và trả lời kỹ thuật</strong></summary>

**JAPANO là monolith hay microservices?** Backend nghiệp vụ là modular monolith Express. AI workers tách process và
giao tiếp qua HTTP/subprocess. Storefront có BFF riêng. Cách gọi phù hợp là monorepo với modular backend và AI
service processes, chưa phải distributed microservice platform đầy đủ.

**Vì sao dùng cùng backend cho mobile, web và admin?** Catalog, user, stock, voucher và order chỉ có một nguồn sự
thật. Client khác nhau về presentation và session boundary, không sao chép business state.

**Vì sao Storefront cần BFF?** BFF giữ JWT trong cookie HttpOnly, kiểm origin cho mutation, proxy media/API cùng
origin và chặn route quản trị trước khi request tới backend.

**MongoDB có phải được dùng trực tiếp cho từng request không?** Không hoàn toàn. Store giữ state trong process rồi
đồng bộ persistence. Đây là lý do backend hiện chỉ an toàn với một writer process.

**Checkout có phải ACID transaction không?** Không. Mutator đồng bộ cho hành vi all-or-nothing trong một process,
nhưng không phải MongoDB multi-document transaction và không hỗ trợ nhiều replica an toàn.

**FASHN và FLUX khác nhau thế nào?** FASHN là VTON chuyên garment; FLUX là image editing đa dụng cho pose,
multi-reference, flat-lay và recovery đặc biệt. Một request chọn đường phù hợp, không chạy mọi model.

**Thiếu số đo có thử đồ được không?** Có. Try-on cần ảnh đủ điều kiện thị giác; measurement là tín hiệu riêng cho
size/fit. Không được lấy measurement failure làm lý do tạo overlay giả.

**Một ảnh có đo chính xác vòng cơ thể không?** Không nếu thiếu scale/góc/visibility. Hệ thống phải trả range,
confidence hoặc `insufficient_evidence`; số nhập tay có ưu tiên cao hơn.

**Ori có phải LLM chatbot hoàn toàn không?** Không. Đường chính dùng luật và state grounding. LangGraph, Qwen
adapter và Ollama đều tùy chọn và bị giới hạn vai trò.

**Ori có RAG không?** Có retrieve-ground-generate theo nghĩa rộng cho catalog/state. Chưa có document chunk store,
vector index và passage citation nên không nên gọi là vector document RAG hoàn chỉnh.

**Dữ liệu giá/stock có nằm trong adapter Qwen không?** Không nên. Adapter chỉ phân loại intent; facts giao dịch phải
đọc runtime state vì chúng thay đổi liên tục.

**Recommender có phải LightGCN/Mamba thật không?** Không có checkpoint đó. Code có expert lấy cảm hứng từ graph và
sequence ideas bằng JavaScript. Chất lượng ranking production chưa được đo Recall/NDCG.

**Fine-tune thật trong project là gì?** Qwen LoRA/VeRA intent adapters, ResNet18 classifier và một số body/photo
experiments có artifact/report. FASHN/FLUX/motion base chủ yếu inference. Fit-LoRA lịch sử thiếu weight runtime.

**Tại sao checkpoint điểm cao chưa chắc production?** Test có thể nhỏ, leakage hoặc chỉ đo intent/proxy. Cần data
license, reload, held-out evaluation, quality gate và runtime monitoring.

**GPU 16 GB được chia thế nào?** Arbiter xếp job, nhả model khác và chỉ nạp model lớn khi cần. Đây là resource
serialization; chưa chứng minh throughput hàng trăm user.

**Health xanh chứng minh điều gì?** Chỉ chứng minh process/route trả lời trong phạm vi probe. E2E cần request thật,
artifact load, output hợp lệ và visual/device review.

**Docker image có chứa toàn bộ model không?** Không. Image chứa runtime code/dependency; release/host volumes cung
cấp model, venv và cache. Restore script xác minh checksum.

**Tại sao giữ nhật ký theo ngày?** AI output, device state, URL, catalog và latency thay đổi. Ngày + input + hardware
giúp không biến một phép đo cũ thành cam kết hiện tại.

**Muốn scale production cần làm gì trước?** Direct Mongo writes/transactions, multi-instance queue/locks, object
storage, observability, rate/capacity tests, privacy retention, model serving và auth ownership audit.

**Trình bày dự án trong hai phút thế nào?** JAPANO là commerce platform có Expo app, React storefront, Admin và
Express backend dùng chung state. Commerce được server-grounded; try-on dùng FASHN/FLUX cùng quality gates; body
analysis dùng pose/silhouette và trả thiếu bằng chứng khi cần; Ori đọc catalog live; recommender là ensemble có
time decay. AI services dùng GPU arbiter. Artifact lớn phát hành bằng checksum/GHCR. Giới hạn chính là single-process
store, chất lượng try-on chưa ổn định trên mọi garment và chưa có ranking/capacity production metrics.

</details>

## Giới hạn

- Một ma trận thử đồ 50 ảnh từng có **49/50 request trả ảnh**, nhưng review nghiêm ngặt thấy **0/50** giữ đồng thời loại, kết cấu và phom garment. API thành công không phải ảnh đạt thị giác. Tóm tắt nằm trong [`docs/CODEX_PROJECT_MEMORY.md`](docs/CODEX_PROJECT_MEMORY.md); ảnh/`REVIEW.md` của lượt đó không có trong GitHub repository.
- Try-on/motion từng được kiểm bằng API và media thật, một số luồng trên Redmi; điều đó không xác nhận mọi outfit hoặc thao tác sau sửa trên OPPO. Bằng chứng theo ngày ở [`docs/project_evidence/`](docs/project_evidence).
- Điểm intent 75/76 hoặc 76/76 không phải accuracy chatbot 98–100%; cần test catalog live, hội thoại nhiều lượt và người dùng thật. Số sản phẩm/tồn kho không cố định trong README.
- Recommender có nhiều expert JS và optional embedding cho related products; `NDCG@10`/`Recall@10` vẫn `not-measured`. Chưa có chứng cứ chịu tải hàng trăm người.
- Dataset/model có thể giới hạn dùng thương mại. Ảnh một góc, ảnh bị cắt và ảnh mặc đồ rộng có thể không cho số đo; hệ thống phải trả thiếu bằng chứng.

---

JAPANO là đồ án tốt nghiệp. Xem [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) trước khi tái sử dụng dataset, checkpoint hoặc model.

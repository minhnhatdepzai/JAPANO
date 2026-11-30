# JAPANO · Sổ tay phỏng vấn Full-stack + AI

Trang công khai: **https://minhnhatdepzai.github.io/JAPANO/**.
Phát hành bằng GitHub Actions qua `.github/workflows/interview-guide-pages.yml`.

Trang tĩnh tiếng Việt dành cho Junior–Middle, lấy các luồng trong JAPANO làm
ví dụ. Mở trực tiếp `index.html` bằng trình duyệt; toàn bộ CSS, JavaScript và
nội dung được đóng trong một file, không cần npm, tài khoản hay Internet.

Hoặc phục vụ riêng thư mục này:

```bash
python3 -m http.server 4310 --bind 127.0.0.1 --directory docs/interview-guide
```

Mở `http://127.0.0.1:4310`. Không phục vụ toàn bộ repository vì có cấu hình
runtime và dữ liệu không dành cho public.

Hình tổng quan: [SVG](japano-ai-fullstack.svg) (phóng lớn không vỡ) và
[PNG](japano-ai-fullstack.png) (1120 × 640, dùng trong slide/tài liệu).
Nút **In / Lưu PDF** mở đủ 30 đáp án, kèm luồng chi tiết đang chọn, sau đó
khôi phục bộ lọc/trạng thái đọc của trang.

## Phạm vi và thiết kế

- Sổ tay kỹ thuật dùng palette đen, trắng, xám và đỏ chu sa từ
  `mobile/theme/tokens.ts`; phông Arial hệ thống, nhịp cách 4px, viền mảnh.
- Sơ đồ tổng quan kết nối full-stack, AI tạo ảnh và hệ gợi ý; có bản SVG tải
  riêng và các luồng chi tiết để đọc từng bước trên điện thoại.
- Bản `2026.11.30.2` thêm phần nhập môn với ví dụ cửa hàng, tám thuật ngữ và
  bốn mô phỏng × sáu bước. Mỗi bước giải thích việc đang diễn ra, đầu vào và
  đầu ra bằng ngôn ngữ đơn giản; phần kỹ thuật được mở riêng khi cần.
- Mũi tên tổng quan có chuyển động bật/tắt. Bộ mô phỏng có chạy/dừng, trước/
  tiếp, chọn trực tiếp bước, chạy lại và tốc độ 1,5/4/7 giây. Chuyển luồng,
  cuộn ra ngoài hoặc ẩn tab sẽ dừng mô phỏng. Cài đặt giảm chuyển động của
  thiết bị tắt tự chạy nhưng vẫn cho đọc từng bước. Các ví dụ không gọi AI
  hoặc thực hiện checkout thật.
- Trả lời phỏng vấn theo cấu trúc nghiệp vụ → luồng dữ liệu → quyết định kỹ
  thuật → kiểm chứng/giới hạn. Câu mẫu dùng “em”, không tự nhận đóng góp cá nhân.
- Lọc câu hỏi, mở đáp án, đánh dấu đã ôn trên trình duyệt, tự luyện ngẫu nhiên,
  đồng hồ 90 giây, in/PDF. Bộ nhớ trình duyệt có fallback khi bị chặn.
- Mô tả hiện trạng từ source đọc ngày 30/11/2026, tách riêng đề xuất production.
  Đây là tài liệu học, không phải báo cáo kiểm thử runtime hoặc accuracy.

## Kế hoạch kiểm chứng

1. Đối chiếu sơ đồ với routes, recommender, chatbot, store và README hiện có.
2. Kiểm JavaScript, liên kết nội bộ và các nội dung bắt buộc.
3. Dùng trình duyệt kiểm chuyển luồng, tìm kiếm không dấu, bộ lọc, empty state,
   tự luyện, lưu tiến độ, SVG, bản in, offline và bàn phím.
4. Chụp và xem layout desktop 1440px, tablet 768px, mobile 390px và hẹp 320px.
5. Cập nhật README và chỉ mục dự án bằng thay đổi bổ sung, giữ thay đổi có sẵn.

## Nguồn chính

- `backend/routes/tryon.js`, `backend/routes/asyncAiJobs.js`
- `backend/lib/gpuJobQueue.js`, `backend/lib/gpuArbiter.js`
- `backend/lib/recommend.js`, `backend/lib/advancedRecommend.js`
- `backend/lib/chatbot.js`, `backend/lib/chatGraph.js`
- `backend/routes/orders.js`, `backend/lib/store.js`
- `web/app/api/[...path]/route.ts`, `README.md`

GitNexus: upstream impact của `getHomeRecommendations` trả `HIGH`, 13 symbol,
5 tham chiếu trực tiếp, 2 nhóm quy trình và 4 module. Trang mới không gọi hay
sửa hàm này. Target mới chưa có trong index (`UNKNOWN`); đã tìm lại bằng text
search để xác nhận chưa có trang/hàm cùng tên trước khi tạo. Không sửa backend,
model, API hoặc thiết bị. Khi xuất bản, dùng checkout riêng từ remote `main`
để không đưa các thay đổi đang dở khác trong workspace lên GitHub.

## Cách phát hành và cập nhật

- Pages dùng nguồn **GitHub Actions**, không build toàn bộ repository.
- Push lên `main` thay đổi trong `docs/interview-guide/**` hoặc workflow sẽ
  phát hành lại; cũng có thể chạy thủ công workflow trong tab Actions.
- Action checkout thư mục sổ tay, kiểm cú pháp JavaScript/SVG và đóng gói
  bằng danh sách cho phép: `index.html`, hai hình, `version.json`, `.nojekyll`.
  README, mã nguồn ứng dụng, cấu hình runtime và các dữ liệu khác không nằm
  trong artifact Pages. Không cần npm install hoặc build app.
- `version.json` công khai ghi phiên bản, source commit và SHA-256 của từng
  file phát hành để kiểm đúng revision. Actions được ghim theo commit SHA;
  quyền ghi chỉ dành cho Pages/OIDC ở job deploy.
- `deploy-pages.mjs` nhận đúng `artifact_id` từ bước upload và gọi Pages REST
  API bằng GitHub token + OIDC trong môi trường runner. Script đợi trạng thái
  thành công, dừng khi lỗi/timeout và không in token. Nó không nằm trong các
  file của website công khai. Cách này tránh tìm lại artifact theo tên qua
  một dịch vụ metadata riêng có thể chưa nhìn thấy gói vừa upload.
- Sau khi deploy, kiểm cả `version.json`, file hình và hành vi của trang
  công khai trên trình duyệt không đăng nhập.

## Kết quả kiểm chứng (30/11/2026)

- Bản có chuyển động qua thêm 43 kiểm tra: giải thích nhập môn, glossary,
  chọn từng bước ở cả bốn luồng, chạy/dừng/chạy lại, thay tốc độ, kết thúc,
  hủy timer khi đổi luồng, dừng ngoài màn hình và reduced-motion. Evidence:
  `output/playwright/interview-guide/motion-qa-results.json`.
- 56 kiểm tra hành vi qua Chromium/Playwright đã qua; không có lỗi JavaScript
  trong lượt kiểm và đã chạy lại trên bản có chuyển động. Bản ghi nằm tại
  `output/playwright/interview-guide/qa-results.json`.
- Đã chụp layout ở 1440 × 1000, 1024 × 1000, 768 × 1000, 390 × 844 và
  320 × 844; không có page overflow ngang. Đã xem ảnh desktop, tablet và
  mobile, gồm sơ đồ, luồng tạo ảnh, đáp án và phòng luyện.
- Đã kiểm 4 luồng × 6 bước, 6 nhóm × 5 câu hỏi, tìm không dấu, empty/reset,
  mở/thu đáp án, dấu đã ôn và reload, hai bộ lọc đã ôn/chưa ôn, bốc câu mới,
  ẩn/hiện gợi ý, timer chạy/dừng/tiếp tục/reset/kết thúc. Nhánh kết thúc timer
  dùng clock ảo của Playwright để đi qua mốc 90 giây.
- SVG tải xuống đúng tên và render được thành PNG. Xuất PDF A4 thành công
  (20 trang trong lượt kiểm); kiểm trước/sau in giữ bộ lọc kể cả khi sự kiện
  in lặp. Bản PDF kiểm thử nằm trong thư mục evidence ở trên.
- File HTML được mở trực tiếp khi browser offline: đủ câu hỏi, chuyển luồng
  hoạt động và không gửi HTTP request. Kiểm skip link bằng bàn phím và
  liên kết đến câu hỏi trong cùng trang.
- Đây là kiểm trang tĩnh trên Chromium Linux với viewport mô phỏng. Không
  chạy trên Android/OPPO/iOS thật; không chạy backend/model hoặc đo lại
  chất lượng AI. Firefox/Safari chưa được kiểm.

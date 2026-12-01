# AWS CloudOps Learning

Repository để học AWS CloudOps. User sẽ paste transcript bài giảng vào từng phần; nhiệm vụ của Claude là tổng hợp kiến thức thành **một file `index.html` duy nhất**.

## Quy tắc tổng hợp nội dung

- Mỗi transcript mới → **merge vào `index.html` hiện có**, không tạo trang riêng.
- Chia section theo cách hợp lý nhất (theo service / domain), không nhất thiết theo thứ tự transcript. Khi có transcript mới, được phép tái cấu trúc section để giữ mạch logic.
- Mỗi phần nên có:
  - Khái niệm chính & cách hoạt động
  - Con số / giới hạn quan trọng
  - Bảng so sánh khi có nhiều lựa chọn (vd: storage class, loại instance, loại load balancer)
  - Exam tips (SOA-C02/C03) nếu transcript có nhắc
- Chỉ tổng hợp từ nội dung transcript; nếu bổ sung kiến thức ngoài transcript thì đánh dấu rõ (vd: "Ghi chú thêm").
- Con số / tính năng đã đối chiếu với AWS docs mới nhất mà khác bài giảng: ghi giá trị mới, giữ số cũ trong ngoặc ("bài giảng: …"), gắn nhãn `<span class="upd">AWS docs MM/YYYY</span>`.

## Ngôn ngữ

- Nội dung **song ngữ Việt / Anh**: mọi đoạn text (heading, nội dung, bảng, nhãn diagram, exam tips, TOC) đều phải có đủ cả 2 bản.
- `index.html` có **button chuyển đổi VI ⇄ EN** (đặt ở header, dễ thấy). Mặc định tiếng Việt; lựa chọn được nhớ lại qua `localStorage` (bọc try/catch).
- Cách cài đặt: mỗi phần text có 2 phiên bản đánh dấu bằng `lang="vi"` / `lang="en"` (hoặc `data-lang`), chuyển ngôn ngữ bằng cách đổi attribute trên `<html>` và ẩn/hiện bằng CSS — không dùng dịch tự động.
- Khi thêm nội dung mới, luôn viết cả 2 ngôn ngữ cùng lúc; không để sót bản nào.
- Bản tiếng Việt giữ nguyên thuật ngữ AWS bằng tiếng Anh (service name, feature, API, config key...).

## Diagram

- Vẽ diagram bằng **inline SVG** sử dụng **bộ AWS Architecture Icons chính thức** (đúng màu category, đúng group: AWS Cloud, Region, VPC, AZ, subnet...).
- Diagram phải thể hiện đúng cơ chế/luồng thực tế (mũi tên, nhãn rõ ràng), không trang trí suông.
- Diagram hiển thị tốt ở cả light và dark mode.
- Icon được nhúng dạng SVG sprite giữa marker `<!-- ICONS:START -->` / `<!-- ICONS:END -->` trong `index.html`, sinh bởi `tools/build_icons.py` (nguồn: npm package `aws-icons`, bản official AWS Architecture Icons). **Không sửa tay khối sprite.**
  - Dùng icon: `<use href="#ic-<id>" x y width height/>` (danh sách id trong `ICONS` của script).
  - Cần icon mới: thêm vào `ICONS` trong script rồi chạy `python3 tools/build_icons.py`.
- Quy ước SVG diagram: class `.dg`; text 2 ngôn ngữ dùng `<tspan class="vi">` / `<tspan class="en">`; mũi tên dùng class `.ln` (+ `.ok` / `.bad` / `.acc` / `.dash`); group box dùng `.g-cloud`, `.g-region`, `.g-az`, `.g-vpc`, `.g-priv`, `.g-acct`, `.g-asg`, `.g-sg`…
- Sau khi thêm/sửa diagram: chụp screenshot bằng headless Chrome để kiểm tra chữ không bị cắt/đè (cả VI và EN).

## Cấu trúc `index.html`

- Một file tự chứa (self-contained): CSS/JS inline, icon nhúng inline (SVG) — mở trực tiếp bằng trình duyệt không cần server.
- Sidebar mục lục (TOC): mỗi Phần là một `<div class="toc-sec" data-part="N">` (nút `.toc-group` thu gọn được) chứa các `.toc-item` (`<a href="#id">` + nút `.toc-done`). **Thêm section mới = thêm 1 `.toc-item` vào đúng nhóm** theo thứ tự xuất hiện trong trang; số thứ tự (1.1, 1.2…), nút "Đánh dấu đã học", tìm kiếm và scrollspy tự sinh bằng JS — không gõ số tay.
- Mỗi Phần trong nội dung có divider `<div class="part">` với nhãn "Phần N / Part N" khớp với nhóm trong TOC. Tách / thêm Phần thì cập nhật cả hai.
- **Màu theo nhóm dịch vụ (category AWS)**: mỗi divider `.part` có `data-part="N"` + `data-cat` (`compute` cam · `mgmt` hồng · `net` tím · `storage` xanh lá; `review` = cam accent), icon `<svg class="part-ico"><use href="#ic-…"/></svg>` và `<div class="part-meta"></div>` (JS điền "x mục · đã học y/x"). `.toc-sec` tương ứng cũng có cùng `data-cat`. Section tự kế thừa màu của Phần (JS gán `data-cat`) → viền trên card, số mục, chấm `h4`, header bảng. Thêm Phần mới: chọn `data-cat` theo category của service chính; màu định nghĩa bằng token `--c-<cat>` / `--c-<cat>-t` (bản chữ, đủ tương phản) ở cả light và dark.
- Hero đầu trang (`header.hero`): thống kê số phần / mục / diagram và vòng tiến độ + nút "Học tiếp" tự tính bằng JS — không gõ số tay.
- Cheat sheet chia nhóm theo Phần (`h3.cheat-h` + `.cheat`) trong `#cheat-body`; thêm thẻ vào đúng nhóm.
- Nội dung liên quan giữa các section: dùng link chéo (`<p class="xref">` hoặc `<a href="#id">`) thay vì viết lặp lại; điều hướng mượt được xử lý tự động.
- Responsive chuẩn: không được tràn ngang ở mọi khổ từ 320px (iPhone SE) → desktop, cả iPhone xoay ngang. Bảng/diagram/code chỉ cuộn ngang **bên trong** khung của chúng (`.tbl-wrap`, `figure.diagram`, `pre`). Chuỗi dài không có khoảng trắng (ARN, path, lệnh) phải tự xuống dòng (`overflow-wrap:anywhere` đã có cho `code` và `.cheat`). Header: các nút không được co lại, chỉ phần brand được rút gọn.
- Hỗ trợ light/dark mode.

## PWA (cài lên iPhone)

- Trang được đóng gói dạng **PWA**: `manifest.webmanifest`, `sw.js` (service worker), `icons/` (nguồn: `icons/icon.svg`).
- `sw.js`: trang (index.html) **network-first** → sửa nội dung xong deploy là app tự nhận bản mới khi có mạng; offline thì dùng bản cache. Chỉ tăng `CACHE` version khi đổi danh sách file `PRECACHE`.
- Giữ tương thích iPhone: dùng biến safe-area (`--st`, `--sl`, `--sr`, `--sbm`) cho phần tử sát mép; không bỏ `viewport-fit=cover`.
- Diagram mới tự có viewer toàn màn hình (nút ⤢ hoặc chạm vào diagram) — chỉ cần đặt trong `<figure class="diagram">` với `viewBox` đúng. Viewer zoom bằng CSS transform rồi vẽ lại SVG khi dừng thao tác (giữ nét); không đổi cơ chế này sang đổi `width` liên tục.
- `tools/build_icons.py` chỉ nhúng icon **đang được dùng** → thêm diagram dùng icon mới thì phải chạy lại script.
- Host trên GitHub Pages (HTTPS bắt buộc cho service worker). Mở file trực tiếp (file://) vẫn chạy nhưng không có offline cache.


## Luyện đề thi thử (practice exams)

- Nguồn câu hỏi: `exams/exam-N.json` (song ngữ, schema ghi ở đầu `tools/build_exams.py`). **Không sửa tay `exams.js`** — chạy `python3 tools/build_exams.py` để validate (đủ VI/EN, số đáp án, `ref` phải là id section có thật) và đóng gói thành `exams.js`. Script cũng tự cập nhật số đề ở nút hero (`<span data-exam-count>`).
- `exams.js` được `index.html` tải lazy khi mở màn hình Luyện đề (chạy được cả file://); `sw.js` cache nó network-first.
- Format theo exam guide SOA-C03: 65 câu, 130 phút, thang 100–1000, đạt 720; multiple choice (4 lựa chọn) và multiple response (5–6 lựa chọn, "Choose TWO/THREE", chấm đúng hết mới tính). Phân bổ domain 22/22/22/16/18 % → 14/14/14/11/12 câu mỗi đề.
- 2 chế độ: **Thi thật** (đếm giờ, chỉ hiện đáp án sau khi nộp) và **Luyện tập** (mỗi câu có nút Kiểm tra / Xem đáp án, tuỳ chọn "Hiện đáp án khi chọn" lưu ở `localStorage` `exam-autoreveal`).
- **Ôn tập theo mục / câu sai**: mỗi câu có id ổn định (`<exam id>:<hash stem EN>`); kết quả từng câu lưu ở `localStorage` `exam-qstat` (`{qid:[lần làm, lần sai, lần cuối đúng 0|1]}`). Màn Luyện đề có thẻ "Ôn tập thông minh" (Ôn câu sai, Mục yếu nhất, Luyện theo mục); lượt luyện theo bộ câu lưu ở `exam-state-drill` (không vào lịch sử thi). Cuối mỗi section có nút "Luyện n câu của mục này" — số câu lấy từ `<script type="application/json" id="exam-refs">` do `tools/build_exams.py` tự đồng bộ (không sửa tay).
- Bảng trên điện thoại (≤600px) tự chuyển thành thẻ (mỗi dòng 1 thẻ, nhãn cột sinh bằng JS từ hàng tiêu đề) → mọi bảng mới phải có **hàng đầu là `<th>`**, cột đầu là tên dòng.
- Câu hỏi phải **tự soạn** (không chép từ trang luyện thi/dump), chỉ dùng kiến thức có trong ghi chú; mỗi câu có giải thích cho từng lựa chọn + `ref` về mục để ôn. Khi học thêm Phần mới (VPC, Route 53, CloudFormation…), bổ sung câu hỏi cho domain tương ứng.

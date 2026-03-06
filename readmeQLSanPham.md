#  DỰ ÁN QUẢN LÝ SẢN PHẨM THAM KHẢO (TASK 530A)

## 1. Mô tả Dự án 

Dự án này là giao diện người dùng (UI) dạng bảng để quản lý và hiển thị danh sách sản phẩm tham khảo. Dự án tập trung vào việc thực hành kỹ năng **gọi và xử lý API (AJAX)**, **làm việc với thư viện bảng tương tác (DataTables)**, và **xử lý logic lọc dữ liệu cục bộ** bằng JavaScript (jQuery).

![overview](/image/giaodien.png)

---

## 2. Công nghệ Sử dụng 

| Công nghệ | Mục đích |
| :--- | :--- |
| **HTML5/CSS3** | Cấu trúc và định dạng cơ bản của trang web. |
| **JavaScript (jQuery)** | Xử lý logic nghiệp vụ, gọi API và tương tác DOM. |
| **Bootstrap 4** | Thiết kế giao diện responsive và các thành phần UI (Table, Form, Modal, Button). |
| **Font Awesome 5** | Cung cấp các biểu tượng hành động (Edit, Delete). |
| **DataTables** | Hiển thị dữ liệu dạng bảng tương tác (phân trang, tìm kiếm, sắp xếp) với ngôn ngữ tiếng Việt. |
| **Mock API** | Nguồn dữ liệu giả lập cho Products, Countries, Categories (Base URL: `https://63b401c1ea89e3e3db539072.mockapi.io/api/v1/`). |

---

## 3. Các Chức năng Chính 

| Chức năng | Mô tả | Trạng thái |
| :--- | :--- | :--- |
| **Hiển thị Danh sách** | Tải và hiển thị danh sách sản phẩm với các thông tin chi tiết (Mã SP, Tên SP, Giá, Ảnh) bằng DataTables. | Hoàn thành |
| **Tra cứu Map** | Hiển thị tên **Nhóm sản phẩm** và **Quốc gia** thay vì ID bằng cách sử dụng Map đã tải từ API. | Hoàn thành |
| **Lọc Dữ liệu** | Lọc danh sách sản phẩm theo **Quốc gia** và **Nhóm sản phẩm** đã chọn. | Hoàn thành |
| **Xem Chi tiết (Modal)** | Khi nhấn nút **Edit** (bút chì), hiển thị Modal chứa toàn bộ thông tin chi tiết của sản phẩm. | Hoàn thành |

### Ảnh chụp Giao diện Hoàn chỉnh
![overview](/image/nhómsanpham.png)
![overview](/image/chonquopgia.png)
![overview](/image/thongtinsanpham.png)
![overview](/image/xoasanpham.png)


---

## 4. Giải thích Code các Method Quan trọng 

Các phương thức chính được viết bằng JavaScript/jQuery để xử lý luồng dữ liệu.


### 4.1. `loadCountries()` & `loadCategories()`

* **Mục đích:** Tải dữ liệu tham chiếu (Master Data).
* **Logic:**
    * Gọi API `/countries/` và `/categories/` bằng AJAX.
    * Tạo và lưu dữ liệu vào các đối tượng Map toàn cục (`gCountryMap`, `gCategoryMap`) dưới định dạng `{id: name}`.
    * Sử dụng dữ liệu này để điền vào các `select` box lọc.
    * Sau khi tải xong cả hai, tiếp tục gọi `loadProducts()`.

### 4.2. `loadProducts()`

* **Mục đích:** Tải và lưu dữ liệu chính.
* **Logic:** Gọi API `/products/`, lưu kết quả vào mảng toàn cục `gProductList`, sau đó gọi `initializeDataTable()`.

### 4.3. `initializeDataTable(productsData)`

* **Mục đích:** Khởi tạo bảng DataTables.
* **Logic Chính:**
    * Sử dụng hàm `render` tùy chỉnh cho các cột:
        * **STT:** Dùng `meta.row + meta.settings._iDisplayStart + 1` để tính STT động.
        * **Nhóm SP/Quốc gia:** Dùng `gCategoryMap[data]` và `gCountryMap[data]` để tra cứu tên.
        * **Giá:** Dùng `$.fn.dataTable.render.number` để định dạng tiền tệ.
        * **Action:** Trả về HTML cho các nút **Edit** và **Delete** với `data-id` chứa ID sản phẩm.
    * Cấu hình `language.url` trỏ đến file `./Vietnamese.json` để Việt hóa giao diện.

### 4.4. Xử lý Sự kiện Lọc (`#btn-filter`)

* **Mục đích:** Lọc dữ liệu hiển thị.
* **Logic:**
    * Lấy giá trị ID từ các ô lọc.
    * Thực hiện lọc trên mảng **`gProductList`** bằng hàm `filter()` của JavaScript.
    * Gọi lại **`initializeDataTable(filteredList)`** để tái tạo DataTable với dữ liệu đã lọc.

### 4.5. Xử lý Sự kiện Xem Chi tiết (`.edit-btn`)

* **Mục đích:** Hiển thị Modal chi tiết.
* **Logic:**
    * Lấy ID sản phẩm từ nút được click (`$(this).data('id')`).
    * Tìm đối tượng sản phẩm trong `gProductList` bằng `find()`.
    * Điền dữ liệu vào các trường trong `#detail-modal`, bao gồm cả tra cứu tên Quốc gia/Nhóm sản phẩm từ Map.
    * Hiển thị Modal.
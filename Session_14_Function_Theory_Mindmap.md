# Hệ Thống Kiến Thức: Session 14 - Function (Lý Thuyết)

Tài liệu hệ thống hóa toàn bộ kiến thức lý thuyết của **Session 14: Function** trong lập trình Python. Cấu trúc được thiết kế chi tiết, trực quan, phục vụ việc ôn tập hoặc import trực tiếp vào các phần mềm sơ đồ tư duy (Xmind, MindMup, GitMind).

---

## 📌 CHỦ ĐỀ TRUNG TÂM: PYTHON FUNCTIONS (HÀM TRONG PYTHON)

### 🌴 1. Tổng Quan Về Function (Lesson 01)
* **Khái niệm (Definition):**
    * Là một khối mã lệnh (block of code) độc lập, có tổ chức và có thể tái sử dụng nhiều lần trong chương trình.
    * Hàm chỉ chạy khi nó được gọi đích danh.
* **Lợi ích cốt lõi (Benefits):**
    * **Tái sử dụng mã nguồn (Reusability):** Tránh lặp lại code, tuân thủ nguyên lý *DRY (Don't Repeat Yourself)*.
    * **Tính mô-đun (Modularity):** Chia nhỏ một chương trình lớn phức tạp thành các hàm nhỏ, dễ quản lý và bảo trì.
    * **Tăng tính đọc hiểu (Readability):** Giúp code sạch sẽ, cấu trúc rõ ràng, người khác nhìn vào dễ hiểu luồng xử lý.
* **Cú pháp khai báo hàm (Function Definition):**
    * Sử dụng từ khóa `def` để bắt đầu.
    ```python
    def ten_ham(tham_so_1, tham_so_2):
        # Khối lệnh xử lý bên trong hàm (Indented block)
        # ...
        pass
    ```
    * *Quy tắc đặt tên hàm:* Sử dụng chữ thường, các từ cách nhau bằng dấu gạch dưới (`snake_case`). Tên nên bắt đầu bằng một động từ (Ví dụ: `tinh_tong`, `get_user_info`, `print_report`).
* **Cách gọi hàm (Function Call):**
    * Viết tên hàm kèm theo cặp dấu ngoặc đơn và truyền đối số (nếu có).
    * Ví dụ: `ten_ham(val1, val2)`

### 🌴 2. Tham Số & Đối Số - Parameter & Argument (Lesson 02)
* **Phân biệt khái niệm:**
    * **Parameter (Tham số):** Là biến số được khai báo trong cặp ngoặc `()` ở phần **định nghĩa/khai báo** hàm. Nó đóng vai trò như biến đại diện hứng dữ liệu.
    * **Argument (Đối số):** Là giá trị thực tế (dữ liệu thật) được truyền vào hàm tại thời điểm **gọi** hàm.
* **Các loại đối số khi gọi hàm:**
    * **Positional Arguments (Đối số theo vị trí):**
        * Giá trị được truyền vào theo đúng thứ tự của tham số lúc định nghĩa.
        * *Ví dụ:* Nếu hàm định nghĩa `def bds(a, b):`, gọi `bds(5, 10)` thì `a=5`, `b=10`.
    * **Keyword Arguments (Đối số theo từ khóa):**
        * Truyền giá trị kèm theo tên tham số một cách tường minh bằng toán tử `=`.
        * Không quan trọng thứ tự truyền.
        * *Ví dụ:* `bds(b=10, a=5)` vẫn cho ra kết quả chính xác tương tự.
* **Tham số mặc định (Default Parameters):**
    * Cho phép gán sẵn giá trị mặc định cho tham số ngay khi khai báo hàm.
    * Nếu khi gọi hàm người dùng không truyền đối số đó, hàm sẽ tự động lấy giá trị mặc định.
    * *Cú pháp:* `def hello(name="Khách"): print("Xin chào", name)`
    * *Quy tắc quan trọng:* Tham số mặc định bắt buộc phải được đặt **sau** tất cả các tham số thông thường (non-default parameters).

### 🌴 3. Giá Trị Trả Về - Return Value (Lesson 03)
* **Từ khóa `return`:**
    * Dùng để gửi kết quả xử lý của hàm ngược trở lại nơi gọi hàm.
    * Kết thúc và **thoát khỏi hàm ngay lập tức**. Mọi câu lệnh nằm phía sau từ khóa `return` trong cùng một khối hàm đều bị bỏ qua (unreachable code).
* **Các kịch bản trả về của hàm:**
    * **Hàm không có từ khóa `return` (hoặc gọi `return` trống):**
        * Mặc định Python sẽ trả về giá trị đặc biệt là `None`.
    * **Trả về một giá trị đơn lẻ:**
        * Trả về một biến, một số, một chuỗi, một list,...
        * *Ví dụ:* `return a + b`
    * **Trả về nhiều giá trị đồng thời:**
        * Bản chất là phân tách các giá trị bằng dấu phẩy `,`.
        * *Ví dụ:* `return x, y, z`
        * Python sẽ tự động đóng gói (pack) các giá trị này lại và trả về dưới dạng một kiểu dữ liệu cấu trúc là **Tuple**.

### 🌴 4. Phạm Vi Biến - Scope: Global vs Local (Lesson 04)
* **Local Scope (Phạm vi cục bộ):**
    * Gồm các biến được khai báo và định nghĩa ở **bên trong** một hàm.
    * Các biến này chỉ tồn tại và có thể truy cập được ở nội bộ hàm đó.
    * Biến cục bộ sẽ bị giải phóng (xóa khỏi bộ nhớ) ngay khi hàm kết thúc vòng đời chạy của nó.
* **Global Scope (Phạm vi toàn cục):**
    * Gồm các biến được khai báo ở **bên ngoài** tất cả các hàm (cấp độ cao nhất của file script).
    * Có thể truy cập (đọc dữ liệu) từ bất kỳ đâu trong chương trình, bao gồm cả từ bên trong các hàm.
* **Từ khóa `global`:**
    * Theo mặc định, bên trong một hàm ta chỉ có thể *đọc* biến global chứ không thể *thay đổi/ghi đè* giá trị của nó. Nếu cố tình gán, Python sẽ tự hiểu đó là tạo một biến local trùng tên.
    * Để thay đổi giá trị của một biến Global ngay trong không gian của hàm Local, ta phải dùng từ khóa `global` trước tên biến đó.
    * *Ví dụ:*
      ```python
      dem = 0
      def tang_so():
          global dem
          dem += 1
      ```

### 🌴 5. Docstring & Best Practice (Lesson 05)
* **Docstring (Documentation String):**
    * Là chuỗi văn bản dùng để ghi chú, giải thích tài liệu cho hàm.
    * Được đặt ngay tại dòng đầu tiên bên trong thân hàm, bao bọc bởi cặp 3 dấu nháy kép `""" ... """`.
    * *Nội dung cần có:* Giải thích chức năng tổng quan của hàm, ý nghĩa và kiểu dữ liệu của các tham số (`Args`), ý nghĩa của giá trị trả về (`Returns`).
    * *Cách truy xuất:* Có thể đọc docstring bằng hàm `help(ten_ham)` hoặc gọi thuộc tính `ten_ham.__doc__`.
* **Best Practices (Quy chuẩn viết hàm chuyên nghiệp):**
    * **Single Responsibility Principle (Nguyên lý đơn nhiệm):** Mỗi hàm chỉ nên thực hiện một nhiệm vụ duy nhất và làm thật tốt nhiệm vụ đó. Không gộp quá nhiều logic tạp nham vào một hàm.
    * **Giới hạn độ dài:** Một hàm lý tưởng không nên quá dài (thường dưới 30 dòng code) để đảm bảo tính dễ đọc và bảo trì. Nếu quá dài, hãy cân nhắc chia nhỏ tiếp thành các hàm phụ.
    * **Đặt tên có nghĩa:** Tránh đặt tên vô nghĩa (`f1()`, `func()`, `xyz()`). Tên hàm phải thể hiện rõ hành động/chức năng.
    * **Tránh lạm dụng biến toàn cục (Global variables):** Việc lạm dụng biến global khiến các hàm phụ thuộc lẫn nhau một cách lỏng lẻo, dễ gây lỗi hệ thống khó kiểm soát (Side effects). Thay vào đó, hãy truyền nhận dữ liệu tường minh thông qua parameters và return values.

---
*Tài liệu được biên soạn chi tiết phục vụ cho sinh viên hoàn thành bài tập Mindmap Session 14.*

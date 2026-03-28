# Toàn bộ kiến thức database

## Cùng là SELECT COUNT(*) FROM FAST và SLOW đều có 0 bản ghi nhưng hiệu năng thực hiện cùng 1 câu lệnh khác nhau?
- Tưởng là chân lý: "Khi tối ưu cơ sở dữ liệu thì phụ thuộc khá nhiều vào số bản ghi của một bảng?" (sai nhé)
- Các bước thông thường để tối ưu một câu lệnh
- Phải biết được câu lệnh đấy khi thực hiện phải duyệt qua bao nhiêu block memory, bao nhiêu block vật lý
- Bật set autotrace on để xem
- Câu lệnh của bảng fast là quét full bảng (full table scan), cost 2, không tiêu tốn physical reads nào (tức là không đọc xuống disk), và cũng gần như đọc tức thì trên memory
- Câu lệnh trên bảng slow chậm hơn mất khoảng hơn 8s bởi vì nó mất rất nhiều thời gian để quét hết các block dữ liệu, lượng block rất nhiều
- Tại sao cùng 0 bản ghi mà số lượng block lại nhiều thế?
- Trong kiến trúc oracle database, bản chất khi tìm câu lệnh kết quả thì nó sẽ quét theo block để nó tìm
- Khái niệm về high water mark, khi insert dữ liệu vào thì số segment nở dần, block dữ liệu cứ nở dần ra. Và khi ta xóa dữ liệu đi (dùng câu lệnh DELETE) thì high water mark đánh dấu cái mốc dữ liệu có thể chứa nó không giảm xuống (Dữ liệu bị phân mảnh)

## Kiến trúc của oracle database
- Gồm 3 phần chính: Kiến trúc phần bộ nhớ, kiến trúc process, và kiến trúc phần vật lý.
- Bản chất database là phần vật lý, gồm 1 tập các file vật lý (data file).
- Người dùng muốn tương tác với file vật lý này, thì không thể chọc trực tiếp vào các data file này để chỉnh sửa dữ liệu được. Mà phải qua một ông trung gian **DATABASE INSTANCE**
- **DATABASE INSTANCE**: Gồm 2 phần chính: phần memory (bộ nhớ trên ram), phần background process để định kỳ tương tác với vùng nhớ trên memory và tương tác với các file vật lý.
- Trong kiến trúc của phần memory gồm 2 phần:
+ SGA (Shared Global Area): Phần bộ nhớ dùng chung, tất cả các process trong DB đều chia sẻ vùng bộ nhớ dùng chung này
+ PGA (Program Global Area): Vùng bộ nhớ dùng riêng, từng cái process trong DB có một PGA dùng riêng
+ Trong SGA gồm:
+ Shared pool: là vùng nhớ mà khi người dùng gửi câu lệnh lên, thì session đó sẽ đi vào vùng shared pool để phân tích câu lệnh. Kiểm tra cú pháp, kiểm tra quyền truy cập object, các bảng, phân tích đường đi để thực hiện câu lệnh (Execution plan) rồi chọn đường đi tối ưu nhất
+ Database buffer cache: Dùng để cache các block dữ liệu từ các file vật lý (dạng block dữ liệu). Đọc ghi trên cache thì hiệu năng tốt hơn là xử lý dưới disk. Giúp giảm đọc/ghi disk
+ Redo Log buffer: Dùng để lưu các thông tin thay đổi trên hệ thống. Khi thực thi các câu lệnh DML, DDL (Update, Insert, Alter,...)
+ Large Pool: Là thiết kế để dùng riêng cho các hoạt động cần nhiều tài nguyên I/O (các hoạt động backup, restore, parallel query) (các câu lệnh XA interface,...)
+ Các vùng nhớ khác (ít dùng): stream pool dùng để lưu các thông tin về cấu hình oracle stream, java pool
+ Trong PGA gồm:
+ Session Memory: Thông tin session user login, permission, context
+ Private SQL Area: Lưu bind variables, trạng thái thực thi SQL
+ Work Area (quan trọng nhất): Dùng cho SORT, HASH JOIN, GROUP BY

- Cách nhớ nhanh:
| SGA           | PGA                |
| ------------- | ------------------ |
| Shared        | Private            |
| Chung cho DB  | Riêng từng session |
| Cache dữ liệu | Xử lý logic        |

- Phần vật lý trong oracle datafile gồm các file sau:
+ Control file (tấm bản đồ của database): Lưu thông tin tên database, lưu đường dẫn chi tiết của các datafile, đường dẫn chi tiết các redo log file, thông tin checkpoint, character set,...
+ Data file: Lưu trữ các thông tin, data sẽ được load từ data file lên buffer cache. Lưu table, index, data.
+ Redo log file: Dùng để lưu data của redo log buffer, chứa các thông tin thay đổi của DML, DDL để phục vụ recovery (không phải backup)
+ Archive Log file: Bản copy của redo log dùng để restore point-in-time
+ Parameter file: Dùng để lưu thông tin cấu hình của database (phân vùng SGA bao nhiêu GB, PGA bao nhiêu GB, các số process để tối ưu database)
+ Backup file: Dùng để backup và restore (bản sao của Redo log file, data file)
+ Password file: Để lưu thông tin của những user quản trị. Phải lưu vào đây vì nếu lưu thông tin user quản trị lưu trong cơ sở dữ liệu thì lúc database bị tắt thì user đó không thể xác thực được. Phải dùng cơ chế xác thực bên ngoài cho các user quản trị.
+ Alert log file và trace file: Lưu các thông tin cảnh báo trong quá trình database hoạt động.

- Các tiến trình trong database:
+ Tiến trình DB writer: Định kỳ thực hiện ghi database buffer cache xuống data file. Lúc nào thì ghi? Ghi khi quá nhiều dirty block (block đã bị sửa đổi), khi checkpoint xảy ra
+ Tiến trình log writer: Ghi cho các trường hợp khi gõ lệnh **commit**, ghi vào redo log file. Ghi khi xảy ra hiện tượng switch log. Ghi khi đầy 1/3 redo log buffer. Ghi khi trước DB writer ghi
+ Tiến trình đẩy redo log file đẩy xuống backup file
+ Tiến trình về checkpoint: Định kỳ save game lại. Ghi định kỳ thông tin SCN các trạng thái của database vào control file, và ghi vào các data file header (metadata)
+ Tiến trình SMON (System Monitor): Recovery khi crash, Clean temporary segment
+ Tiến trình PMON (Process Monitor): Dọn dẹp session chết, rollback transaction chưa commit
+ Tiến trình ARCn (Archiver): Copy Redo Log → Archive Log để phục vụ recovery
+ Tiến trình RECO (Recovery Process): Xử lý distributed transaction lỗi

                USER (SQL)
                     │
                     ▼
            ┌────────────────────┐
            │     INSTANCE       │
            └────────────────────┘
                     │
  ┌───────────────┼─────────────────────┐
  ▼               ▼                     ▼

┌──────────┐   ┌──────────┐      ┌────────────────┐
│   SGA    │   │   PGA    │      │   PROCESSES    │
└──────────┘   └──────────┘      └────────────────┘
    │               │                    │

    ▼               ▼                    ▼

┌──────────────────────────────┐   ┌─────────────────────┐
│        SGA COMPONENTS        │   │ BACKGROUND PROCESS  │
├──────────────────────────────┤   ├─────────────────────┤
│ Shared Pool                  │   │ DBWR  → datafile    │
│ Buffer Cache                 │   │ LGWR  → redo log    │
│ Redo Log Buffer              │   │ CKPT  → checkpoint  │
│ Large Pool                   │   │ SMON  → recovery    │
│ Java Pool                    │   │ PMON  → cleanup     │
│ Streams Pool                 │   │ ARCn  → archive log │
└──────────────────────────────┘   └─────────────────────┘

                     │
                     ▼

            ┌──────────────────────┐
            │   PHYSICAL DATABASE  │
            └──────────────────────┘
                     │
     ┌───────────────┼────────────────────────┐
     ▼               ▼                        ▼

┌──────────┐   ┌────────────┐       ┌──────────────┐
│ Datafile │   │ Redo Log   │       │ Control File │
└──────────┘   └────────────┘       └──────────────┘
                    │
                    ▼
            ┌────────────┐
            │ Archive Log│
            └────────────┘

## Result Cache dùng để cache lại kết quả của các query
- SELECT /*+ RESULT_CACHE */ count(*) from emp;
- Cache lại kết quả count(*) của bảng đó để lần tới có query thì lấy trong cache luôn

## Có những thứ còn chậm hơn cả full table scan
- SELECT * FROM EMPLOYEE ORDER BY SALARY
- Vì salary chưa được index nên khi sử dụng order by trên cột salary, optimizer phải quét full table scan + sort order với salary (cpu tăng, cost tăng)
- Tuy nhiên khi đánh index trên cột salary rồi nhưng query vẫn chậm, không ăn index vì cột salary có quá nhiều dữ liệu trùng nhau (80% dữ liệu trùng nhau) nên index trên salary là vô nghĩa
- Có thể thay thế bằng cách CREATE INDEX idx_salary_cover ON emp(salary, name, age);
- Hoặc dùng SELECT * FROM emp ORDER BY salary LIMIT 10; sẽ tối ưu hơn.
- Việc chọn column để đánh index rất quan trọng, đặc biệt trong khi xử lý tính toán sắp xếp

## Làm thế nào tối ưu tiến trình Insert trong hệ thống Production? (Bài toán đẩy dữ liệu từ kết quả câu select -> bảng khác)
- Đầu tiên khi insert bị chậm thì phải check lock đầu tiên, lock conflict xảy ra khi thực hiện DML (Update, Insert, Delete)
- Lock conflict bị khi insert bị trùng id hoặc trùng email, username hoặc phone_number
- Kiểm tra về trigger, xem những bảng ta insert có trigger ko? có thể trong lúc insert bảng này thì nó phải trigger insert bảng khác trước
- Đánh giá xem các câu lệnh SQL của mình có sử dụng những cái HINT không?
- INSERT INTO NEW_TABLE SELECT * FROM OLD_TABLE (mất 4s)
- INSERT /*+ APPEND */ INTO NEW_TABLE SELECT * FROM OLD_TABLE (mất 1.2s)
- Thực hiện insert 1 triệu lần, mỗi lần insert 1 bản ghi hay thực hiện 1 lần insert 1 triệu bản ghi?
- Tần suất commit ảnh hưởng đến hiệu năng rất nhiều, nên insert xong hết rồi mới commit
- INSERT INTO emp_bk(emp_no, ename) SELECT id, last_name FROM emp WHERE salary < 500 rất chậm vì câu select bị chậm
- Quá nhiều index trên 1 bảng nên câu insert sẽ rất chậm, vấn đề constraint cũng ảnh hưởng đến hiệu năng insert

## Dùng Index để xử lý Lock đối với Table có Foreign Key
- Sai lầm đầu tiền: Thiết kế cơ sở dữ liệu quan hệ RDBMS, tuy nhiên các bảng có mối quan hệ cha con thì ae mình k đánh index trên cột foreign key
- Bảng cha có 1 cột duy nhất PID (primary-key), bảng con có 1 cột là CID (primary-key) và có thêm foreign-key trỏ sang bảng cha
- Tuy nhiên trong lúc thiết kế k đánh index trên cột CID của bảng con
- Đẩy dữ liệu vào bảng cha trước (+commit) và bảng con sau đó tạo 1 transaction insert nhưng chưa commit. Sau đó bảng cha thực hiện câu lệnh delete thì bị treo
- Tạo index không chỉ làm tăng tốc câu lệnh mà còn giải quyết vấn đề lock ở bảng cha (cụ thể insert record ở bảng con (chưa commit) và xoá record ở bảng cha)

## Table bị phân mảnh có phải luôn ảnh hưởng xấu đến hiệu năng hay không?
- Tại sao bảng của tôi lại bị phân mảnh?
- Phân mảnh có ảnh hưởng đến hiệu năng k?
- Có phải lúc nào phân mảnh thì các câu lệnh của tôi bị chậm đi không?
- Nếu như bảng của tôi bị phân mảnh, và tôi tiếp tục insert các dữ liệu vào bảng thì chuyện gì xảy ra? Việc phân mảnh có bị tồi tệ hơn không?
- Có các cách thức nào để chống phân mảnh của 1 bảng?

### 1. Phân mảnh (fragmentation) là gì?
- Phân mảnh là tình trạng dữ liệu trong bảng hoặc index không còn được lưu trữ liên tục / tối ưu trên disk nữa.
- Có 2 loại chính:
    - Internal fragmentation (phân mảnh bên trong) → Page có nhiều khoảng trống (free space) không dùng
    - External fragmentation (phân mảnh bên ngoài) → Dữ liệu bị “rải rác”, không còn liền mạch
- Hình dung đơn giản:
    - Ban đầu: dữ liệu nằm liền nhau (đọc rất nhanh)
    - Sau nhiều lần update/delete: giống ổ cứng bị “lỗ chỗ”

### 2. Tại sao bảng bị phân mảnh?
- DELETE nhiều: Xóa dữ liệu → tạo ra “lỗ trống”, DB không phải lúc nào cũng thu hồi ngay
- UPDATE làm tăng kích thước row: UPDATE users SET description = 'text dài hơn nhiều...' (Row không fit vào chỗ cũ → bị “đẩy đi chỗ khác”)
- INSERT không theo thứ tự index: Đặc biệt với clustered index (InnoDB PK) - INSERT id: 1, 2, 3, 1000, 4, gây page split → phân mảnh
- Random key (UUID): UUID phân bố ngẫu nhiên → ghi dữ liệu lung tung, Đây là nguồn gây fragmentation rất lớn

### 3. Phân mảnh có ảnh hưởng đến hiệu năng không?
- CÓ – nhưng không phải lúc nào cũng đáng kể

Khi nó ảnh hưởng:
- Scan bảng lớn → phải đọc nhiều page hơn
- Index scan → mất locality → đọc disk nhiều hơn
- Cache (buffer pool) kém hiệu quả

Kết quả:
- Query chậm hơn
- I/O tăng

Khi nó KHÔNG đáng kể:
- Bảng nhỏ
- Query dùng index tốt
- DB cache đủ lớn

### 4. Có phải lúc nào phân mảnh cũng làm query chậm?
KHÔNG

- Sai lầm phổ biến: “Thấy fragmentation → phải fix ngay”
- Fix khi Full table scan bảng lớn, Index heavily used
- Fragmentation chỉ là một yếu tố, không phải root cause duy nhất

### 5. Nếu bảng đã phân mảnh và tiếp tục INSERT thì sao?
Phụ thuộc vào kiểu insert:

- Insert sequential (AUTO_INCREMENT):
    - DB tận dụng các page cuối
    - Fragmentation không tệ hơn nhiều

- Insert random (UUID, random key):
    - Gây page split liên tục
    - Fragmentation sẽ ngày càng tệ hơn

- Có delete trước đó:
    - Insert có thể reuse khoảng trống → OK
    - hoặc không fit → tiếp tục phân mảnh

### 6. Cách chống phân mảnh
- Sử dụng Move Table space:
    - Các constraint vẫn ngon
    - Loại bỏ phân mảnh của table
    - Tuy nhiên bị hỏng index (index UNUSABLE). Khắc phục bằng rebuild index (ALTER INDEX IDX1 REBUILD)
    - Chấp nhận downtime bảng đó
- Thiết kế key tốt:
    - Quan trọng nhất dùng AUTO_INCREMENT, hoặc UUID v7 / ULID (ordered)
    - Tránh UUID v4 random
- Index hợp lý:
    - Tránh quá nhiều index
    - Index càng nhiều → càng dễ fragment
- Rebuild / Optimize table:
    - OPTIMIZE TABLE your_table; (Mysql)
    - VACUUM FULL; (PostgreSQL)
    - ALTER INDEX REBUILD; (SQL Server)
    - Rebuild lại table + index, Loại bỏ fragmentation (Tốn I/O, Lock table (tùy DB))
- Fill factor (advanced):
    - Để lại khoảng trống trong page
    - Giảm page split
- Partitioning:
    - Chia table lớn thành nhiều phần
    - Giảm fragmentation theo từng partition
- Tránh update làm tăng size:
    - TEXT → hạn chế update tăng size nhiều lần

- Fragmentation không phải lúc nào cũng xấu, nhưng với bảng lớn + workload xấu (random insert/update/delete nhiều), nó có thể làm hiệu năng giảm đáng kể

## Kiểm tra và cập nhật Statistics cho Partition Table - giúp câu lệnh hoạt động hiệu quả
- SELECT table_owner, table_name, partition_name, tablespace_name, num_rows, last_analyzed from dba_tab_partitions WHERE table_owner = 'DATNT'
- exe SYS.DBMS_STATS.GATHER_TABLE_STATS
- Cập nhật Statistics giúp cho trình Optimizer của DB ra chiến lược thực thi đúng đắn nhất, hiệu quả nhất

## Có nên định kỳ Rebuild Index?
- Trong SQL có B-tree index và Bitmap index
- Trong quá trình thực hiện DML thì cây index đc cập nhật, thì cái cây index không còn hiệu quả nữa
- Nên Rebuild Index khi:
    - Fragmentation (phân mảnh) cao Thường > 30% (SQL Server)
    - Bảng có nhiều INSERT / UPDATE / DELETE
    - Query bắt đầu chậm dần theo thời gian
    - Sau các batch lớn (ETL, import data, cleanup)
    - Check fragmentation (sys.dm_db_index_physical_stats) (5–30% → reorganize, 30% → rebuild)
- B-tree Index:
    - Cấu trúc dạng cây cân bằng
    - Dữ liệu được sắp xếp theo thứ tự
    - Mỗi node có nhiều nhánh (không phải chỉ 2 như binary tree)
    - Tìm kiếm theo kiểu log(n)
    - Database sẽ Đi từ root, So sánh giá trị, Đi xuống node phù hợp, Lặp lại đến khi tìm thấy
    - Rất nhanh cho '=', '>', '<', 'BETWEEN', 'ORDER BY'
    - Khi nên dùng B-tree: Cột có giá trị đa dạng (high cardinality) 'user_id', 'email', 'timestamp'
    ```sql
    WHERE user_id = 123
    WHERE created_at BETWEEN ...
    ORDER BY created_at
    ```
    - Khi không hiệu quả: Cột có ít giá trị và lặp lại như: 'gender' (male/female), 'status' (0/1). Vì phải scan nhiều node → gần giống full scan
- Bitmap Index:
    - Bitmap là Dùng bit array (0/1) để biểu diễn dữ liệu
    - Query bằng phép toán bit: 'AND', 'OR', 'NOT'
    - Ví dụ: `WHERE gender = 'male' AND status = 'active'`. Chỉ cần AND 2 bitmap → cực nhanh
    - Khi nên dùng Bitmap:
        - Cột có ít giá trị (low cardinality) (gender, status, country (ít loại))
        - Data warehouse / OLAP: Nhiều query đọc, Ít update
    - Khi không nên dùng:
        - Bảng có nhiều UPDATE / INSERT: Bitmap phải update lại nhiều bit → chậm
        - OLTP system (real-time app)
    - Không phải DB nào cũng support Bitmap:
        - MySQL → không có
        - PostgreSQL → không native (chỉ có bitmap scan, không phải index)
        - Oracle → có Bitmap Index thật
- B-tree = default choice (90% use cases)
- Bitmap = niche, dùng cho analytics

# Phân Tích Hiệu Năng: SELECT 1 Cột vs SELECT *

### 1. Quan Niệm Sai Lầm Phổ Biến
* [cite_start]Đa số mọi người nghĩ rằng `SELECT *` chậm hơn nhiều lần vì phải xử lý nhiều cột hơn[cite: 1, 2].
* [cite_start]Tuy nhiên, cơ sở dữ liệu không đánh giá hiệu năng dựa trên số lượng cột đơn thuần mà dựa vào cách nó thực thi câu lệnh[cite: 2].

---

### 2. Gốc Rễ Của Hiệu Năng: Chiến Lược Thực Thi (Execution Plan)
* [cite_start]Để biết câu lệnh nhanh hay chậm, cần dựa vào **Chiến lược thực thi** – tương tự như việc chọn lộ trình tối ưu trên Google Maps[cite: 3].
* **Chỉ số Cost (Chi phí):** Database sẽ tính toán nhiều cách đi và chọn cách có `cost` thấp nhất. [cite_start]`cost` càng nhỏ, câu lệnh chạy càng nhanh và ít tốn tài nguyên[cite: 4, 8].
* [cite_start]**Tỷ lệ quyết định:** Khoảng **80%** tốc độ của câu lệnh được quyết định bởi chiến lược thực thi, 20% còn lại mới là thời gian truyền tải dữ liệu[cite: 6, 31, 32].

---

### 3. Bảng So Sánh Các Trường Hợp Thực Tế

| Trường hợp | Kết quả so sánh | Bản chất vận hành của Database |
| :--- | :--- | :--- |
| **Không có Index** | **Hiệu năng như nhau** | Hệ thống phải dùng `Sequential Scan` (quét toàn bộ bảng). [cite_start]Chi phí (`cost`) và số bản ghi ước lượng là hệt nhau[cite: 9, 10]. |
| **Có Index trên cột được SELECT** | **SELECT 1 cột nhanh hơn** | Sử dụng giải thuật `Index Only Scan` (chỉ cần đọc dữ liệu trên Index). [cite_start]`SELECT *` phải tốn thêm bước truy cập vào bảng để lấy các cột không có trong Index[cite: 16, 17, 18]. |
| **SELECT cột có Index + cột không có Index** | **Chậm ngang SELECT \*** | Chỉ cần xuất hiện 1 cột nằm ngoài Index, database buộc phải vào bảng (Heap). [cite_start]Khi đã quét bản ghi trong bảng, chi phí lấy 2 cột hay lấy tất cả là tương đương[cite: 20, 21]. |

---

### 4. Những Cơ Chế Kỹ Thuật Quan Trọng
* [cite_start]**Nguyên lý quét bản ghi:** Database khi đã quét một bản ghi trong bảng thì phải quét tất cả các cột của bản ghi đó, không có chuyện chỉ load riêng lẻ một ô dữ liệu[cite: 22].
* **Index Only Scan:** Đây là giải thuật "vàng" có chi phí thấp nhất trong PostgreSQL. [cite_start]Nó xảy ra khi mọi thông tin cần thiết đều nằm trọn trong Index[cite: 25].
* [cite_start]**Sự nhạy cảm của Index:** Chỉ cần thay đổi một cột trong điều kiện `WHERE` hoặc `SELECT` mà cột đó không nằm trong Index, câu lệnh có thể chậm đi hàng trăm lần[cite: 27, 34].

---

### 5. Lời Khuyên Ứng Dụng (Best Practices)
1. [cite_start]**Sử dụng Covering Index:** Thiết kế Index bao phủ các cột thường xuyên xuất hiện trong phần `SELECT` để tận dụng `Index Only Scan`[cite: 32, 33].
2. [cite_start]**Luôn dùng EXPLAIN:** Trước khi triển khai lên môi trường Production, bắt buộc phải kiểm tra chiến lược thực thi của câu lệnh[cite: 7, 33].
3. [cite_start]**Ưu tiên chiến lược thực thi hơn số lượng cột:** Đừng chỉ tập trung vào việc bớt cột, hãy tập trung vào việc làm sao để Database chọn được "đường đi" ngắn nhất[cite: 28, 29].

# Tóm tắt: Kỹ thuật Tối ưu Index trong PostgreSQL

## 1. Tổng quan về Index
* [cite_start]**Khái niệm:** Index là kỹ thuật kinh điển, dễ thực hiện nhất để tối ưu hóa hiệu năng truy vấn mà hầu hết lập trình viên đều từng nghe qua[cite: 1].
* [cite_start]**Thực trạng:** Tuy phổ biến, nhưng số lượng người thực sự hiểu rõ cách vận dụng Index hiệu quả trong thực tế là không nhiều[cite: 1].
* [cite_start]**Ví dụ minh họa:** Index giống như bảng danh mục ở sảnh tòa nhà 50 tầng, giúp tìm nhanh số phòng của một công ty mà không cần đi tìm từng tầng một[cite: 3, 4].

## 2. Cách kiểm tra tính hiệu quả của Index
* [cite_start]Không phải cứ tạo Index là hệ thống sẽ sử dụng; thực tế nhiều Index được đánh nhưng không mang lại hiệu quả[cite: 3].
* [cite_start]**Công cụ kiểm tra:** Cần sử dụng lệnh `EXPLAIN` để kiểm tra chiến lược thực thi (Execution Plan) của câu lệnh SQL[cite: 2, 10].
* [cite_start]**Chỉ số quan trọng:** Dựa vào kết quả trả về để biết hệ thống có thực sự sử dụng Index hay không thông qua các thông số về chi phí (Cost)[cite: 2, 11].

## 3. Tầm quan trọng của thứ tự cột trong Multi-column Index
[cite_start]Thứ tự các cột xuất hiện trong một Index nhiều cột (Composite Index) có ảnh hưởng mang tính quyết định đến hiệu năng truy vấn[cite: 7, 11].

| Kịch bản truy vấn | Ảnh hưởng của thứ tự cột |
| :--- | :--- |
| **Tìm kiếm trên tất cả các cột** | [cite_start]Nếu câu lệnh `WHERE` chứa đầy đủ các cột có trong Index thì thứ tự không quá quan trọng, hiệu năng vẫn tương đương[cite: 13]. |
| **Tìm kiếm trên một phần cột** | [cite_start]Nếu chỉ tìm kiếm dựa trên một số cột nhất định, thứ tự cột trong Index sẽ quyết định việc Index đó có được sử dụng tối ưu hay không[cite: 14]. |

### Kết quả Demo thực tế:
* [cite_start]**Trường hợp Index chưa tối ưu:** Chi phí thực thi (Cost) ở mức rất cao, khoảng **4835.47**[cite: 10].
* [cite_start]**Trường hợp Index tối ưu (Đảo thứ tự):** Chi phí thực thi giảm mạnh xuống chỉ còn **8.44**[cite: 11].
* [cite_start]**Kết luận:** Chỉ bằng việc thay đổi thứ tự cột, hiệu năng có thể chênh lệch hàng trăm lần dù cùng sử dụng Index trên các cột đó[cite: 11, 16].

## 4. Chiến lược thiết kế Index
[cite_start]Để xây dựng một Index hiệu quả, người thiết kế cần có chiến lược rõ ràng[cite: 14, 17]:
* [cite_start]**Phân tích dữ liệu:** Đánh giá sự tăng trưởng của dữ liệu và các cột thường xuyên được người dùng tìm kiếm[cite: 17].
* [cite_start]**Xác định điều kiện:** Tìm ra những cột hay đi kèm với nhau trong các điều kiện truy vấn để làm đầu vào cho Composite Index[cite: 17, 18].
* [cite_start]**Thử nghiệm:** Với các Index nhiều cột (ví dụ 4 cột), cần thử nghiệm các tổ hợp thứ tự khác nhau để tìm ra phương án tối ưu nhất[cite: 15].

# 3 Yếu tố làm DATABASE nhanh

1. Hiểu và sử dụng DATABASE cách
2. Câu lệnh SQL phải nhanh
3. Các câu lệnh SQL đều phải nhanh (có nhiều trường hợp từng câu lệnh rất nhanh, nhưng đi với nhau thành rất chậm)

Trường hợp 1: Trên ngân hàng có con máy chủ rất lớn (128GB ram) cài Oracle DB chạy rất chậm, báo với infra thì thấy tài nguyên chạy bình thường 20-30%. Do chưa hiểu cấu hình Oracle DB
- Bản chất của Database là một tập các file trên hệ điều hành
- Người dùng muốn lấy dữ liệu phải qua thằng database instance
- Từ File -> các vùng bộ nhớ để lưu thông tin về data file (buffer cache), các vùng bộ nhớ lưu thông tin những dữ liệu thay đổi về DML (redo buffer)
- Dữ liệu đi từ File vật lý -> phần bộ nhó (bản chất là Memory) (Ram)
- Trường hợp cụ thể Server Ram 128GB nhưng database instance chỉ có 20GB. Lúc nãy dữ liệu chỉ có thể cache quá 20GB
- Trước tiên, đảm bảo DATABASE tận dụng tối đa tài nguyên phần cứng. (Vô nghĩa nếu Database không tận dụng được tối đa tài nguyên)

- Giả sử ban đầu cấp 1 con server 32GB, cài Database ~ 28GB. Sau đó tgian chạy ứng dụng bị chậm thì nâng cấp server 32GB -> 128GB, sau khi nâng ram + bật lại database thì database vẫn ăn cấu hình cũ. Cụ thể là case của Mobiphone

Trường hợp 2: Chết database vì Ram nhiều quá
- Server Ram là 1TB, database là 900GB (Hệ thống chậm lòi) (nghe vô lý???)
- Database có phần bộ nhớ, trong bộ nhớ có rất nhiều bộ nhớ con
- Trong database thông thường thì không bao giờ phải cấu hình từng các phần con con của bộ nhớ. Nếu chúng ta không cấu hình phần đấy, các phần bộ nhớ con sẽ tự động auto-sizing theo kích thước. Nhưng mà do 900GB to quá khiến lúc đầu vùng nhớ con từ bé -> to đùng -> bé, từ đó dẫn đến cạnh tranh quản lý tài nguyên ở database instance. Điều này dẫn đến hệ thống bị chậm. (Vì thế nên cần chặn dưới và chặn trên của các vùng nhớ con)
- Bé quá cũng chậm, to quá cũng chậm.

Vì thế nên phải chọn database, các database khác nhau có các đặc điểm khác nhau
- Oracle vs SQL Server
- Oracle vs PostgreSQL
- PostgreSQL vs MySQL

2. Cách để 1 câu lệnh SQL nhanh
- Bóc tách nhỏ vấn đề
- 6 bước:
Ví dụ: SELECT * FROM users
+ Bước 1: Check cú pháp
+ Bước 2: Check ngữ nghĩa (Biết được câu lệnh của mình định làm gì)
+ Bước 3: Kiểm tra chiến lược thực thi (Plan Cache hoặc Execution Plan) (đã từng chạy chưa ? đã từng chạy rồi thì lấy chạy lại : nếu chưa thì Bước 4)
+ Bước 4: Tạo chiến lược thực thi (có nhiều phương án để đi đến đích)
+ Bước 5: Xây chiến lược thực thi (Chọn chiến lược tốt nhất, cost it nhất, Join bảng nào, query với index hay không,...)
+ Bước 6: Thực thi
Phần 3-4-5-6 hiệu năng nằm ở đây hết.
Bước 4 tạo chiến lược cực kỳ tốn tài nguyên

Bài toán thực tế
1. SELECT * FROM NhanVien WHERE name = 'Dat'
2. SELECT * FROM NhanVien WHERE NAME = 'Dat'
3. SELECT * FROM NhanVien WHERE name = 'Binh'
plan cache lưu thế nào???
plan cache lưu câu lệnh dưới dạng key - value, key chính là hash(sql) = sql-id, value chính là chiến lược thực thi.

Chiến lược thực thi (Execution Plan): Cần tập trung vào cách database lấy dữ liệu từ Table hoặc Index và cách Join dữ liệu. Bản chất cuối cùng là tối ưu việc đọc các đơn vị dữ liệu (Block/Page) từ bộ nhớ hoặc ổ đĩa.

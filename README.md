# 030239230063
# AI Agent JobFit Analysis for Computer Science Occupations

## Giới thiệu

Dự án thực hiện phân tích và khuyến nghị ứng dụng AI Agent trong lĩnh vực Khoa học Máy tính dựa trên bộ dữ liệu WorkBank.

Mục tiêu của dự án là xác định những nhóm nghề có mức độ phù hợp cao để triển khai AI Agent thông qua việc phân tích:

* Khả năng tự động hóa theo đánh giá của chuyên gia.
* Mong muốn tự động hóa của người lao động.
* Đặc điểm công việc trong từng nhóm nghề.

---

## Dữ liệu sử dụng

Dự án sử dụng các tập dữ liệu:

* `expert_rated_technological_capability.csv`
* `domain_worker_desires.csv`
* `domain_worker_metadata.csv`
* `task_statement_with_metadata.csv`

Nguồn dữ liệu: WorkBank Dataset.

---

## Nhóm nghề được phân tích

* Business Intelligence Analysts
* Computer Network Support Specialists
* Computer Programmers
* Computer Systems Analysts
* Computer Systems Engineers/Architects
* Computer User Support Specialists
* Computer and Information Research Scientists
* Computer and Information Systems Managers
* Database Administrators
* Information Security Analysts
* Information Technology Project Managers
* Network and Computer Systems Administrators
* Software Quality Assurance Analysts and Testers
* Web Administrators
* Web Developers

---

## Phương pháp thực hiện

### Bước 1: Lọc nhóm nghề CNTT

Lựa chọn các nghề thuộc lĩnh vực Khoa học Máy tính từ bộ dữ liệu gốc.

### Bước 2: Tổng hợp dữ liệu

Tính giá trị trung bình của:

* Automation Capacity Rating
* Automation Desire Rating

cho từng nhóm nghề.

### Bước 3: Tính JobFit Score

Công thức:

JobFit Score = (Automation Capacity Rating × 0.6 + Automation Desire Rating × 0.4) × 20

Trong đó:

* 60% trọng số từ đánh giá chuyên gia.
* 40% trọng số từ mong muốn của người lao động.

### Bước 4: Xếp hạng nghề nghiệp

Các nghề được sắp xếp theo JobFit Score để xác định mức độ phù hợp với AI Agent.

---

## Kết quả

Dự án tạo ra:

* Bảng xếp hạng JobFit Score.
* Biểu đồ mức độ phù hợp với AI Agent.
* Biểu đồ so sánh giữa đánh giá chuyên gia và người lao động.
* Khuyến nghị nghề nghiệp phù hợp nhất để triển khai AI Agent.

---

## Công nghệ sử dụng

* Python
* Pandas
* Matplotlib
* Google Colab
* GitHub

---

## Cấu trúc thư mục

```text
AI-Agent-JobFit/
│
├── AI_Agent_JobFit.ipynb
├── expert_rated_technological_capability.csv
├── domain_worker_desires.csv
├── domain_worker_metadata.csv
├── task_statement_with_metadata.csv
├── README.md
└── images/
```

---

## Cách chạy

1. Mở Google Colab.
2. Upload notebook và các file CSV.
3. Chạy lần lượt các cell trong notebook.
4. Xem kết quả phân tích và biểu đồ.

---

## Kết luận

Kết quả phân tích cho thấy nhiều nghề trong lĩnh vực Khoa học Máy tính có tiềm năng ứng dụng AI Agent nhờ khả năng tự động hóa cao và nhu cầu hỗ trợ từ người lao động.

AI Agent đặc biệt phù hợp với các nhiệm vụ có quy trình rõ ràng, lặp lại và dễ đánh giá kết quả như lập trình, kiểm thử phần mềm, quản trị hệ thống và hỗ trợ kỹ thuật.

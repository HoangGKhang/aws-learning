# AWS EC2 Dedicated Instance, Dedicated Host và các khái niệm liên quan

## Mục lục

1. [Tổng quan](#1-tổng-quan)
2. [Dedicated Instance](#2-dedicated-instance)
   - [Khái niệm](#21-khái-niệm)
   - [Đặc điểm](#22-đặc-điểm)
   - [Khi nào sử dụng?](#23-khi-nào-sử-dụng)
   - [Ví dụ](#24-ví-dụ)
3. [Dedicated Host](#3-dedicated-host)
   - [Khái niệm](#31-khái-niệm)
   - [Thông tin có thể kiểm soát](#32-thông-tin-có-thể-kiểm-soát)
   - [Đặc điểm](#33-đặc-điểm)
   - [Khi nào sử dụng?](#34-khi-nào-sử-dụng)
4. [So sánh Dedicated Instance và Dedicated Host](#4-so-sánh-dedicated-instance-và-dedicated-host)
5. [CPU Socket](#5-cpu-socket)
6. [Physical Core](#6-physical-core)
7. [Thread và vCPU](#7-thread-và-vcpu)
8. [BYOL](#8-byol)
9. [BYOL và License Included](#9-byol-và-license-included)
10. [Vì sao BYOL thường sử dụng Dedicated Host?](#10-vì-sao-byol-thường-sử-dụng-dedicated-host)
11. [Instance Placement](#11-instance-placement)
12. [Targeted Instance Placement](#12-targeted-instance-placement)
13. [Auto-placement](#13-auto-placement)
14. [Host Affinity](#14-host-affinity)
15. [Ví dụ kết hợp hoàn chỉnh](#15-ví-dụ-kết-hợp-hoàn-chỉnh)
16. [Không nhầm Instance Placement với Placement Group](#16-không-nhầm-instance-placement-với-placement-group)
17. [Tình huống thường gặp trong đề thi AWS SAA](#17-tình-huống-thường-gặp-trong-đề-thi-aws-saa)
18. [Bảng tổng kết thuật ngữ](#18-bảng-tổng-kết-thuật-ngữ)
19. [Công thức cần nhớ](#19-công-thức-cần-nhớ)
20. [Ghi nhớ nhanh](#20-ghi-nhớ-nhanh)
21. [Lưu ý khi thực hành](#21-lưu-ý-khi-thực-hành)

---

## 1. Tổng quan

Mặc định, Amazon EC2 sử dụng mô hình **Shared Tenancy**.

Điều đó có nghĩa là nhiều EC2 instance của nhiều khách hàng AWS khác nhau có thể cùng chạy trên một máy chủ vật lý, nhưng vẫn được cách ly bằng hypervisor.

```text
Physical Server của AWS
├── EC2 của Account A
├── EC2 của Account B
└── EC2 của Account C
```

Ngoài Shared Tenancy, AWS còn hỗ trợ:

- **Dedicated Instance**
- **Dedicated Host**

Hai mô hình này đều giúp workload không dùng chung máy chủ vật lý với khách hàng AWS khác, nhưng khác nhau về mức độ kiểm soát phần cứng.

---

# 2. Dedicated Instance

## 2.1. Khái niệm

**Dedicated Instance** là EC2 instance chạy trên máy chủ vật lý chỉ dành cho các instance thuộc cùng một khách hàng AWS.

```text
Physical Server
├── EC2-1 của Account A
├── EC2-2 của Account A
└── EC2-3 của Account A
```

Không có EC2 instance của khách hàng B hoặc C trên máy chủ vật lý đó.

Tuy nhiên, AWS vẫn quản lý máy chủ vật lý bên dưới.

Người dùng không kiểm soát trực tiếp:

- Host ID.
- Số socket vật lý.
- Số physical core.
- Instance đang nằm trên physical host nào.
- Instance có quay lại đúng host cũ sau khi stop/start hay không.

## 2.2. Đặc điểm

- Không chia sẻ physical hardware với khách hàng AWS khác.
- AWS quyết định vị trí đặt instance.
- Không nhìn thấy thông tin phần cứng vật lý chi tiết.
- Không hỗ trợ kiểm soát instance placement theo Host ID.
- Không hỗ trợ host affinity như Dedicated Host.
- Chi phí chủ yếu được tính theo EC2 instance.

## 2.3. Khi nào sử dụng?

Dedicated Instance phù hợp khi doanh nghiệp cần:

- Physical isolation.
- Đáp ứng một số yêu cầu compliance.
- Không muốn workload chạy chung phần cứng với khách hàng khác.
- Không cần kiểm soát chính xác máy chủ vật lý.

## 2.4. Ví dụ

Một tổ chức tài chính yêu cầu:

> EC2 instance không được chạy chung physical server với khách hàng AWS khác.

Tổ chức không cần biết:

- Physical server cụ thể là máy nào.
- Có bao nhiêu CPU socket.
- Có bao nhiêu physical core.
- Instance có được đặt lại đúng host cũ hay không.

Giải pháp phù hợp:

```text
EC2 Dedicated Instance
```

---

# 3. Dedicated Host

## 3.1. Khái niệm

**Dedicated Host** là một máy chủ vật lý hoàn chỉnh được AWS cấp riêng cho một khách hàng.

```text
Dedicated Host: h-0123456789
├── EC2 Web Server
├── EC2 Application Server
├── EC2 Database Server
└── Phần tài nguyên chưa sử dụng
```

Với Dedicated Host, khách hàng có thể nhìn thấy và kiểm soát nhiều thông tin vật lý hơn.

## 3.2. Thông tin có thể kiểm soát

- Host ID.
- Số CPU socket.
- Số physical core.
- Instance nào đang chạy trên host.
- Capacity còn trống trên host.
- Instance placement.
- Host affinity.
- Auto-placement.

## 3.3. Đặc điểm

- Thuê toàn bộ physical server.
- Không chia sẻ phần cứng với khách hàng khác.
- Có thể chỉ định instance chạy trên host cụ thể.
- Phù hợp với BYOL.
- Phù hợp với license tính theo socket, core hoặc physical server.
- Chi phí được tính theo toàn bộ Dedicated Host.
- Vẫn phải trả phí ngay cả khi host chưa sử dụng hết capacity.

## 3.4. Khi nào sử dụng?

Dedicated Host phù hợp khi doanh nghiệp cần:

- Bring Your Own License.
- Kiểm soát physical host.
- Theo dõi socket và physical core.
- Giữ instance trên cùng một host.
- Đáp ứng yêu cầu license hoặc compliance nghiêm ngặt.

---

# 4. So sánh Dedicated Instance và Dedicated Host

| Tiêu chí | Dedicated Instance | Dedicated Host |
|---|---|---|
| Không dùng chung hardware với khách hàng khác | Có | Có |
| Thuê toàn bộ physical server | Không trực tiếp | Có |
| Xem được Host ID | Không | Có |
| Xem socket và physical core | Không | Có |
| Chỉ định instance chạy trên host cụ thể | Không | Có |
| Host affinity | Không | Có |
| Hỗ trợ BYOL theo physical core/socket | Hạn chế | Phù hợp |
| AWS quản lý placement | Có | Có thể tự kiểm soát |
| Cách tính phí | Theo instance | Theo toàn bộ host |
| Mức độ quản lý | Đơn giản | Chi tiết |

## Cách nhớ

```text
Dedicated Instance
= Tôi cần EC2 chạy riêng
```

```text
Dedicated Host
= Tôi cần kiểm soát cả physical server
```

---

# 5. CPU Socket

## 5.1. Khái niệm

**Socket** là vị trí trên bo mạch chủ dùng để gắn một CPU vật lý.

Trong thực tế, khi nói một server có hai socket, thường được hiểu là server đó có thể có hai CPU vật lý.

```text
Mainboard
├── Socket 1 → CPU vật lý thứ nhất
└── Socket 2 → CPU vật lý thứ hai
```

## 5.2. Ví dụ

Một server có:

```text
2 CPU sockets
16 physical cores trên mỗi socket
```

Tổng physical core:

```text
2 × 16 = 32 physical cores
```

## 5.3. Vì sao socket quan trọng?

Một số phần mềm doanh nghiệp cấp license theo số CPU socket.

Ví dụ:

```text
1 license cho mỗi CPU socket
```

Nếu server có hai socket, doanh nghiệp có thể cần hai socket license, tùy theo điều khoản của nhà cung cấp phần mềm.

---

# 6. Physical Core

## 6.1. Khái niệm

**Physical core** là một lõi xử lý thật nằm bên trong CPU vật lý.

```text
CPU vật lý
├── Physical Core 1
├── Physical Core 2
├── Physical Core 3
└── Physical Core 4
```

Mỗi core có thể xử lý công việc tương đối độc lập và hỗ trợ xử lý song song.

## 6.2. Công thức

```text
Tổng physical core
= Số socket × Số core trên mỗi socket
```

Ví dụ:

```text
2 sockets
8 cores mỗi socket
```

Kết quả:

```text
2 × 8 = 16 physical cores
```

---

# 7. Thread và vCPU

## 7.1. Hardware Thread

Một physical core có thể hỗ trợ nhiều hardware thread thông qua các công nghệ như:

- Intel Hyper-Threading.
- Simultaneous Multithreading.

Cấu hình thường gặp:

```text
1 physical core
├── Thread 1
└── Thread 2
```

## 7.2. vCPU

**vCPU** là CPU logic mà hệ điều hành bên trong EC2 instance nhìn thấy.

Trong nhiều EC2 instance:

```text
1 hardware thread ≈ 1 vCPU
```

Ví dụ:

```text
2 physical cores
2 threads mỗi core
```

Số vCPU:

```text
2 × 2 = 4 vCPU
```

## 7.3. Mối quan hệ tổng thể

```text
Physical Server
│
├── Socket 1
│   ├── Physical Core 1
│   │   ├── Thread 1 → vCPU
│   │   └── Thread 2 → vCPU
│   │
│   └── Physical Core 2
│       ├── Thread 1 → vCPU
│       └── Thread 2 → vCPU
│
└── Socket 2
    └── Các core và thread khác
```

## 7.4. Lưu ý

```text
2 vCPU không nhất thiết bằng 2 physical cores
```

Hai vCPU có thể là hai hardware thread thuộc cùng một physical core.

---

# 8. BYOL

## 8.1. Khái niệm

**BYOL** là viết tắt của:

```text
Bring Your Own License
```

Nghĩa là doanh nghiệp mang license phần mềm đã mua trước đó lên sử dụng trên AWS.

## 8.2. Ví dụ phần mềm

- Microsoft Windows Server.
- Microsoft SQL Server.
- Oracle Database.
- Red Hat Enterprise Linux.
- SUSE Linux Enterprise Server.
- Phần mềm ERP.
- Phần mềm kế toán doanh nghiệp.
- Phần mềm có license theo physical server.

## 8.3. Ví dụ

Một doanh nghiệp đã mua:

```text
SQL Server license cho 16 physical cores
```

Doanh nghiệp muốn chuyển SQL Server từ data center lên AWS mà không mua lại license mới.

Họ có thể sử dụng:

```text
Dedicated Host
+ EC2
+ SQL Server BYOL
```

## 8.4. Trách nhiệm khi dùng BYOL

Doanh nghiệp phải tự chịu trách nhiệm:

- Kiểm tra license có được phép sử dụng trên AWS không.
- Không sử dụng vượt số lượng license.
- Theo dõi license đang gắn với host nào.
- Tuân thủ điều khoản của nhà cung cấp.
- Kiểm tra yêu cầu về socket, core, VM hoặc physical server.

---

# 9. BYOL và License Included

## 9.1. License Included

License đã được bao gồm trong giá dịch vụ AWS.

```text
Giá EC2
+ Giá license
= Giá khách hàng trả cho AWS
```

Ví dụ:

```text
EC2 Windows Server License Included
```

Người dùng không cần có Windows Server license riêng.

## 9.2. BYOL

Người dùng tự mang license đã sở hữu.

```text
Giá EC2 hoặc Dedicated Host
+ License doanh nghiệp đã mua
```

## 9.3. So sánh

| Tiêu chí | License Included | BYOL |
|---|---|---|
| License do ai cung cấp | AWS | Khách hàng |
| License đã nằm trong giá AWS | Có | Không |
| Khách hàng cần license riêng | Không | Có |
| Quản lý compliance license | AWS hỗ trợ nhiều hơn | Khách hàng chịu trách nhiệm |
| Thường cần Dedicated Host | Không | Có thể cần |

---

# 10. Vì sao BYOL thường sử dụng Dedicated Host?

Một số license được cấp theo:

- Số socket.
- Số physical core.
- Một physical server cụ thể.
- Một số lượng VM cụ thể.

Ví dụ license quy định:

```text
License áp dụng cho:
- 1 physical server
- Tối đa 2 sockets
- Tối đa 32 physical cores
```

Với Shared Instance hoặc Dedicated Instance, khách hàng không kiểm soát trực tiếp:

- Host ID.
- Physical server cụ thể.
- Số socket của host.
- Tổng physical core của host.

Dedicated Host cung cấp:

```text
Host ID: h-0123456789
Sockets: 2
Physical cores: 32
```

Điều này giúp doanh nghiệp:

- Gắn license với một host cụ thể.
- Theo dõi số core và socket.
- Chứng minh tuân thủ license.
- Hạn chế instance chạy sai physical host.

---

# 11. Instance Placement

## 11.1. Khái niệm

**Instance placement** là việc xác định EC2 instance sẽ được đặt và chạy trên phần cứng vật lý nào.

Trong bối cảnh Dedicated Host, câu hỏi thường là:

```text
EC2 instance này sẽ chạy trên Dedicated Host nào?
```

Ví dụ có hai Dedicated Host:

```text
Host A: h-aaa111
Host B: h-bbb222
```

Có ba EC2 instance:

```text
Web Server
Application Server
Database Server
```

Có thể sắp xếp:

```text
Host A
├── Web Server
└── Application Server

Host B
└── Database Server
```

---

# 12. Targeted Instance Placement

## 12.1. Khái niệm

**Targeted placement** là chỉ định chính xác Host ID mà EC2 instance phải chạy trên.

Ví dụ:

```text
Launch EC2 Database
Tenancy: Dedicated Host
Target Host ID: h-bbb222
```

Kết quả:

```text
EC2 Database → h-bbb222
```

## 12.2. Tình huống sử dụng

- License gắn với một physical host cụ thể.
- Database phải chạy trên host đã được cấp phép.
- Muốn tự quản lý capacity của Dedicated Host.
- Muốn nhóm một số instance lên cùng host.

---

# 13. Auto-placement

## 13.1. Khái niệm

**Auto-placement** cho phép AWS tự chọn Dedicated Host phù hợp còn đủ capacity.

Ví dụ:

```text
Host A: còn capacity
Host B: hết capacity
Host C: còn capacity
```

Người dùng launch instance mà không chỉ định Host ID.

AWS có thể đặt instance vào:

```text
Host A hoặc Host C
```

## 13.2. Điều kiện

Host cần:

- Bật auto-placement.
- Hỗ trợ instance family phù hợp.
- Còn đủ capacity.
- Nằm trong Availability Zone phù hợp.

---

# 14. Host Affinity

## 14.1. Khái niệm

**Host affinity** xác định instance có phải quay lại cùng Dedicated Host sau khi stop/start hay không.

## 14.2. Không có Host Affinity

Ban đầu:

```text
EC2 Database → Host A
```

Sau khi stop rồi start:

```text
EC2 Database → Có thể chuyển sang Host B
```

## 14.3. Có Host Affinity

Cấu hình:

```text
Affinity = Host
Host ID = h-aaa111
```

Sau khi stop rồi start:

```text
EC2 Database → Quay lại Host A
```

## 14.4. Ý nghĩa

Host affinity quan trọng khi:

- License gắn với một physical server cụ thể.
- Ứng dụng phải luôn chạy trên cùng host.
- Doanh nghiệp cần kiểm soát placement chặt chẽ.

Nếu host không còn capacity, instance có thể không start được.

---

# 15. Ví dụ kết hợp hoàn chỉnh

Một công ty có SQL Server license:

```text
License cho tối đa 16 physical cores
License phải gắn với một physical server cụ thể
```

Công ty allocate Dedicated Host:

```text
Host ID: h-sql001
Sockets: 2
Physical cores: 16
```

Sau đó launch EC2:

```text
Instance: EC2 SQL Server
Tenancy: Dedicated Host
Target Host ID: h-sql001
Affinity: Host
License: SQL Server BYOL
```

Mô hình:

```text
Dedicated Host: h-sql001
│
├── Socket 1
│   └── 8 physical cores
│
├── Socket 2
│   └── 8 physical cores
│
└── EC2 SQL Server
    └── SQL Server BYOL
```

Giải thích:

1. Host có hai CPU socket.
2. Mỗi socket có tám physical core.
3. Tổng cộng có 16 physical core.
4. Công ty sử dụng SQL Server license có sẵn.
5. Instance được đặt chính xác trên `h-sql001`.
6. Host affinity giúp instance quay lại đúng host sau stop/start.

---

# 16. Không nhầm Instance Placement với Placement Group

## 16.1. Instance Placement trên Dedicated Host

Trả lời câu hỏi:

```text
Instance chạy trên physical host cụ thể nào?
```

Dùng cho:

- BYOL.
- Host affinity.
- Chỉ định Host ID.
- Quản lý capacity của Dedicated Host.

## 16.2. EC2 Placement Group

Placement Group trả lời câu hỏi:

```text
Nhiều EC2 instance nên được đặt gần nhau hay tách xa nhau?
```

Các loại Placement Group:

- Cluster.
- Spread.
- Partition.

Placement Group tập trung vào:

- Hiệu năng mạng.
- Độ trễ.
- Khả năng chịu lỗi.
- Phân bố instance.

Placement Group không có nghĩa là khách hàng sở hữu Dedicated Host.

---

# 17. Tình huống thường gặp trong đề thi AWS SAA

## Tình huống 1: Chỉ cần physical isolation

Yêu cầu:

- Không chạy chung hardware với khách hàng khác.
- Không cần kiểm soát socket hoặc core.
- Không dùng BYOL.

Đáp án:

```text
Dedicated Instance
```

## Tình huống 2: License theo socket hoặc core

Yêu cầu:

- Dùng license hiện có.
- License tính theo physical core.
- Cần nhìn thấy socket và core.

Đáp án:

```text
Dedicated Host
```

## Tình huống 3: Chỉ định physical host

Yêu cầu:

- EC2 phải chạy trên host có ID cụ thể.
- Cần kiểm soát placement.

Đáp án:

```text
Dedicated Host + Targeted Placement
```

## Tình huống 4: Stop/start vẫn phải cùng host

Yêu cầu:

- Instance phải quay lại đúng physical server.
- License gắn với server cụ thể.

Đáp án:

```text
Dedicated Host + Host Affinity
```

## Tình huống 5: Website hoặc ứng dụng thông thường

Yêu cầu:

- Không có compliance đặc biệt.
- Không có BYOL.
- Muốn tiết kiệm chi phí.

Đáp án:

```text
Shared Tenancy
```

---

# 18. Bảng tổng kết thuật ngữ

| Thuật ngữ | Ý nghĩa |
|---|---|
| Shared Tenancy | Nhiều khách hàng có thể dùng chung physical server |
| Dedicated Instance | EC2 chạy trên hardware không chia sẻ với khách hàng khác |
| Dedicated Host | Thuê toàn bộ physical server |
| Socket | Vị trí gắn CPU vật lý |
| Physical Core | Lõi xử lý thật bên trong CPU |
| Hardware Thread | Luồng xử lý phần cứng của physical core |
| vCPU | CPU logic mà EC2 instance nhìn thấy |
| BYOL | Mang license đã mua lên AWS |
| License Included | License được bao gồm trong giá AWS |
| Instance Placement | Xác định instance chạy trên host nào |
| Targeted Placement | Chỉ định chính xác Host ID |
| Auto-placement | AWS tự chọn Dedicated Host phù hợp |
| Host Affinity | Giữ instance quay lại cùng host sau stop/start |
| Placement Group | Kiểm soát cách nhiều EC2 được đặt gần hoặc xa nhau |

---

# 19. Công thức cần nhớ

```text
Tổng physical cores
= Số sockets × Số cores trên mỗi socket
```

```text
Tổng hardware threads
= Tổng physical cores × Số threads trên mỗi core
```

```text
Trong nhiều EC2 instance:
1 hardware thread ≈ 1 vCPU
```

Ví dụ:

```text
2 sockets
8 cores mỗi socket
2 threads mỗi core
```

Kết quả:

```text
Physical cores = 2 × 8 = 16
Hardware threads = 16 × 2 = 32
vCPU logic tối đa tương ứng ≈ 32
```

---

# 20. Ghi nhớ nhanh

```text
Socket
= CPU vật lý
```

```text
Physical Core
= Lõi xử lý thật trong CPU
```

```text
vCPU
= CPU logic mà EC2 nhìn thấy
```

```text
BYOL
= Mang license đã mua lên AWS
```

```text
Dedicated Instance
= Hardware riêng, AWS quản lý host
```

```text
Dedicated Host
= Thuê và kiểm soát physical server
```

```text
Instance Placement
= Instance chạy trên host nào
```

```text
Host Affinity
= Stop/start vẫn quay lại cùng host
```

---

# 21. Lưu ý khi thực hành

Dedicated Host có thể phát sinh chi phí lớn vì người dùng trả tiền cho toàn bộ physical host, kể cả khi chưa sử dụng hết tài nguyên.

Khi học AWS hoặc làm lab cá nhân:

```text
Ưu tiên sử dụng Shared Tenancy
```

Chỉ nên sử dụng Dedicated Instance hoặc Dedicated Host khi bài toán thực sự yêu cầu:

- Physical isolation.
- Compliance.
- BYOL.
- Kiểm soát socket, core hoặc physical host.

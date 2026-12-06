========================================================================
THƯ MỤC TÀI LIỆU THAM KHẢO - ĐỒ ÁN PHÂN TÍCH & THIẾT KẾ HƯỚNG ĐỐI TƯỢNG
Đề tài: Phân tích, thiết kế và xây dựng hệ thống quản lý bán vé xem phim
Nhóm thực hiện: Nhóm 10 - Khoa Công nghệ Thông tin - ĐH Sài Gòn
========================================================================

I. CÁC TÀI LIỆU ĐẶC TẢ & HƯỚNG DẪN CHÍNH THỨC ĐÃ TẢI VỀ (OFFLINE)
------------------------------------------------------------------------
1. 00_De_Bai_Yeu_Cau_Do_An_OOAD.pdf (5 trang)
   - Đề bài và yêu cầu chính thức của đồ án học phần OOAD.

2. 01_OMG_UML_2.5.1_Specification.pdf (796 trang)
   - Đặc tả chuẩn ngôn ngữ mô hình hóa thống nhất OMG UML phiên bản 2.5.1
     (OMG Document formal/2017-12-05).
   - Nguồn chính thức: https://www.omg.org/spec/UML/2.5.1/PDF

3. 02_PlantUML_Language_Reference_Guide.pdf (607 trang)
   - Tài liệu tham chiếu chính thức cú pháp PlantUML dùng để vẽ toàn bộ
     77 sơ đồ Use Case, Sequence, Activity, State, Class và ERD của đồ án.
   - Nguồn chính thức: https://pdf.plantuml.net/PlantUML_Language_Reference_Guide_en.pdf

4. 03_PostgreSQL_16_Official_Documentation.pdf (3074 trang)
   - Tài liệu kỹ thuật chính thức của hệ quản trị CSDL PostgreSQL 16
     (bao gồm Concurrency Control, Transactions, Indexes & Constraints).
   - Nguồn chính thức: https://www.postgresql.org/files/documentation/pdf/16/postgresql-16-A4.pdf

5. 04_RFC7519_JSON_Web_Token_JWT.txt
   - Chuẩn IETF RFC 7519 về JSON Web Token (JWT), cơ sở cho phiên đăng nhập
     NextAuth.js của hệ thống.
   - Nguồn chính thức: https://www.rfc-editor.org/rfc/rfc7519.txt

6. 05_RFC2104_HMAC_Message_Authentication.txt
   - Chuẩn IETF RFC 2104 về chữ ký xác thực thông điệp HMAC, ứng dụng cho
     chữ ký mã QR vé điện tử và callback thanh toán HMAC-SHA256.
   - Nguồn chính thức: https://www.rfc-editor.org/rfc/rfc2104.txt

7. 06_Docker_Compose_Specification.md
   - Đặc tả chính thức Docker Compose Specification dùng để đóng gói và
     triển khai cụm container (Web, PostgreSQL, Adminer).
   - Nguồn chính thức: https://github.com/compose-spec/compose-spec

8. 07_NextJS_App_Router_Overview.md
   - Tài liệu hướng dẫn cài đặt & kiến trúc Next.js App Router chính thức
     từ kho nguồn Vercel Next.js.
   - Nguồn chính thức: https://nextjs.org/docs

9. 08_Prisma_ORM_Overview.md
   - Tài liệu tổng quan Prisma ORM cho TypeScript & PostgreSQL từ kho nguồn
     chính thức Prisma.
   - Nguồn chính thức: https://www.prisma.io/docs

10. Danh_Muc_Tai_Lieu_Tham_Khao.pdf
    - Bản tổng hợp danh mục đầy đủ 14 tài liệu tham khảo khớp với mục
      "Tài liệu tham khảo" cuối báo cáo.


II. DANH MỤC 14 TÀI LIỆU THAM KHẢO ĐẦY ĐỦ (KHỚP VỚI BÁO CÁO CHÍNH)
------------------------------------------------------------------------
[1]  Object Management Group (OMG), OMG Unified Modeling Language (OMG UML),
     Version 2.5.1, OMG Document formal/2017-12-05, 2017.
     (Đính kèm file: 01_OMG_UML_2.5.1_Specification.pdf)

[2]  IEEE Computer Society, IEEE Std 830-1998: IEEE Recommended Practice for
     Software Requirements Specifications, IEEE, 1998. (Chuẩn có bản quyền IEEE)

[3]  Craig Larman, Applying UML and Patterns: An Introduction to Object-Oriented
     Analysis and Design and Iterative Development (3rd Edition),
     Prentice Hall, 2004. (Giáo trình có bản quyền)

[4]  Grady Booch, James Rumbaugh, Ivar Jacobson, The Unified Modeling Language
     User Guide (2nd Edition), Addison-Wesley, 2005. (Giáo trình có bản quyền)

[5]  Ian Sommerville, Software Engineering (10th Edition), Pearson Education,
     2016. (Giáo trình có bản quyền)

[6]  Vercel Inc., Next.js Documentation (App Router & Route Handlers),
     truy cập tại https://nextjs.org/docs.
     (Đính kèm file: 07_NextJS_App_Router_Overview.md)

[7]  Meta Platforms Inc., React 19 Documentation,
     truy cập tại https://react.dev.

[8]  Prisma Data Inc., Prisma ORM Documentation (Data Model, Transactions &
     PostgreSQL), truy cập tại https://www.prisma.io/docs.
     (Đính kèm file: 08_Prisma_ORM_Overview.md)

[9]  PostgreSQL Global Development Group, PostgreSQL 16 Documentation
     (Concurrency Control & Partial Indexes),
     truy cập tại https://www.postgresql.org/docs/16/.
     (Đính kèm file: 03_PostgreSQL_16_Official_Documentation.pdf)

[10] NextAuth.js / Auth.js, NextAuth.js Documentation (Credentials Provider &
     JWT Sessions), truy cập tại https://next-auth.js.org.
     (Đính kèm chuẩn JWT: 04_RFC7519_JSON_Web_Token_JWT.txt)

[11] Docker Inc., Docker & Docker Compose Documentation,
     truy cập tại https://docs.docker.com.
     (Đính kèm đặc tả: 06_Docker_Compose_Specification.md)

[12] ZaloPay Developers, Tài liệu tích hợp cổng thanh toán ZaloPay OpenAPI v2
     (HMAC-SHA256 & IPN Callback), truy cập tại https://docs.zalopay.vn.
     (Đính kèm chuẩn HMAC: 05_RFC2104_HMAC_Message_Authentication.txt)

[13] VNPAY, Tài liệu tích hợp cổng thanh toán trực tuyến VNPAY-QR Sandbox,
     truy cập tại https://sandbox.vnpayment.vn/apis/.

[14] PlantUML, PlantUML Language Reference Guide,
     truy cập tại https://plantuml.com.
     (Đính kèm file: 02_PlantUML_Language_Reference_Guide.pdf)

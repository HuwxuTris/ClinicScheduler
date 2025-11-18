# Clinic Scheduler — Mô tả Dự án

Dự án Clinic Scheduler là một ứng dụng web quản lý đặt lịch khám cho phòng khám tư, hướng tới chuẩn production, dễ vận hành và mở rộng.

- Backend: Spring Boot (Java 17), Spring Security (JWT), Spring Data JPA, Flyway, Lombok, MapStruct, MySQL.
- Frontend: Vue.js 3 + Vite, Pinia, Vue Router, Tailwind CSS, Axios.
- DevOps: Docker, docker-compose, (sau này) GitHub Actions CI/CD, deploy lên Cloud.

## Mục tiêu & Phạm vi (MVP)
- Authentication (JWT): đăng ký, đăng nhập, refresh token, logout.
- Phân quyền theo vai trò: Admin, Doctor, Patient.
- CRUD: Bác sĩ, Dịch vụ, Bệnh nhân, Lịch hẹn.
- Đặt lịch: tạo, xác nhận/hủy, kiểm tra trùng lịch theo thời lượng dịch vụ.
- Dashboard cho 3 vai trò (thông tin/hành động phù hợp).
- RESTful API `/api/v1/...` + tài liệu Swagger/OpenAPI.
- Unit/Integration tests cơ bản; Dockerization cho backend + DB.

## Vai trò & Quyền hạn
- Admin
  - Quản lý người dùng, bác sĩ, dịch vụ.
  - Xem tất cả lịch hẹn; xác nhận/hủy bất kỳ; cấu hình lịch làm việc.
  - Truy cập endpoints quản trị (POST/PUT/DELETE trên các resource chính).
- Doctor
  - Xem lịch hẹn của mình; xác nhận/hủy lịch; đánh dấu hoàn thành.
  - Cập nhật availability (khung giờ làm việc) và dịch vụ đang cung cấp.
  - Quản lý profile bác sĩ.
- Patient
  - Đăng ký/đăng nhập; cập nhật hồ sơ bệnh nhân.
  - Tạo lịch hẹn (theo bác sĩ + dịch vụ); hủy trước thời điểm hẹn; xem lịch của bản thân.

## Business Flow chính
- Đăng ký/Đăng nhập
  - Patient đăng ký (mặc định role `PATIENT`). Admin có thể tạo tài khoản bác sĩ.
  - Đăng nhập trả về cặp token: access (~30 phút) và refresh (~7 ngày).
  - Refresh token: rotation + revoke an toàn; Logout: revoke refresh token.
- Đặt lịch
  - Chọn `doctor`, `service` (dịch vụ), ngày/giờ bắt đầu.
  - Tính `end_time = start_time + service.duration_minutes`.
  - Kiểm tra trùng lịch: overlap nếu `existing.start < new.end` AND `new.start < existing.end` (cùng `doctor_id`).
  - Xác nhận: có thể auto-confirm nếu không trùng; hoặc workflow `PENDING → CONFIRMED` do bác sĩ/clinic xác nhận.
  - Hủy: chỉ trước `start_time` một khoảng chính sách.
- Lịch làm việc (availability)
  - Bác sĩ có khung giờ làm việc theo ngày/tuần; có thể chặn thời gian (blocked times) nếu cần.
  - Slot granularity đề xuất 15 phút để UI thân thiện.

## Data Model tổng quan (MySQL)
- Quy ước: InnoDB, charset `utf8mb4`, lưu thời gian ở UTC bằng `DATETIME`.
- Khóa chính: UUID (MVP dùng `CHAR(36)`; sau có thể tối ưu `BINARY(16)`).
- Thực thể chính:
  - `User`: `id`, `email` (unique), `password_hash`, `role`, `enabled`, `created_at`, `updated_at`.
  - `DoctorProfile`: `id`, `user_id`, `full_name`, `speciality`, `phone`, `bio`.
  - `PatientProfile`: `id`, `user_id`, `full_name`, `dob`, `gender`, `phone`.
  - `Service`: `id`, `name`, `duration_minutes`, `price`, `description`, `active`.
  - `DoctorService` (join): `doctor_id`, `service_id`.
  - `Appointment`: `id`, `doctor_id`, `patient_id`, `service_id`, `start_time_utc`, `end_time_utc`, `status`, `notes`.
  - `DoctorAvailability`: `id`, `doctor_id`, `weekday`, `start_local`, `end_local`, `timezone`, `effective_from`, `effective_to`.
  - (Tùy chọn) `RefreshToken`: `id/jti`, `user_id`, `expires_at`, `revoked`.
- Index quan trọng:
  - `users.email` unique.
  - `appointments (doctor_id, start_time_utc)` và `(doctor_id, end_time_utc)` để kiểm tra trùng nhanh.

## Thiết kế API tổng quan
- Base path: `/api/v1`
- Auth
  - `POST /auth/register` — đăng ký (Patient mặc định).
  - `POST /auth/login` — trả access/refresh token.
  - `POST /auth/refresh` — cấp token mới (rotation).
  - `POST /auth/logout` — revoke refresh token.
- Doctors
  - `GET /doctors`, `GET /doctors/{id}` — xem danh sách/chi tiết.
  - `POST /doctors` (ADMIN) — tạo bác sĩ.
  - `PUT/PATCH /doctors/{id}` (ADMIN/DOCTOR phạm vi cho phép) — cập nhật.
  - `DELETE /doctors/{id}` (ADMIN).
  - `GET /doctors/{id}/services`, `PUT /doctors/{id}/services` (ADMIN) — cấu hình dịch vụ.
  - `GET /doctors/{id}/availability`, `PUT /doctors/{id}/availability` (ADMIN/DOCTOR) — khung giờ làm việc.
- Services
  - `GET /services` — danh sách dịch vụ.
  - `POST /services` (ADMIN), `PUT /services/{id}` (ADMIN), `DELETE /services/{id}` (ADMIN).
- Patients
  - `GET /me` (PATIENT), `PUT /me` (PATIENT).
- Appointments
  - `GET /appointments?doctorId=&date=` — lọc theo quyền.
  - `POST /appointments` (PATIENT) — tạo lịch hẹn `PENDING/CONFIRMED`.
  - `POST /appointments/{id}/confirm` (DOCTOR/ADMIN) — xác nhận.
  - `POST /appointments/{id}/cancel` (PATIENT/DOCTOR/ADMIN) — hủy.
  - `POST /appointments/{id}/complete` (DOCTOR/ADMIN) — hoàn thành.
- Available Slots
  - `GET /schedule/available-slots?doctorId=&serviceId=&date=` — tính slot trống.

## Kiến trúc & Nguyên tắc
- Clean Architecture tối giản:
  - Controller — nhận/ghi DTO, mapping, HTTP status.
  - Service — business logic (kiểm tra trùng lịch, trạng thái, quyền truy xuất dữ liệu cụ thể khi cần).
  - Repository — truy vấn JPA.
  - Security (JWT) — filter, authentication provider, token service.
  - DTO/Mapper (MapStruct) — kiểm soát dữ liệu trả về, tránh lộ trường nhạy cảm.
- Exception Handling — `@ControllerAdvice` trả JSON lỗi chuẩn; log tại service.
- Validation — Bean Validation (`@NotNull`, `@Email`, `@Size`) ở DTO.
- Timezone — lưu UTC, frontend hiển thị theo timezone người dùng.
- Concurrency — kiểm tra trùng trong transaction; cân nhắc `SELECT ... FOR UPDATE` phạm vi phù hợp để tránh double booking.

## Frontend (Vue 3)
- SPA: Vue 3 + Vite, Tailwind CSS, Vue Router, Pinia, Axios.
- Trang chính (MVP):
  - Login/Register.
  - Booking (chọn bác sĩ, dịch vụ, ngày/giờ; hiển thị available slots).
  - Dashboard Patient/Doctor/Admin (theo role): danh sách lịch hẹn, thao tác tương ứng.
- Gọi API qua Axios, quản lý token với interceptor, bảo vệ routes theo role.

## Testing & Chất lượng
- Unit Tests: JUnit + Mockito cho service (logic overlap, status transitions).
- Spring Boot Test: slice tests cho controller/repository, integration test với testcontainers (MySQL) nếu cần.
- Coverage mục tiêu: logic đặt lịch và security.

## Dockerization & Deploy
- Dockerfile backend (JDK 17) + docker-compose cho `backend + mysql`.
- ENV: `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `JWT_*`.
- (Sau) CI/CD GitHub Actions: build, test, docker build/push; deploy lên Render/Cloud Run.

## Cách chạy nhanh (local dev)
1) MySQL 8 (Docker):
   - `docker run --name mysql8 -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=clinic_scheduler -d mysql:8`
2) Cấu hình app (mặc định trong `application.yml`):
   - `DB_URL=jdbc:mysql://localhost:3306/clinic_scheduler?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC`
   - `DB_USERNAME=root`, `DB_PASSWORD=password`
3) Chạy backend:
   - Windows: `./mvnw spring-boot:run`
4) Swagger UI: `http://localhost:8080/swagger-ui/index.html` (sau khi bật springdoc).

## Roadmap mở rộng
- Notification (email/SMS) cho xác nhận/hủy.
- Role bổ sung (Receptionist) nếu cần.
- Quản lý phòng/bàn khám, phân bổ resource.
- Báo cáo & analytics.

---

Tài liệu này là overview để bạn bám theo khi hiện thực từng bước: thiết kế DB (Flyway), entity → repository → service → controller, security JWT, viết tests, rồi frontend Vue và Docker. Khi bạn “xong bước này”, ta tiếp tục với thiết kế schema MySQL và viết migration `V1__init.sql` chi tiết.
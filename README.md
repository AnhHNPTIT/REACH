# REACH

Developer Names: David Moroniti, Deep Raj, Alan Scott, Anika Peer, Aamina Hussain

Date of project start: 09/18/2023

This project is a full-stack web application used to improve patients' access to clinical trials and practitioners' access to potential participants. The app is decomposed into two microservices - one for the frontend and one for the backend. The frontend microservice is implemented using React/TypeScript, and the backend service is implemented using Django/Django-Rest-Framework/Python. Both microservices are deployed on google cloud, using the google cloud run service; the database we are using to store patient information is deployed on google cloudSQL, and is a postgres database.

The folders and files for this project are as follows:

docs - Documentation for the project. The documentation contains detailed information accross the entire software development lifecycle, including a software requirements specification (/SRS), modulde decomposition/design (/design), testing plan (/VnVPlan), and testing report(VnVReport).

refs - Reference material used for the project.

src - The source code for the project. Organized based on the two microservices - /FE corresponds to the frontend microservice, and /backend corresponds to the backend microservice. Additionally, automated tests are included directly within the folders themselves, as opposed to the "test" folder.

workflows - Contains the CI pipeline for this project. Implemented using github actions, there is a simple ci pipeline for the backend (api.yml) service, which lints the code and runs the automated tests.

Makefiles can be found in both of the services detailing/providing help on how to run the services locally. If you have docker, running the services will be relatively straightforward - otherwise, your local environment will need to be setup to be able to run the services. Python 3.11 is recommened when running the API.

## Chạy dự án bằng Docker (môi trường local)

Hướng dẫn này chạy frontend và backend ở chế độ phát triển, dùng SQLite, không cần tài khoản Google Cloud. Không dùng cấu hình này cho môi trường production.

### Yêu cầu

- Docker và Docker Compose v2 (lệnh `docker compose`). Không cần cài Python hay Node.js trên máy.
- Cổng `3000` và `8000` đang trống.
- Có kết nối Internet để tải image và các thư viện.

### Bước 1: Tạo file `.env` cho backend

Tạo file `src/backend/reach_backend/.env` với nội dung:

```env
SECRET_KEY=doi-thanh-mot-chuoi-bi-mat-bat-ky
DEBUG=True
USE_DEFAULT_DB=true
TESTING=true
FRONTEND_SERVICE_URL=http://localhost:3000
PASSWORD_NAME=Admin@12345
```

| Biến | Ý nghĩa |
| --- | --- |
| `SECRET_KEY` | Khóa bí mật của Django (bắt buộc). |
| `DEBUG` | Bật chế độ debug. |
| `USE_DEFAULT_DB` | Dùng SQLite thay cho PostgreSQL trên Cloud SQL. |
| `TESTING` | Bắt buộc khi chạy bằng Docker: file `.env` không được copy vào image, thiếu biến này backend sẽ báo lỗi `No local .env or GOOGLE_CLOUD_PROJECT detected`. |
| `FRONTEND_SERVICE_URL` | Địa chỉ frontend, dùng cho cấu hình CORS (bắt buộc). |
| `PASSWORD_NAME` | Mật khẩu của tài khoản `admin`. Dù tên biến là vậy, giá trị này chính là mật khẩu. Chỉ có tác dụng ở lần khởi tạo database đầu tiên. |

File `.env` đã nằm trong `.gitignore`, không commit file này.

### Bước 2: Chạy backend

Từ thư mục gốc của dự án:

```bash
cd src/backend/reach_backend
docker compose up -d --build
```

Container tự chạy migration rồi khởi động server. API có thể mất hơn 1 phút mới phản hồi, kể cả khi chỉ restart. Theo dõi bằng:

```bash
docker compose logs -f web
```

Backend sẵn sàng khi log hiện `Starting development server at http://0.0.0.0:8000/`. Nhấn `Ctrl+C` để thoát xem log (container vẫn chạy).

### Bước 3: Chạy frontend

Mở terminal khác, từ thư mục gốc của dự án:

```bash
cd src/FE
docker compose up -d --build
docker compose logs -f sample
```

Frontend sẵn sàng khi log hiện `webpack ... compiled successfully`.

### Địa chỉ truy cập

| Thành phần | Địa chỉ |
| --- | --- |
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| Django Admin | http://localhost:8000/admin/ |

Đăng nhập Django Admin bằng tài khoản `admin` và mật khẩu đặt ở `PASSWORD_NAME`.

### Các lệnh thường dùng

Chạy trong thư mục chứa `docker-compose.yml` của service tương ứng.

| Mục đích | Lệnh |
| --- | --- |
| Xem trạng thái | `docker compose ps` |
| Tạm dừng (giữ dữ liệu) | `docker compose stop` |
| Chạy lại sau khi tạm dừng | `docker compose start` |
| Dừng và xóa container | `docker compose down` |
| Build lại sau khi sửa code backend | `docker compose up -d --build` |
| Build lại sau khi đổi thư viện frontend | `docker compose up -d --build -V` |

Chạy test backend (khi container `api` đang chạy):

```bash
docker exec api python manage.py test Api.tests
```

### Lưu ý

- **Dữ liệu backend không được lưu bền vững.** File SQLite nằm bên trong container, nên `docker compose down` hoặc build lại backend sẽ xóa toàn bộ dữ liệu.
- **Sửa code backend phải build lại.** `docker-compose.yml` mount mã nguồn vào `/api`, trong khi ứng dụng chạy ở `/Api` (phân biệt chữ hoa, chữ thường).
- Log backend có dòng `CommandError: You must use --username with --noinput.` — có thể bỏ qua, tài khoản `admin` đã được tạo bởi migration.
- Hai test `test_calculate_age` và `test_build_input_info` đang thất bại vì mong đợi tuổi cố định là 70 cho người sinh ngày 01/01/1954.
- Frontend gọi API tại `http://localhost:8000` (khai báo trong `src/FE/FEsrc/index.tsx`). Nếu đổi địa chỉ hoặc cổng backend, cần sửa ở đó.

### Xử lý sự cố

- `port is already allocated`: cổng `3000` hoặc `8000` đang bị chiếm. Tắt tiến trình đang dùng cổng đó.
- `container name "/api" is already in use` (hoặc `/frontend-ui`): đã có container trùng tên. Kiểm tra bằng `docker ps -a` trước khi xóa.
- Container backend tự thoát: chạy `docker compose logs web` và kiểm tra lại file `.env`.

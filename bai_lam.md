# Bài làm DevOps – ShopLite

Họ tên:
Mã sinh viên:
Lớp:
Repository: https://github.com/danhgianangluc-2/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [X] 4.1.1 Git  - [X] 4.1.2 Nginx  - [X] 4.1.3 PostgreSQL
- [X] 4.2.1 Dockerfile  - [X] 4.2.2 docker-compose  - [X] 4.2.3 CI

## Pha 2 (được dùng AI)

**Kết quả cuối sau phát hành release-2: 10/10 tiêu chí kỹ thuật Junior và Junior+ PASS.** Commit phát hành `4e072910294eec86e68515a1e8993dc19dfa83dd`; [Release image run 46832591950](https://github.com/danhgianangluc-2/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc/actions/runs/46832591950) SUCCESS. AI trực tiếp pull ẩn danh cả release-2/latest, xác nhận cùng digest `sha256:831193b1a262096a795f7e2cdd0086cdd413ec56475981c6caefd51688d62c64`. Chủ bài cung cấp kết quả chạy image GHCR độc lập, health/H2 UP, products 200 và version release-2. Việc bật Public Package ở Organization và chuyển package sang Public do chủ bài thực hiện. Chi tiết nguồn bằng chứng ở mục **Nghiệm thu phát hành release-2 và quyền Public Package** cuối báo cáo.

Lỗi release-1 tại commit `6639c35` do Maven Central HTTP 429 được giữ trong báo cáo sự cố; các số liệu local ban đầu được giữ làm lịch sử. Trạng thái FAIL/NOT VERIFIED của lần bàn giao trước đã được cập nhật bằng bằng chứng release-2. Không xóa hoặc di chuyển các tag đã phát hành.

Ngày thực hiện phiên hỗ trợ: 02/12/2026 (Asia/Saigon). Các timestamp có hậu tố `Z` hoặc `UTC` bên dưới được giữ nguyên từ Docker/Gradle.

Phạm vi: triển khai Junior và cả bốn mục Junior+. Không sửa Java, test, `.devcontainer`, `intern/site`, root Compose hoặc CI. Dockerfile chung được sửa trong Pha 2 để image dưới 300 MB và đóng gói JAR đã test. AI không commit, push, tạo Git tag hoặc thay đổi lịch sử Git; các thao tác phát hành do chủ bài thực hiện. Phiên nghiệm thu cuối chỉ sửa `bai_lam.md`.

Khảo sát ban đầu: nhánh `main`, HEAD `d3acbfe23585a15642697e71f57d924f6df6ab74`, working tree sạch. Các commit gần nhất: `d3acbfe` (CI), `d9c29cb` (Compose Fresher), `23502c0` (Dockerfile), `62c2294` (PostgreSQL), `73e112a` (Nginx). `git ls-remote origin refs/heads/main 'refs/tags/release-*'` trả main cùng SHA trên, chưa có tag release nào tại thời điểm kiểm tra. Đây không phải bằng chứng các bài Pha 1 đã đạt đúng mốc nộp; chủ bài tự xác nhận và đánh dấu mục Pha 1.

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Đã tái hiện: db thoát 1. Compose cảnh báo `The "POSTGRES_PASSWORD" variable is not set. Defaulting to a blank string.` Log db: `Error: Database is uninitialized and superuser password is not specified.` | Compose cần `POSTGRES_PASSWORD`, nhưng mẫu env ban đầu chỉ có `DB_PASSWORD`. | `junior/.env.example`: khai báo `POSTGRES_PASSWORD=${DB_PASSWORD}` sau `DB_PASSWORD`. Compose dùng `env_file: ./.env` cho db và app, bỏ nội suy mật khẩu trong `environment`. Tạo lại `junior/.env` từ mẫu; file thật không được Git theo dõi. | `docker compose -f junior/docker-compose.yml config --quiet`; `up -d --build`; `ps`; log db. Sau sửa db healthy, ứng dụng kết nối được. |
| 2 | Đã tái hiện: app thoát 1, log có `Caused by: java.net.UnknownHostException: postgres` và `org.postgresql.util.PSQLException: The connection attempt failed.` | `DB_HOST=postgres` không trùng tên service `db`. | `junior/docker-compose.yml`: `DB_HOST: db`, `DB_PORT: 5432`. | Log app sau sửa: `HikariPool-1 - Start completed.`; health qua proxy xác nhận PostgreSQL UP. |
| 3 | Đã tái hiện: proxy thoát 1; log: `"server" directive is not allowed here in /etc/nginx/nginx.conf:1`. | File chỉ chứa khối `server` được mount đè lên cấu hình Nginx cấp cao nhất. | `junior/docker-compose.yml`: mount vào `/etc/nginx/conf.d/default.conf:ro`. | `docker compose -f junior/docker-compose.yml exec -T proxy nginx -t`: syntax is ok, test is successful sau sửa. |
| 4 | Đã tái hiện riêng bằng cách mount file ban đầu đúng thư mục conf.d: `host not found in upstream "shop-app" in /etc/nginx/conf.d/default.conf:5`. | `proxy_pass` dùng hostname `shop-app`, trong khi service tên `app`. | `junior/nginx/default.conf`: `proxy_pass http://app:8080`, bổ sung header chuyển tiếp. | `nginx -t` thành công; GET `/api/products` qua cổng 8080 trả 200. |
| 5 | Đã đối chiếu cấu hình ban đầu: không có healthcheck, app chỉ `depends_on: [db]`, proxy không chờ app. Lỗi race khởi động chưa được tái hiện riêng trước sửa vì các lỗi 1–4 đã làm hệ thống dừng. | Thứ tự tạo container không bảo đảm database hoàn tất initdb và sẵn sàng nhận kết nối. | Thêm healthcheck db bằng SQL có xác thực qua TCP `127.0.0.1`, healthcheck app bằng HTTP actuator; app chờ db healthy, proxy chờ app healthy. | Khởi động cấu hình cuối trên volume mới: db và app healthy, app không có lỗi kết nối, RestartCount=0. Chi tiết bên dưới. |
| 6 | Rủi ro cấu hình được xác định khi đọc code: nội suy mật khẩu qua biến Compose khiến việc chọn root `.env`, project `.env` hoặc biến shell khó nhận biết. Không kết luận môi trường ban đầu đã dùng nhầm nếu chưa có bằng chứng. | Lẫn cơ chế nội suy Compose với cơ chế truyền env vào container. | Dùng `env_file: ./.env` tính từ file Compose; không định nghĩa lại hai mật khẩu bằng `environment`. Các `$` trong healthcheck được escape thành `$$`. | Parse `config --format json` trong bộ nhớ, chỉ in kết quả so sánh: app đọc Junior=True, db đọc Junior=True, mật khẩu trùng=True. Root và Junior có mật khẩu khác nhau. Không in giá trị bí mật. |

Lệnh tái hiện ban đầu chạy từ gốc repo:

```bash
cp junior/.env.example junior/.env
docker compose -f junior/docker-compose.yml config --quiet
docker compose -f junior/docker-compose.yml up -d --build
docker compose -f junior/docker-compose.yml ps -a
docker compose -f junior/docker-compose.yml logs --no-color
```

Lệnh `up -d` ban đầu trả mã 0 nhưng sau đó cả ba container đều `Exited (1)`. Vì vậy cần kiểm tra `ps`, log và health thay vì chỉ dựa vào mã trả về của `up -d`.

Log gốc được giữ cục bộ tại `junior/before-fix.log`, log sau sửa tại `junior/after-fix.log`. Hai file được `.gitignore` bỏ qua; các trích đoạn cần nộp đã ghi trong báo cáo này.

### Pipeline phát hành (release.yml): lỗi đã sửa

Các lỗi sau được phát hiện trong lần khảo sát trước release-1 bằng cách đọc workflow và đối chiếu cấu trúc repository. Sau đó chủ bài tự phát hành release-1 (thất bại) và release-2 (thành công); phần kiểm chứng dưới đây đã cập nhật theo kết quả cuối. Log/nguyên nhân release-1 được giữ ở cuối báo cáo. AI không thực hiện push hoặc tạo tag.

| # | Hiện tượng/cấu hình ban đầu | Nguyên nhân | Sửa tại `.github/workflows/release.yml` | Kiểm chứng thực tế |
|---|---|---|---|---|
| 1 | `on.push.branches: release-*` | Theo dõi branch, không kích hoạt bởi release tag như yêu cầu. | Đổi thành `on.push.tags: release-*`. | Run 46832591950: event=push, ref=release-2, conclusion=success. |
| 2 | Setup Java 11 | Không thống nhất với toolchain Java 17 trong `app/build.gradle` và Dockerfile. | Dùng Temurin 17. | Gradle trên Java 17: 3 test đạt; Docker build thành công. Không khẳng định đã quan sát lỗi Java 11 trên runner. |
| 3 | Chạy `./gradlew test` từ gốc repo | Wrapper nằm trong `app/`. | `working-directory: app`, xử lý CRLF của wrapper, cấp quyền thực thi; bản cuối chạy `clean test bootJar`. | Local 3/3 test; bước Test and build application của run release-2 success. |
| 4 | Docker build `context: .` | Dockerfile nằm trong `app/`, không có Dockerfile ở gốc. | `context: ./app`; bản cuối chọn target release nhận JAR đã test. | Build local không cache và Build and push trên GitHub release-2 đều thành công. |
| 5 | Không khai báo quyền push package | Quyền mặc định của GITHUB_TOKEN phụ thuộc cài đặt repo/organization, không bảo đảm ghi GHCR. | `contents: read`, `packages: write`; login bằng `secrets.GITHUB_TOKEN`. | Login GHCR và Build and push của release-2 success; image pull được từ GHCR. |
| 6 | Owner được đưa trực tiếp vào tên image | Tên repository image phải viết thường. | Chuyển owner thành chữ thường qua `tr`, dùng chung output cho hai tag. | actionlint đạt; owner hiện tại cho ra `ghcr.io/danhgianangluc-2/shoplite-km`. |
| 7 | Không có tag `latest`, thiếu truyền version release | Chưa đáp ứng DO-JA3/DO-JA4. | Push cả `${github.ref_name}` và `latest`; truyền `APP_VERSION` qua build-args. Giữ ARG/ENV có sẵn trong Dockerfile. | AI pull ẩn danh release-2/latest: cùng digest; inspect APP_VERSION=release-2. Chủ bài xác nhận API image GHCR trả release-2. |
| 8 | Không xác minh tag thuộc main | Có thể phát hành commit ngoài main. | Checkout toàn bộ lịch sử, `git merge-base --is-ancestor HEAD origin/main`; kiểm tra tên tag hợp lệ với Docker. | Guard release-2 success; API giải annotated tag về commit 4e07291, so với main cho status=identical. |

Test/build nằm trước login và build-push trong cùng job, không có `continue-on-error` hoặc `if: always()`. Nếu test/build thất bại, bước push bị bỏ qua theo điều kiện thành công mặc định của GitHub Actions. Image có label liên kết tới repository để hỗ trợ quản lý package.

### Kích thước image và phạm vi Dockerfile

Image ban đầu hiện `365MB` trong `docker image ls` trên Docker Desktop hiện tại; `docker image inspect .Size` lại trả khoảng 118 triệu byte. Không dùng con số inspect nhỏ hơn để kết luận đã đạt giới hạn hiển thị 300 MB. Docker Desktop dùng containerd có thể lưu cả dữ liệu nén và giải nén; xem [tài liệu Docker](https://docs.docker.com/desktop/features/containerd/).

Đã sửa `app/Dockerfile`: giữ stage Gradle build, thêm stage JDK Alpine chạy `jlink` để tạo runtime Java 17, giữ Java SE cùng `jdk.crypto.ec`, `jdk.unsupported`, `jdk.zipfs`; runtime cuối dùng Alpine với libstdc++, zlib và CA certificates. Tiếp tục chạy bằng user `shop`, giữ port 8080, ENTRYPOINT và ARG/ENV APP_VERSION. Không sửa mã ứng dụng hoặc dependency Gradle.

Kết quả image ứng viên local `shoplite-km:release-1`: **212 MB** theo `docker image ls`; `.Size=88665507` byte theo inspect; runtime khoảng 54.7 MiB, JAR khoảng 50.4 MiB theo `du -sh`. Đã kiểm tra cả PostgreSQL lẫn profile local H2 trên runtime này. Đây là image local, chưa phải image đã kéo từ GHCR.

### Kiểm thử đã thực hiện

Môi trường: Windows 11, PowerShell, Docker Desktop Linux engine, Docker Engine 29.5.3, Compose v5.1.4, Java 17. Lệnh Gradle thực tế dùng `app/gradlew.bat`; các lệnh Bash tương đương được ghi để chủ bài dùng Git Bash.

| Kiểm tra/lệnh thực tế | Kết quả |
|---|---|
| `cd app; .\gradlew.bat --no-daemon test` | BUILD SUCCESSFUL, nhưng test UP-TO-DATE; chưa dùng lần này làm bằng chứng test chạy mới. |
| `cd app; .\gradlew.bat --no-daemon --rerun-tasks test bootJar` | BUILD SUCCESSFUL in 1m 16s; 7 task thực thi. XML: tests=3, failures=0, errors=0, skipped=0; timestamp `2026-12-02T06:50:47`. Báo cáo: `app/build/reports/tests/test/index.html`. |
| `docker build --build-arg APP_VERSION=release-1 -t shoplite-km:release-1 ./app` | Build image cuối thành công; stage Gradle trong Docker thực thi 4 task, BUILD SUCCESSFUL in 1m 47s. |
| `docker image ls shoplite-km --format '{{.Repository}}:{{.Tag}} {{.Size}}'` | `shoplite-km:release-1 212MB` (<300 MB). |
| `docker compose -f junior/docker-compose.yml config --quiet` | Mã 0, không còn cảnh báo POSTGRES_PASSWORD thiếu. |
| `cp junior/.env.example junior/.env` rồi `docker compose -f junior/docker-compose.yml up -d --build` từ gốc repo | Thành công với cả ba service, giữ nguyên tên project/service/container theo cấu hình đề. |
| `docker compose -f junior/docker-compose.yml up -d --wait --wait-timeout 180` | Thành công. db/app đều healthy; proxy running. Proxy không khai báo Docker healthcheck. |
| `docker inspect shoplite-km-db-1 shoplite-km-app-1 shoplite-km-proxy-1` (chỉ trích trường không bí mật) | Cả ba running, RestartCount=0, RestartPolicy=unless-stopped. App Memory=536870912 byte (512 MiB); app/db PortBindings={}; proxy 8080→80. |
| GET `http://localhost:8080/api/products` | HTTP 200, danh sách trống trên database mới. |
| GET `http://localhost:8080/actuator/health` | HTTP 200, status=UP, components.db.status=UP, database=PostgreSQL. |
| `docker compose -f junior/docker-compose.yml exec -T proxy nginx -t` | syntax is ok; test is successful. |
| `docker run -d --name shoplite-km-release-check -e SPRING_PROFILES_ACTIVE=local -p 18080:8080 shoplite-km:release-1` | Container khởi động độc lập, không truyền APP_VERSION lúc run, không cần PostgreSQL. Dùng 18080 để không chiếm cổng proxy. |
| GET `http://localhost:18080/api/version` và `/actuator/health` | `{"version":"release-1"}`; health/db UP, database=H2. |
| POST sản phẩm hợp lệ, GET danh sách, POST dữ liệu sai trên container local | Lần lượt HTTP 201, 200 và 400; đã kiểm tra trên image cuối. |
| `docker run --rm -v "${PWD}:/repo:ro" -w /repo rhysd/actionlint:latest -color .github/workflows/release.yml` (PowerShell) | Mã 0, không có lỗi workflow. |
| `git merge-base --is-ancestor HEAD origin/main` | Mã 0 với HEAD ban đầu; chưa có commit/tag release mới. |
| `git diff --check`; `git ls-files -- .env junior/.env`; `git check-ignore -v .env junior/.env` | Không có lỗi whitespace; hai .env không được theo dõi, đều bị bỏ qua bởi `.gitignore`. |

Docker và `git ls-remote` ban đầu bị giới hạn quyền sandbox; đã chạy lại với quyền truy cập được cấp và thành công. Một lần gọi `docker image ls` với hai repository bị từ chối cú pháp; đã đo lại từng repository riêng. Những lỗi công cụ này không được coi là lỗi ứng dụng hay kết quả kiểm thử thành công.

Kiểm tra Git Bash: `bash -n intern/run_db.sh` và `bash -n intern/run_nginx.sh` đều mã 0. Không chạy lại hai script vì chúng xóa/tạo lại container Intern đang có. Các file cấu hình đã sửa dùng LF; Dockerfile và workflow xử lý CRLF của Gradle wrapper. Với lệnh `docker run` chứa đường dẫn Linux trong Git Bash, có thể đặt `MSYS_NO_PATHCONV=1` trước lệnh để tránh tự đổi đường dẫn; kiểm thử bind mount trong phiên này dùng PowerShell.

### Bằng chứng lần khởi động đầu trên volume trống

Trước phiên này chưa có container/volume Junior; các container Intern, Fresher và project khác đã tồn tại. Sau khi thu log lỗi và thử bản sửa, chỉ volume `shoplite-km_km-db` do phiên này tạo được làm mới để kiểm tra image cuối. Đã xác nhận label project=`shoplite-km`, volume=`km-db` trước lệnh `docker compose -f junior/docker-compose.yml down --volumes`. Không xóa dữ liệu của project khác. **Không chạy lại lệnh xóa volume này trên dữ liệu cần giữ.**

Log Compose ghi `Volume shoplite-km_km-db Creating` rồi `Created` trước lần up cuối. Trích log sau đó:

```text
PostgreSQL init process complete; ready for start up.
2026-12-02 06:57:40.555 UTC [1] LOG: listening on IPv4 address "0.0.0.0", port 5432
2026-12-02 06:57:40.570 UTC [1] LOG: database system is ready to accept connections
2026-12-02T06:57:49.793Z ... HikariPool-1 - Start completed.
2026-12-02T06:57:52.001Z ... Started ShopLiteApplication in 6.534 seconds (process running for 7.24)
```

Inspect lần cuối: db StartedAt=`2026-12-02T06:57:38.657664783Z`; app StartedAt=`2026-12-02T06:57:44.362753209Z`; proxy StartedAt=`2026-12-02T06:57:55.325639951Z`. DB sẵn sàng TCP trước khi app được start. Không thấy `PSQLException`, `UnknownHostException`, `Connection refused` hoặc `Application run failed` trong log app của lần này; db/app healthy, cả ba RestartCount=0. Việc PostgreSQL tự chạy/dừng server tạm trong initdb không phải restart container.

### Đối chiếu rubric chính thức mục 5.1

PASS dưới đây dựa trên kết quả local đã chạy trong các phiên trước, API GitHub/registry được AI kiểm tra trực tiếp và kết quả chạy image GHCR do chủ bài cung cấp. Nguồn được ghi rõ để không gán phép thử của chủ bài thành phép thử AI tự chạy.

| Tiêu chí | Trạng thái | Bằng chứng/giới hạn |
|---|---|---|
| DO-J1: đủ 3 dịch vụ | PASS | proxy/app/db đều running trong project shoplite-km. |
| DO-J2: API 200, health UP và db UP qua 8080 | PASS | HTTP qua Nginx đạt; database=PostgreSQL. |
| DO-J3: healthcheck db/app, cả hai healthy | PASS | Cấu hình healthcheck và inspect đều xác nhận. |
| DO-J4: app chờ db, không restart | PASS | Volume mới, SQL TCP trước app start, không lỗi kết nối, RestartCount=0. |
| DO-J5: pipeline xanh trên tag release-* | PASS | AI đối chiếu GitHub API: Release image run 46832591950 SUCCESS trên release-2, commit 4e07291; test/build/push và ancestry guard đều success. |
| DO-J6: image GHCR công khai, kéo chạy được | PASS | AI pull ẩn danh release-2 thành công; chủ bài xác nhận package Public, pull sau logout và chạy độc lập tại 8080 với H2/health UP, products 200. |
| DO-JA1: chỉ proxy publish port, restart policy | PASS | app/db không PortBindings; cả ba unless-stopped. |
| DO-JA2: giới hạn memory app | PASS | mem_limit=512m, inspect Memory=536870912. |
| DO-JA3: chỉ push khi test xanh, có latest | PASS | Workflow bắt buộc clean/test/build trước push. API: test success trước Build and push success; AI pull ẩn danh latest, cùng image/digest với release-2. |
| DO-JA4: version image phát hành đúng tag | PASS | Chủ bài xác nhận GET /api/version của image GHCR trả release-2. AI inspect image pull từ registry: APP_VERSION=release-2; build arg trong workflow đúng tên tag. |

Tổng nghiệm thu kỹ thuật: **10 PASS, 0 FAIL, 0 NOT VERIFIED** cho 6 tiêu chí Junior và cả 4 tiêu chí Junior+. Release-1 thất bại vẫn được giữ trong lịch sử sự cố, không còn là trạng thái phát hành cuối. Theo quy tắc đề, xếp level Junior+ còn phụ thuộc điều kiện Fresher đã tự làm đạt ở mốc 1; chủ bài tự xác nhận bằng chứng đó, AI không tự đánh dấu Pha 1 hoặc kết luận thay người chấm.

### Các vấn đề Intern/Fresher báo cáo riêng

- Root `docker-compose.yml` chỉ chờ db start, chưa chờ healthy; có nguy cơ race trên volume trống. Không sửa vì ngoài phạm vi; không khẳng định đã tái hiện race của Fresher.
- Root `.env.example` và script PostgreSQL Intern chứa mật khẩu dạng cố định. Nếu là thông tin bí mật thực tế, chủ bài cần thay riêng; không đưa lại giá trị vào báo cáo này. Hai `.env` thật không được Git theo dõi tại HEAD hiện tại.
- Hai script Intern có dòng shebang lặp; kiểm tra cú pháp đạt. Không chạy lại chúng để tránh tác động container hiện hữu.
- Image Fresher ban đầu hiển thị 365 MB ở Docker Desktop hiện tại. Dockerfile chung đã được thu gọn trong Pha 2 để đáp ứng yêu cầu kiểm tra image cuối của task này; không gán thay đổi đó cho Pha 1.
- Theo chủ bài, CI đã xanh trước phiên này; phiên AI chưa xác minh run đó và không tự đánh dấu Pha 1.

### Nhật ký dùng AI

Các dòng 1–7 ghi lại yêu cầu, đề xuất và trạng thái tại từng lần hỗ trợ trước phát hành. Chủ bài đã đưa bản sửa vào các commit 6639c35/4e07291 và tự phát hành release-2; đó là hành động đã được xác nhận, không phải tuyên bố rằng chủ bài đã review từng dòng mã. Dòng 8 chốt kết quả cuối. Chỉ ghi lý do giữ/sửa/bỏ của chủ bài khi chủ bài thực sự cung cấp; không tự viết thay quyết định cá nhân.

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Nhờ AI đóng vai Senior DevOps, khảo sát repo và trực tiếp hoàn thành Junior/Junior+, không sửa Java/test, không commit/push/tag. | Đọc cấu hình/lịch sử, tái hiện lỗi trước sửa, tách lỗi Intern/Fresher khỏi phạm vi triển khai. | AI đã thực hiện trong phạm vi được giao; chủ bài chưa xác nhận đã review từng thay đổi. |
| 2 | Sửa production đủ proxy → app → db, healthy và khởi động lần đầu không restart. | Sửa hai hostname, vị trí mount Nginx, truyền env_file riêng, thêm healthcheck SQL TCP/HTTP và depends_on healthy. | Đã triển khai và kiểm chứng local. Quyết định giữ/sửa/bỏ sau review: chờ chủ bài xác nhận. |
| 3 | Hoàn thành DO-JA1 và DO-JA2. | Chỉ proxy publish 8080, mỗi service unless-stopped, app mem_limit 512m. | Đã triển khai, inspect xác nhận. Chưa tự khai chủ bài đã chấp nhận cấu hình. |
| 4 | Sửa release pipeline, dùng GITHUB_TOKEN, hai tag và APP_VERSION. | Tag trigger, Java 17, đường dẫn app, packages:write, lowercase owner, ancestry guard, test trước push, release/latest và version build arg. | Đã triển khai, actionlint và build/test local đạt; chưa phát hành thật. Chờ chủ bài review và tự push/tag. |
| 5 | Kiểm tra image cuối không quá 300 MB. | Không dựa riêng vào con số inspect nhỏ hơn; dùng jlink và Alpine để giảm runtime. | AI đã sửa Dockerfile vì yêu cầu giới hạn image; đo còn 212 MB, kiểm tra PostgreSQL và H2 đạt. Chờ chủ bài quyết định giữ/sửa/bỏ sau review. |
| 6 | Cung cấp rubric chính thức DO-J1–DO-J6/DO-JA1–DO-JA4, yêu cầu tiếp tục tới khi xong và không bịa kết quả. | Đối chiếu đúng từng mã; tách PASS local và NOT VERIFIED GitHub/GHCR, không tự nhận 10/10. | Chủ bài đã cung cấp rubric và xác nhận mục tiêu kỹ thuật 10/10; chưa xác nhận kết quả cuối hoặc các thay đổi cụ thể. |
| 7 | Release image thất bại ở commit 6639c35/tag release-1; yêu cầu đọc log, đối chiếu source, build không cache, sửa nguyên nhân và chuẩn bị release-2. | Sau khi API log trả 403, yêu cầu log Gradle chi tiết; chủ bài đã cung cấp log HTTP 429. Sửa release đóng gói đúng JAR đã qua clean/test/build trên runner, giữ target mặc định build source, mở ngoại lệ .dockerignore chỉ cho JAR cần thiết. Không đổi dependency, không thêm mirror/retry tùy tiện hoặc bỏ test. | AI đã triển khai theo phạm vi được giao và kiểm thử local; chưa có xác nhận chủ bài review/chấp nhận bản sửa mới. Chủ bài tự commit/push/tag release-2 sau review; release-1 giữ nguyên. |
| 8 | Chủ bài xác nhận đã phát hành release-2 tại 4e07291, mở Public Package trong Organization, chuyển package Public, pull sau logout và chạy image thành công; yêu cầu AI kiểm tra latest/Actions, hoàn thiện báo cáo và không sửa code/config. | AI đọc GitHub API run/jobs/tag, dùng Docker config riêng không có credentials để pull cả release-2/latest, đối chiếu image ID/digest và APP_VERSION; cập nhật bảng 10 tiêu chí, ghi sự cố policy Public và tách rõ nguồn bằng chứng. | Chủ bài xác nhận đã thực hiện phát hành và thay đổi quyền Public; AI xác minh độc lập Actions/pull/digest. Giữ nguyên source/config đã phát hành vì không phát hiện lỗi mới, chỉ sửa báo cáo. Việc review từng đề xuất hoặc lý do quyết định cá nhân ngoài các hành động trên chưa được chủ bài cung cấp; không tự khai đã được chấp nhận. |

Nhật ký này ghi công việc được AI hỗ trợ trong Pha 2. Không tự tích các ô Pha 1, không ghi thay chủ bài rằng đã tự làm, review hoặc chấp nhận. Chủ bài cần điền họ tên/mã sinh viên/lớp và cập nhật cột quyết định sau khi kiểm tra diff.

### Bàn giao lần triển khai trước release-1

Các file sửa để nộp: `junior/docker-compose.yml`, `junior/nginx/default.conf`, `junior/.env.example`, `.github/workflows/release.yml`, `app/Dockerfile`, `bai_lam.md`. Không thêm file source/test. File tạo cục bộ được bỏ qua: `junior/.env`, hai log kiểm chứng và các output Gradle. Không sửa root `.env`.

Giữ hệ thống Junior chạy tại http://localhost:8080. Container kiểm thử tạm `shoplite-km-release-check` đã được xóa sau khi kiểm tra; các container/volume ngoài Junior giữ nguyên. Không có Git commit/tag/push nào được AI thực hiện.

### Các bước GitHub đã hoàn thành và phần bàn giao còn lại

1. Chủ bài đã commit/push main và tag release-2 tại 4e07291. AI đối chiếu API: ShopLite CI và Release image đều SUCCESS, tag thuộc main.
2. Workflow vẫn dùng GITHUB_TOKEN với packages:write. Test and build application thành công trước bước Build and push; không thay token/mật khẩu để giải quyết visibility.
3. Theo xác nhận của chủ bài, quyền Public Package ban đầu bị policy Organization khóa; chủ bài đã bật quyền đó trong Organization Settings rồi chuyển package shoplite-km sang Public. AI không thao tác các cài đặt này.
4. AI pull ẩn danh cả release-2 và latest thành công, cùng digest. Chủ bài xác nhận đã chạy image GHCR tại cổng 8080, products 200, health/H2 UP và version release-2.
5. Phần bàn giao còn lại: chủ bài điền họ tên/mã sinh viên/lớp, xác nhận Pha 1 theo bằng chứng mốc 1, review báo cáo và tự commit/push cập nhật tài liệu nếu muốn nộp. Không cần phát hành lại image hay tạo tag mới cho lần cập nhật báo cáo này.

Tham khảo cấu hình quyền và package theo [GitHub: publish Docker images](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images) và [GitHub: package visibility/access](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility). `service_healthy` theo [Docker: startup order](https://docs.docker.com/compose/how-tos/startup-order/).

### Lệnh Git để chủ bài tự nộp bản báo cáo cuối (Git Bash, từ gốc repo)

Release-2 đã phát hành thành công, không chạy lại lệnh tạo/push tag đó. Nếu nộp cập nhật báo cáo, chủ bài tự chạy sau khi review; AI chưa thực hiện các lệnh ghi Git:

```bash
git branch --show-current
git status --short
git diff --check
git diff
git ls-files -- .env junior/.env
git add bai_lam.md
git diff --cached --check
git diff --cached --name-only
git commit -m "docs: record release-2 verification and final Junior results"
git push origin main
```

Commit tài liệu mới trên main không thay đổi image release-2 hoặc vị trí tag. Nếu push bị từ chối vì main đã thay đổi, dừng để tích hợp thay đổi; không force-push, không xóa/di chuyển release-1 hoặc release-2.

### Lệnh tái kiểm chứng image GHCR đã phát hành

Các lệnh dưới để chủ bài tái kiểm tra khi cần; không yêu cầu chạy lại để thay thế bằng chứng đã có. Git Bash, từ gốc repo. Dùng thư mục Docker config tạm để kiểm tra pull không có đăng nhập; `cygpath` chuyển đường dẫn cho Docker CLI Windows:

```bash
anon_config="$(cygpath -w "$(mktemp -d)")"
docker --config "$anon_config" pull ghcr.io/danhgianangluc-2/shoplite-km:release-2
docker --config "$anon_config" pull ghcr.io/danhgianangluc-2/shoplite-km:latest
docker image inspect ghcr.io/danhgianangluc-2/shoplite-km:release-2 --format '{{.Id}}'
docker image inspect ghcr.io/danhgianangluc-2/shoplite-km:latest --format '{{.Id}}'
```

Đối chiếu ID của hai tag ngay sau phát hành. Để chạy đúng lệnh cổng 8080 của đề, tạm dừng riêng proxy nhằm nhường cổng (giữ app/db/volume):

```bash
docker compose -f junior/docker-compose.yml stop proxy
docker run --rm -e SPRING_PROFILES_ACTIVE=local -p 8080:8080 ghcr.io/danhgianangluc-2/shoplite-km:release-2
```

Mở Git Bash thứ hai và đợi app start, sau đó:

```bash
curl --fail-with-body -i http://localhost:8080/api/products
curl --fail-with-body http://localhost:8080/actuator/health
curl --fail-with-body http://localhost:8080/api/version
```

Kết quả chủ bài đã cung cấp khi chạy image GHCR: products HTTP 200 với `[]`; health/db UP với H2; version `{"version":"release-2"}`. AI không chạy lại container GHCR trong phiên nghiệm thu cuối, chỉ trực tiếp pull/inspect; kết quả HTTP ghi theo nguồn chủ bài. Nếu tái kiểm tra, nhấn Ctrl+C ở cửa sổ docker run rồi khôi phục proxy:

```bash
docker compose -f junior/docker-compose.yml up -d proxy
```

URL workflow xanh, kết quả pull ẩn danh, hai tag và digest đã được AI xác minh, ghi ở mục nghiệm thu cuối. Kết quả Public Package và chạy HTTP được chủ bài cung cấp. `latest` là tag có thể thay đổi ở lần phát hành sau; so sánh trong báo cáo chỉ áp dụng tại thời điểm kiểm tra release-2.

### Sự cố phát hành release-1 và bản sửa chuẩn bị release-2

**Bằng chứng GitHub thực tế.** Chủ bài cung cấp [run 46829958052](https://github.com/danhgianangluc-2/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc/actions/runs/46829958052) và [job 143284261473](https://github.com/danhgianangluc-2/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc/actions/runs/46829958052/job/143284261473). GitHub API xác nhận run này dùng commit `6639c35ecc33da94dbb788dba1fb693918b558b2`, ref release-1, conclusion=failure. API jobs xác nhận ancestry guard, Setup JDK 17, Test and build application và Login GHCR đều success; Build and push failure. [CI run 46829904844](https://github.com/danhgianangluc-2/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc/actions/runs/46829904844) tại cùng SHA là success.

Máy không có `gh` trong PATH hoặc thư mục cài đặt chuẩn; không chạy được `gh run view ... --log-failed`. API tải job log trả HTTP 403 với message `Must have admin rights to Repository.` AI đã yêu cầu log chi tiết thay vì kết luận sớm; chủ bài đã dán đầy đủ phần Build and push. Trích đúng log chủ bài cung cấp:

```text
#18 10.04 FAILURE: Build failed with an exception.
#18 10.04 * What went wrong:
#18 10.04 A problem occurred configuring root project 'shoplite'.
#18 10.04 > Could not resolve all artifacts for configuration ':classpath'.
#18 10.04    > Could not resolve org.springframework.boot:spring-boot-buildpack-platform:3.3.5.
#18 10.04             > Could not GET 'https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-buildpack-platform/3.3.5/spring-boot-buildpack-platform-3.3.5.pom'. Received status code 429 from server: Too Many Requests
#18 10.05 BUILD FAILED in 9s
```

Các dependency khác cùng bị 429: `spring-boot-loader-tools:3.3.5`, `commons-compress:1.25.0`, `spring-core:6.1.14`. Wrapper đã tải Gradle và chạy đến bước cấu hình project; `exit code: 1` ở Dockerfile dòng 7 chỉ là lỗi tổng kết sau khi Gradle không tải được POM.

**Nguyên nhân và khác biệt local/CI.** Maven Central giới hạn lượt truy cập của request từ môi trường build GitHub. Pipeline cũ chạy `test bootJar` thành công trên runner rồi build lại JAR trong stage `gradle:8.10.2-jdk17`, với Gradle user home/cache riêng không tự nhận cache từ actions/setup-java. Bước Docker vì thế phải resolve/tải lại plugin dependencies và gặp 429. Không có bằng chứng source sai, Wrapper thiếu, Java không tương thích hoặc lỗi GHCR token gây ra lần thất bại này.

Local trước đó có một số Docker layer được cache; tuy nhiên lần điều tra này build `--no-cache` từ source commit cũ vẫn thành công. Vì vậy không kết luận rằng chỉ cache mới làm local chạy được: việc có bị 429 phụ thuộc đường mạng/thời điểm/request thực tế. Cả ba base image digest trong log GitHub trùng digest local: Gradle `c2900027...e748`, Temurin `c4ca466f...e873`, Alpine `f59abe65...71bf`. Không xác định được egress IP hoặc quota cụ thể của runner từ log hiện có. [Sonatype giải thích 429 và cách giảm lượt tải lặp](https://central.sonatype.org/faq/429-error/).

`docker pull ...:release-1` bị denied là hiện tượng do chủ bài báo. Run này thất bại trước khi xuất/push image nên không chứng minh tag image release-1 đã được publish. Riêng thông báo denied không đủ phân biệt image chưa tồn tại, package private hay thiếu quyền; không tự suy ra token GHCR sai, nhất là bước Login GHCR đã success.

**Đối chiếu source.** Đầu phiên: main/HEAD=`6639c35`, working tree sạch. Đọc cả Dockerfile, .dockerignore, build.gradle, settings.gradle, gradlew và gradle/wrapper. `gradle-wrapper.jar` có trong Git, SHA-256 `7d3a4ac4de1c32b59bc6a4eb8ecb8e612ccd0cf1ae1e99f66902da64df296172`; gradlew có mode `100755`. Các file build khớp blob commit sau khi chuẩn hóa CRLF/LF. Wrapper/properties local có CRLF, commit có LF; Dockerfile xử lý CRLF trước khi chạy wrapper. Không có file build chưa commit ngoài các output bị ignore. .dockerignore cũ loại `.gradle` và `build`, vì vậy Gradle cache/JAR local không được COPY vào Docker stage cũ.

Đã xuất archive sạch từ commit cũ và build với `--no-cache`: image `shoplite-release-repro:6639c35`, exit=0, Gradle BUILD SUCCESSFUL in 1m 51s, 4 task thực thi. Archive đầu dùng line endings checkout Windows, được Dockerfile chuẩn hóa wrapper. Đã tạo thêm snapshot bằng `git -c core.autocrlf=false archive`: so từng file với `git show 6639c35:<path>`, đủ 31 file, không khác byte nào. Không đổi nhánh/reset/stash; không dùng file cache hoặc JAR bị ignore để bổ sung source thiếu. Snapshot nằm trong `app/.gradle/release-investigation/6639c35-lf` và không được commit. Lỗi 429 của GitHub không tái hiện tại local trong lần kiểm tra này.

**Bản sửa có căn cứ (3 file cấu hình và báo cáo).**

- `app/Dockerfile`: tách stage runtime dùng chung; thêm target `release` chỉ COPY `build/libs/shoplite.jar` đã tạo/test trên runner. Target cuối `final` vẫn build source bằng Gradle để giữ cách dùng Docker Compose và lệnh build thông thường. Hai target cùng runtime, user shop, ENTRYPOINT và ARG/ENV APP_VERSION. COPY đặt ownership shop.
- `app/.dockerignore`: mở ngoại lệ chỉ cho `build/libs/shoplite.jar`; vẫn loại Gradle cache, test reports, classes và các output khác. JAR vẫn không được Git theo dõi.
- `.github/workflows/release.yml`: `clean test bootJar` bắt buộc thành công trước push; build-push chọn `target: release` và context đường dẫn `./app` để nhận JAR runner vừa tạo. Giữ tag trigger, main ancestry guard, Java 17, GITHUB_TOKEN, packages:write, lowercase image, release/latest và build arg APP_VERSION.
- `bai_lam.md`: bổ sung log/nguyên nhân/thử nghiệm/nhật ký AI, cập nhật DO-J5 thành FAIL theo run đã quan sát, chuyển hướng dẫn nộp và kiểm tra image sang release-2.

BuildKit chỉ dựng các stage phụ thuộc target đã chọn, vì vậy target release không chạy stage Gradle builder; xem [Docker multi-stage builds](https://docs.docker.com/build/building/multi-stage/). Đây là thay đổi luồng đóng gói artifact đã test, không bỏ test hoặc đổi dependency để lách lỗi. Không thêm mirror, không retry dồn dập, không sửa Java/test/Wrapper/build.gradle. Bản sửa loại bỏ lượt tải Maven thứ hai trong Docker release; bước test/build trên runner vẫn cần truy cập repository khi dependency chưa được cache, nên không tuyên bố mọi lỗi mạng/429 bên ngoài đã được loại trừ.

**Kiểm chứng mới sau sửa.**

| Kiểm tra thực tế | Kết quả |
|---|---|
| `cd app; .\gradlew.bat --no-daemon clean test bootJar` | BUILD SUCCESSFUL in 1m 10s; 8 task thực thi. XML: 3 test, 0 failures, 0 errors, 0 skipped; timestamp `2026-12-02T07:16:57`. |
| `docker build --no-cache --progress=plain --build-arg APP_VERSION=release-2 -t shoplite-release-check app` | Exit=0; Gradle trong Docker BUILD SUCCESSFUL in 2m 45s, 4 task thực thi. Chứng minh target mặc định vẫn build được từ source. |
| `docker build --no-cache --progress=plain --target release --build-arg APP_VERSION=release-2 -t shoplite-release-package-check app` | Exit=0; log có COPY JAR ở target release, không có lệnh gradlew, tải Gradle hoặc request Maven dependency. |
| Kích thước `docker image ls` | Cả `shoplite-release-check` và `shoplite-release-package-check` đều 212 MB. Inspect Size lần lượt 88665565 và 88665629 byte; cả hai User=shop. |
| Chạy image target release: `docker run -d --name shoplite-release2-package-smoke -e SPRING_PROFILES_ACTIVE=local -p 127.0.0.1:18082:8080 shoplite-release-package-check` | Khởi động độc lập, profile local/H2, không truyền APP_VERSION lúc run. `docker exec ... id` trả uid=100(shop), gid=101(shop). |
| HTTP trên `127.0.0.1:18082` | Products HTTP 200 `[]`; health/db UP, database H2; `/api/version` trả `{"version":"release-2"}`. |
| SHA-256 JAR runner và JAR bên trong image target release | Trùng chính xác: `2a4b8723f3d5091f53f26672740a418a58756ff7fedf8e1b0b3b3f309c5b55c0`. |
| Chạy image build source mặc định trên `127.0.0.1:18083` | Profile local/H2, health/db UP, version release-2; uid=100(shop), gid=101(shop). |
| `docker compose -f junior/docker-compose.yml up -d --build --wait --wait-timeout 180` | PASS với volume hiện có, không xóa volume/dữ liệu. Đầu phiên không có container Junior đang chạy, chỉ còn volume; đã khởi động lại đủ ba service để kiểm tra hồi quy. |
| Inspect và HTTP Junior sau build Dockerfile mới | db/app healthy; cả ba running, RestartCount=0, unless-stopped; app User=shop, Memory=536870912; app/db không publish port, proxy 8080→80. Products HTTP 200 `[]`; health PostgreSQL/db UP. |
| `actionlint .github/workflows/release.yml` qua container rhysd/actionlint | Mã 0, không có lỗi workflow. Test vẫn bắt buộc thành công trước push; target release giữ APP_VERSION và cả hai tag. |
| Git diff, file bảo vệ và tag cũ | Chỉ 4 file thay đổi: Dockerfile, .dockerignore, release.yml, bai_lam.md. Java/test/build.gradle/Wrapper/CI/Junior Compose không thay đổi; .env và JAR không được Git theo dõi; release-1 giữ nguyên SHA. |

Phép thử HTTP đầu dùng `localhost` trong khi port tạm chỉ bind `127.0.0.1` đã hết thời gian chờ. Đọc log và gọi health bên trong container xác nhận app UP; gọi lại qua đúng `127.0.0.1` thành công. Không sửa app để xử lý lỗi địa chỉ của phép thử.

Log build mới được lưu cục bộ ở `app/.gradle/release-investigation/final-source-no-cache.log` và `final-release-target-no-cache.log` (ignored). Archive/log điều tra đầu tiên từng đặt trong `app/build` đã bị tác vụ `clean` xóa; kết quả build đầu được ghi từ output thực tế của công cụ, không tạo lại log giả. Bằng chứng mới lưu dưới `.gradle` để không bị `clean` xóa.

Giữ hệ thống Junior chạy ở cổng 8080 sau kiểm thử. Hai container smoke `shoplite-release2-package-smoke` và `shoplite-release2-source-smoke` do phiên này tạo được xóa sau khi lấy bằng chứng; không xóa container/volume của project khác. Phép thử cuối không xóa hoặc làm mới volume Junior hiện có.

Trạng thái tại lần bàn giao bản sửa trước phát hành: release-1 giữ nguyên commit `6639c35ecc33da94dbb788dba1fb693918b558b2`; khi đó release-2/GHCR còn chờ kiểm chứng. Chủ bài sau đó đã tự phát hành release-2 và xử lý quyền Public; các bằng chứng mới và kết quả PASS cuối cùng được ghi ở mục kế tiếp. AI không commit/push/tạo tag, rerun Actions hoặc thay visibility package.

### Nghiệm thu phát hành release-2 và quyền Public Package

Ngày chốt bằng chứng: 02/12/2026 (Asia/Saigon). Phiên này bắt đầu trên main, HEAD `4e072910294eec86e68515a1e8993dc19dfa83dd`, working tree sạch. Chỉ cập nhật `bai_lam.md`, không sửa thêm source/config và không chạy lại Gradle/Docker build vì không có thay đổi triển khai cần kiểm thử lại.

**Bằng chứng do chủ bài cung cấp:**

- Đã commit/push main và tag release-2 tại commit 4e07291.
- Đã bật Public Package trong Organization Settings rồi chuyển package shoplite-km sang Public.
- Đã `docker logout ghcr.io`, sau đó pull release-2 thành công không cần đăng nhập; digest `sha256:831193b1a262096a795f7e2cdd0086cdd413ec56475981c6caefd51688d62c64`.
- Đã chạy image GHCR độc lập với `SPRING_PROFILES_ACTIVE=local` tại cổng 8080. GET `/actuator/health`: status UP, db H2 UP; GET `/api/version`: `{"version":"release-2"}`; GET `/api/products`: HTTP 200, body `[]`.

AI ghi nhận các kết quả HTTP trên theo lời xác nhận của chủ bài; không tự nhận đã trực tiếp chạy lại chúng trong phiên này. Các phép thử local của AI ở các phiên trước được giữ ở phần kiểm thử tương ứng.

**AI trực tiếp kiểm tra GitHub API:**

| Hạng mục | Kết quả thực tế |
|---|---|
| Release image | [Run 46832591950](https://github.com/danhgianangluc-2/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc/actions/runs/46832591950): status completed, conclusion success, event push, head_branch release-2, head_sha 4e072910294eec86e68515a1e8993dc19dfa83dd. |
| Job phát hành | [Job 143293091041](https://github.com/danhgianangluc-2/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc/actions/runs/46832591950/job/143293091041): conclusion success. |
| Thứ tự test và push | Test and build application success từ 07:26:07Z đến 07:26:26Z; Build and push success từ 07:26:32Z đến 07:27:01Z ngày 02/12/2026. Nguồn: API jobs, không phải log test đầy đủ. |
| ShopLite CI | [Run 46832457113](https://github.com/danhgianangluc-2/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc/actions/runs/46832457113): success trên main, cùng commit 4e07291. |
| Tag và main | refs/tags/release-2 là annotated tag object d1ab2860c0b61a1795ef8a21fb6b819604fda060, trỏ commit 4e072910294eec86e68515a1e8993dc19dfa83dd. API compare commit...main: status identical, ahead_by=0, behind_by=0. Guard Validate release tag belongs to main cũng success. |

API metadata/jobs đủ truy cập để xác nhận kết quả run và thứ tự các bước; không cần yêu cầu chủ bài cung cấp thêm bằng chứng Actions. Không khẳng định đã tải được toàn bộ log hoặc tự đọc số lượng test trên runner; số 3/3 trong phần trước là kết quả test local đã thực thi.

**AI trực tiếp pull ẩn danh và so sánh image:** dùng Docker config riêng tại `app/.gradle/release-verification/docker-anonymous/config.json`, chỉ có `{"auths":{"ghcr.io":{}}}`, không chứa token/password, credential store hoặc helper. Kết nối Docker Desktop Linux bằng endpoint đọc từ `docker context inspect desktop-linux`; không đổi config đăng nhập Docker hiện hữu. Lệnh PowerShell thực tế (biến `$taskConfigDir` và `$taskDockerHost` đã được thiết lập theo mô tả trên):

```powershell
docker --config $taskConfigDir --host $taskDockerHost pull ghcr.io/danhgianangluc-2/shoplite-km:release-2
docker --config $taskConfigDir --host $taskDockerHost pull ghcr.io/danhgianangluc-2/shoplite-km:latest
docker --config $taskConfigDir --host $taskDockerHost image inspect ghcr.io/danhgianangluc-2/shoplite-km:release-2
docker --config $taskConfigDir --host $taskDockerHost image inspect ghcr.io/danhgianangluc-2/shoplite-km:latest
```

Cả hai lệnh pull trả mã 0, `Status: Image is up to date`; vẫn truy vấn registry thành công bằng cấu hình không có credentials, không tuyên bố đã tải lại toàn bộ layer. Cả hai in:

```text
Digest: sha256:831193b1a262096a795f7e2cdd0086cdd413ec56475981c6caefd51688d62c64
```

Inspect hai tag cho cùng image ID `sha256:831193b1a262096a795f7e2cdd0086cdd413ec56475981c6caefd51688d62c64` và cùng RepoDigest `ghcr.io/danhgianangluc-2/shoplite-km@sha256:831193b1a262096a795f7e2cdd0086cdd413ec56475981c6caefd51688d62c64`. Config.User=`shop`, Config.Env có `APP_VERSION=release-2`; label source trỏ đúng repository. Kết luận: **latest pull công khai được và trỏ cùng image với release-2 tại thời điểm kiểm tra**. Pull chỉ bổ sung/cập nhật image tag local, không push hoặc thay đổi tag ở registry.

**Sự cố quyền Public Package bị Organization khóa:**

| Nội dung yêu cầu báo cáo | Bằng chứng và cách xử lý |
|---|---|
| Hiện tượng, nơi phát hiện | Theo chủ bài, quyền Public Package bị khóa ở Organization, cản trở chuyển package shoplite-km sang Public. Không có screenshot hoặc nguyên văn thông báo UI được cung cấp; không dựng thông báo lỗi hoặc thời điểm thao tác. |
| Nguyên nhân | Theo xác nhận của chủ bài: chính sách Public Package ở cấp Organization chưa cho phép. Đây là quyền hiển thị package, tách biệt với lỗi Maven HTTP 429 của release-1 và quyền packages:write để workflow push image. |
| Cách sửa, nơi sửa | Chủ bài bật quyền Public Package trong Organization Settings, sau đó chuyển shoplite-km sang Public ở phần cài đặt package. Không sửa repository, Dockerfile hoặc token để thực hiện thay đổi này; AI không thao tác Organization/package settings. |
| Lệnh kiểm chứng của chủ bài | `docker logout ghcr.io` rồi `docker pull ghcr.io/danhgianangluc-2/shoplite-km:release-2`: chủ bài xác nhận thành công không đăng nhập. |
| Kiểm chứng độc lập của AI | Hai lệnh pull qua config riêng không credentials như trên: release-2 và latest đều mã 0, cùng digest; xác nhận registry đang cho phép pull công khai. AI không xác minh trực tiếp màn hình policy Organization trước/sau. |

**Kết luận bàn giao cuối:** 10/10 tiêu chí kỹ thuật đã PASS theo các nguồn bằng chứng được phân biệt ở trên; bảng rubric chính thức đã cập nhật. Các checkbox Pha 1 và thông tin cá nhân để chủ bài tự điền; điều kiện Fresher tự làm đạt ở mốc 1 không được suy ra từ thành công của bản triển khai có AI hỗ trợ. Chưa có commit/push/tag mới nào do AI thực hiện; source và cấu hình giữ nguyên commit phát hành 4e07291.

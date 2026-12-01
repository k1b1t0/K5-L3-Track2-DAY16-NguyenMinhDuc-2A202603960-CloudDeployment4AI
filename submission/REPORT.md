# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Minh Đức · `2A202603960` |
| Cloud và cách triển khai | Google Cloud (Cloud Run) · Terraform (`./gcp/lab.sh deploy-tf`) |
| Tên lab và Region | `day16-2a202603960-tf` · `us-central1` (Project: `vin-ai-day-16-516412`) |
| Release, provider và model | `v1` · `gemini` · `gemini-3.5-flash-lite` |
| Image digest | `sha256:b24221b560c692aa930bb795b5ca22b719ed6f20923da0b33a107c81b87a4357` |

## Deploy và kiểm chứng API

Kết quả deploy (`./gcp/lab.sh deploy-tf v1`):

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

Outputs:

image_name = "us-central1-docker.pkg.dev/vin-ai-day-16-516412/day16-2a202603960-tf/chatbot"
runtime_service_account = "day16-2a202603960-tf@vin-ai-day-16-516412.iam.gserviceaccount.com"
secret_name = "day16-2a202603960-tf-llm-api-key"
service_url = "https://day16-2a202603960-tf-433nkdbfla-uc.a.run.app"
Deployed v1 (sha256:b24221b560c692aa930bb795b5ca22b719ed6f20923da0b33a107c81b87a4357).
```

Kết quả kiểm chứng API (`./gcp/lab.sh verify`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.5-flash-lite", "provider": "gemini", "request_id": "3aba9be506bf4e7886c5360bb11f1e3c", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud (AWS) gồm các bước chính sau:\n\n1. **Lưu trữ Image:** Đẩy Docker image của chatbot lên **ECR (Elastic Container Registry)**.\n2. **Cấu hình lịch trình & dịch vụ:** Thiết lập **ECS (Elastic Container Service)** để điều phối và quản lý service của chatbot.\n3. **Cung cấp tài nguyên tính toán:** Sử dụng **Fargate** để chạy container mà không cần quản lý máy chủ (serverless compute).\n4. **Giám sát & Logging:** Thiết lập **CloudWatch** để thu thập và theo dõi nhật ký hoạt động (logs) của hệ thống."}
```

## Đối chiếu log

Dòng `chat_ok` từ Cloud Logging (`./gcp/lab.sh logs`) khớp `request_id=3aba9be506bf4e7886c5360bb11f1e3c`:

```text
2026-12-01 13:15:10 INFO:     chat_ok request_id=3aba9be506bf4e7886c5360bb11f1e3c version=v1 latency_ms=1777 tool_calls=1
```

- **Release:** `v1`
- **`tool_calls`:** `1`
- **`latency_ms`:** `1777`

## Danh tính, đường request và secret

- **Danh tính deploy:** Tài khoản Google cá nhân (`nguyenminhduc2882005@gmail.com`, vai trò Owner trên project `vin-ai-day-16-516412`) xác thực qua `gcloud` để chạy Terraform, build/push Docker image lên Artifact Registry, nạp secret version vào Secret Manager và triển khai Cloud Run.
- **Danh tính runtime:** Service Account riêng `day16-2a202603960-tf@vin-ai-day-16-516412.iam.gserviceaccount.com` gắn cho Cloud Run service, chỉ được cấp quyền tối thiểu `roles/secretmanager.secretAccessor` trên đúng secret `day16-2a202603960-tf-llm-api-key`.
- **Nơi chứa key:** `LLM_API_KEY` được lưu trong **Google Cloud Secret Manager** (`day16-2a202603960-tf-llm-api-key`), nạp qua `gcloud secrets versions add` ngoài luồng Terraform (tránh lưu plaintext vào `.tfstate`) và inject vào container runtime qua biến môi trường `LLM_API_KEY`.
- **Đường đi request:** Máy gọi (`./gcp/lab.sh verify`) lấy Google ID token từ `gcloud auth print-identity-token` rồi gửi request qua **HTTPS** kèm header `Authorization: Bearer <ID_TOKEN>` tới endpoint Cloud Run (`https://day16-2a202603960-tf-433nkdbfla-uc.a.run.app`). Cloud Run kiểm tra quyền IAM (`roles/run.invoker`) trước khi chuyển tiếp request vào container ở cổng `8080` (`/ready`, `/version`, `/chat`).

## Dọn tài nguyên

- **Tên lab:** `day16-2a202603960-tf` (`GCP_PROJECT=vin-ai-day-16-516412`, `GCP_REGION=us-central1`)
- **Lệnh đã dùng:** `./gcp/lab.sh destroy-tf`
- **Bằng chứng hoàn tất:**

```text
Destroy complete! Resources: 5 destroyed.
cleanup_ok lab=day16-2a202603960-tf
```

## Phần tự chọn hoặc lỗi còn gặp

- Không chạy phần tự chọn L4 (`v2`).
- **Lỗi gặp phải trong quá trình thực hiện:** Khi chạy `./gcp/lab.sh verify` lần đầu với `gemini-3.1-flash-lite` và thử nghiệm trên local với `gemini-3.1-flash-lite-preview`, API `/chat` trả về HTTP `502` (`error_type=GoogleAPIError`). Kiểm tra chi tiết bên trong container local cho thấy model gặp lỗi `503 UNAVAILABLE` từ phía Google API do quá tải tạm thời. Sau khi đổi sang `gemini-3.5-flash-lite` trong `.env`, kiểm chứng local đạt `status: ok`, cập nhật lại lên Cloud Run (`./gcp/lab.sh deploy-tf v1`) và chạy `./gcp/lab.sh verify` thành công.

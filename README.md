# devops_task11
# DevOps Internship - Task 11: Docker Compose
**User:** Janzj

## 1. Architecture
- **Service 1 (Web):** Custom Python/Flask app built from `Dockerfile`. Maps host port 8000 to container port 5000.
- **Service 2 (Redis):** Standard `redis:alpine` image for caching.
- **Network:** Docker Compose automatically created a `default` network so `web` could resolve `redis` by hostname.

## 2. Execution Evidence
- **Command:** `docker compose up -d`
- **Verification:**
    - `docker compose ps` confirms both containers are Up.
    - `curl localhost:8000` confirms the web app can write to the redis database (Counter = 1, 2, 3...).

## 3. Evidence
<img width="960" height="1020" alt="Screenshot 2026-02-04 201356" src="https://github.com/user-attachments/assets/ff1c5f91-ff74-4e34-b59e-d7a114016cab" />
<img width="960" height="1020" alt="Screenshot 2026-02-04 201328" src="https://github.com/user-attachments/assets/8de5a946-10a7-4033-a0d0-d4044d6c9024" />
<img width="960" height="1020" alt="Screenshot 2026-02-04 201255" src="https://github.com/user-attachments/assets/58c2fb7c-ea6f-4850-85c4-2ecad7ee67c3" />
<img width="960" height="1020" alt="Screenshot 2026-02-04 201210" src="https://github.com/user-attachments/assets/e71d22f3-30dc-421c-b0a8-911c0ed0894b" />
<img width="960" height="1020" alt="Screenshot 2026-02-04 201155" src="https://github.com/user-attachments/assets/dfe5e38c-637a-4413-8f81-2d2fcf8698dc" />
<img width="960" height="1020" alt="Screenshot 2026-02-04 201150" src="https://github.com/user-attachments/assets/4240960d-53df-42bf-82ae-6797bdc848d7" />
<img width="960" height="1020" alt="Screenshot 2026-02-04 201145" src="https://github.com/user-attachments/assets/0688a70b-4fb3-4402-b47a-d74a9a74a4a0" />
<img width="960" height="1020" alt="Screenshot 2026-02-04 201140" src="https://github.com/user-attachments/assets/6b1b45a5-468b-4f22-90bb-7cce53339a71" />
<img width="960" height="1020" alt="Screenshot 2026-02-04 201132" src="https://github.com/user-attachments/assets/1a2f8fc8-0095-4ddf-876e-225382a5af46" />
<img width="960" height="1020" alt="Screenshot 2026-02-04 201106" src="https://github.com/user-attachments/assets/b2dde071-d42c-4573-9aed-dce3d1c0b428" />

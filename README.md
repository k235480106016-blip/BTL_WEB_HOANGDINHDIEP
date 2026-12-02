# BÀI TẬP LỚN - LẬP TRÌNH WEB 

| Thông tin | Nội dung |
|---|---|
| **Họ và tên** | `<HOÀNG ĐÌNH ĐIỆP>` |
| **Mã sinh viên** | `<K235480106016>` |
| **Lớp** | `<K59 KTP.K01>` |
| **Học phần** | Lập trình Web |
| **Website Bài tập 1** | [https://bt1.`<tenmien>`](https://bt1.hoangdinhdiep.id.vn/) |
| **Website Bài tập 2** | [https://bt2.`<tenmien>`](https://bt2.hoangdinhdiep.id.vn/) |
| **API** | [https://bt2.`<tenmien>`/api/tacke](https://bt2.hoangdinhdiep.id.vn/api/tacke) |

---

# BÀI TẬP 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền (Multi-domain Hosting)

## 1.1. Thiết lập môi trường hệ điều hành Linux (WSL)

Em chọn **WSL 2 (Ubuntu)** làm môi trường Linux. Mở Ubuntu, bật systemd để Docker chạy được như một dịch vụ:

```bash
echo -e "[boot]\nsystemd=true" | sudo tee /etc/wsl.conf
cat /etc/wsl.conf
```

Mở PowerShell, khởi động lại WSL:

```powershell
wsl --shutdown
```

Mở lại Ubuntu để cấu hình có hiệu lực.

<img width="1280" height="656" alt="image" src="https://github.com/user-attachments/assets/9fd60ca6-faa2-470b-a78c-f364ce1778a9" />



## 1.2. Cài đặt Docker và Docker Compose

```bash
sudo apt update && sudo apt install -y curl
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
```

Đóng và mở lại Ubuntu, rồi kiểm tra:

```bash
docker --version
docker compose version
docker run hello-world
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bb14e790-ac49-42d7-b144-e7922904f83d" />


## 1.3. Tạo Cloudflare Tunnel với tên miền thật

1. Vào Cloudflare → **Zero Trust → Networks → Tunnels → Create a tunnel** → chọn **Cloudflared**, đặt tên `btl-web-hoangdinhdiep`.
2. Chọn môi trường **Docker**, sao chép token.
3. Lưu token vào file `.env`:

```bash
echo "TUNNEL_TOKEN=<token>" > .env
echo "MYSQL_ROOT_PASSWORD=<matkhau>" >> .env
printf ".env\nnodered/data/node_modules\n" > .gitignore
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/826beee8-d496-4ba5-a279-1c33341513e4" />


## 1.4. Triển khai hệ thống dịch vụ bằng `docker-compose.yml`

```yaml
services:
  nginx:
    image: nginx:alpine
    container_name: diep_nginx
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./sites:/usr/share/nginx/sites:ro
    depends_on:
      - nodered
    restart: unless-stopped

  nodered:
    image: nodered/node-red:latest
    container_name: diep_nodered
    volumes:
      - ./nodered/data:/data
    environment:
      - TZ=Asia/Ho_Chi_Minh
    ports:
      - "1880:1880"
    restart: unless-stopped

  mariadb:
    image: mariadb:11
    container_name: diep_mariadb
    environment:
      - MARIADB_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
    volumes:
      - mariadb_data:/var/lib/mysql
    restart: unless-stopped

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: diep_phpmyadmin
    environment:
      - PMA_HOST=mariadb
    ports:
      - "8080:80"
    depends_on:
      - mariadb
    restart: unless-stopped

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: diep_cloudflared
    command: tunnel --no-autoupdate run --token ${TUNNEL_TOKEN}
    depends_on:
      - nginx
    restart: unless-stopped

volumes:
  mariadb_data:
```

Khởi chạy và kiểm tra:

```bash
docker compose up -d
docker compose ps
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b0f505c5-2ca4-4fa3-989d-33785f81769d" />


Kiểm tra Node-RED (`http://localhost:1880`) và phpMyAdmin (`http://localhost:8080`):

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d2032525-7e4a-45d3-9060-4f2ff991ac7f" />


<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/db1abde6-a7ca-455b-b999-daf280d004b2" />

## 1.5. Cấu hình Nginx (Virtual Host) chạy 02 website cho 02 tên miền

File `nginx/conf.d/default.conf`:

```nginx
# Website 1 - Bài tập 1
server {
    listen 80;
    server_name bt1.hoangdinhdiep.id.vn;
    root /usr/share/nginx/sites/site1;
    index index.html;
}

# Website 2 - Bài tập 2
server {
    listen 80;
    server_name .hoangdinhdiep.id.vn;
    root /usr/share/nginx/sites/site2;
    index index.html;

    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Nginx dựa vào tiêu đề `Host` (tên miền người dùng truy cập) để chọn đúng khối `server`, nhờ đó một máy chủ phục vụ được nhiều website. Kiểm tra và nạp lại cấu hình:

```bash
docker exec diep_nginx nginx -t
docker exec diep_nginx nginx -s reload
```

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/7a7cd98f-03c1-4332-86b8-9b90713d09d3" />


## 1.6. Website 1 (hiển thị thông tin cá nhân)

File `HOÀNG ĐÌNH ĐIỆP, K235480106016, K59 KTP.K01`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Bài tập 1 - Điệp</title>
  <style>
    body{font-family:Arial,sans-serif;background:#f0f4f8;display:flex;justify-content:center;padding:40px}
    .card{background:#fff;padding:30px 40px;border-radius:12px;box-shadow:0 2px 10px #0002;max-width:560px}
    h1{color:#1565c0} td{padding:6px 14px}
  </style>
</head>
<body>
  <div class="card">
    <h1>BÀI TẬP LỚN - BÀI TẬP 1</h1>
    <p>Multi-domain Hosting với Nginx + Docker + Cloudflare Tunnel</p>
    <table>
      <tr><td>Họ và tên:</td><td><b>&lt;Họ tên đầy đủ&gt;</b></td></tr>
      <tr><td>Mã sinh viên:</td><td><b>&lt;MSV&gt;</b></td></tr>
      <tr><td>Lớp:</td><td><b>&lt;Lớp&gt;</b></td></tr>
      <tr><td>Học phần:</td><td><b>Lập trình Web</b></td></tr>
    </table>
  </div>
</body>
</html>
```

## 1.7. Cấu hình Public Hostname trên Cloudflare

Trong tunnel `btl-web-hoangdinhdiep` → **Public Hostname**, thêm 2 dòng:

| Subdomain | Domain | Type | URL |
|---|---|---|---|
| `bt1` | `hoangdinhdiep.id.vn` | HTTP | `nginx:80` |
| `bt2` | `hoangdinhdiep.id.vn` | HTTP | `nginx:80` |

URL phải là `nginx:80` (tên dịch vụ Docker), không phải `localhost`.

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/2b957bd8-60c8-4a14-a454-06af42d74780" />


## 1.8. Kết quả vận hành thực tế qua tên miền thật

Truy cập [[https://bt1.`<tenmien>](https://bt1.hoangdinhdiep.id.vn/)`](https://bt1.hoangdinhdiep.id.vn/):

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/569a5d7d-122c-4ec8-9b94-b18df7e39df4" />


## 1.9. Tổng kết và bài học kinh nghiệm (Bài tập 1)

**Kết quả:** dựng thành công Linux trên WSL, cài Docker và Docker Compose, chạy đồng thời 5 dịch vụ (`nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`), cấu hình Nginx chạy 2 website theo 2 tên miền phụ và truy cập công khai qua HTTPS bằng Cloudflare Tunnel.

**Lỗi đã gặp, cách khắc phục và kiến thức rút ra:**

| Lỗi gặp phải | Nguyên nhân | Cách khắc phục | Kiến thức rút ra |
|---|---|---|---|
| `System has not been booted with systemd` | Chưa bật systemd hoặc chưa khởi động lại WSL | Thêm `systemd=true` vào `/etc/wsl.conf`, chạy `wsl --shutdown` | Cấu hình WSL chỉ có hiệu lực sau khi tắt hẳn WSL |
| `permission denied ... docker.sock` | User chưa thuộc nhóm `docker` | `sudo usermod -aG docker $USER` rồi mở lại terminal | Quyền nhóm chỉ áp dụng cho phiên đăng nhập mới |
| Node-RED báo `EACCES` khi ghi `/data` | Thư mục không thuộc UID 1000 | `sudo chown -R 1000:1000 nodered/data` | Quyền thư mục gắn vào container phải khớp user trong container |
| Cloudflare báo 502 Bad Gateway | Khai báo service là `localhost:80` | Sửa thành `nginx:80` | Mỗi container có `localhost` riêng, phải gọi bằng tên dịch vụ |
| Sửa cấu hình Nginx nhưng web không đổi | Quên reload | `docker exec diep_nginx nginx -s reload` | Luôn chạy `nginx -t` trước khi reload |

---

# BÀI TẬP 2: Xây dựng và tích hợp dịch vụ API (kế thừa hạ tầng Bài tập 1)

## 2.1. Phát triển Backend API bằng Node-RED

Dùng 3 node: `http in` → `function` → `http response`.

- **Endpoint:** `GET https://bt2.<tenmien>/api/tacke`
- **Thuật toán em thiết kế:** (1) lọc danh sách sinh viên theo tham số `min` (money lớn hơn hoặc bằng `min`), (2) sắp xếp giảm dần theo `money`, (3) tính tổng tiền `tong`.

Mã trong node `function`:

```javascript
let dssv = [
  {name: 'Điệp',  money: 500},
  {name: 'Cốp',   money: 123},
  {name: 'David', money: 456},
  {name: 'Lan',   money: 789}
];
const min = Number(msg.req.query.min) || 0;
dssv = dssv.filter(s => s.money >= min).sort((a, b) => b.money - a.money);
const tong = dssv.reduce((t, s) => t + s.money, 0);
msg.payload = { ok: 1, msg: 'thành công', tong: tong, dssv: dssv };
return msg;
```

Node `http response`: status `200`, header `Content-Type: application/json; charset=utf-8`.

Cách nhập nhanh flow: menu ☰ → **Import** → dán JSON sau → **Deploy**:

```json
[
 {"id":"f1","type":"tab","label":"BTL_API_Diep","disabled":false,"info":""},
 {"id":"a1","type":"http in","z":"f1","name":"","url":"/api/tacke","method":"get","upload":false,"swaggerDoc":"","x":150,"y":100,"wires":[["a2"]]},
 {"id":"a2","type":"function","z":"f1","name":"Xu ly du lieu","func":"let dssv = [\n  {name: 'Điệp', money: 500},\n  {name: 'Cốp', money: 123},\n  {name: 'David', money: 456},\n  {name: 'Lan', money: 789}\n];\nconst min = Number(msg.req.query.min) || 0;\ndssv = dssv.filter(s => s.money >= min).sort((a, b) => b.money - a.money);\nconst tong = dssv.reduce((t, s) => t + s.money, 0);\nmsg.payload = { ok: 1, msg: 'thành công', tong: tong, dssv: dssv };\nreturn msg;","outputs":1,"timeout":0,"noerr":0,"initialize":"","finalize":"","libs":[],"x":340,"y":100,"wires":[["a3"]]},
 {"id":"a3","type":"http response","z":"f1","name":"","statusCode":"200","headers":{"Content-Type":"application/json; charset=utf-8"},"x":540,"y":100,"wires":[]}
]
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/13421bef-1302-42ed-a668-2e10d3051a98" />


Định dạng JSON phản hồi (giữ đúng mẫu `ok`, `msg`, `dssv`, thêm `tong`):

```json
{
  "ok": 1,
  "msg": "thành công",
  "tong": 1868,
  "dssv": [
    {"name": "Lan", "money": 789},
    {"name": "Điệp", "money": 500},
    {"name": "David", "money": 456},
    {"name": "Cốp", "money": 123}
  ]
}
```

Kiểm thử cục bộ:

```bash
curl http://localhost:1880/api/tacke
curl "http://localhost:1880/api/tacke?min=400"
```

<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/d1056ee8-ac3c-40a3-be21-110b9b13a30d" />


## 2.2. Định tuyến API qua Reverse Proxy (Nginx)

Nếu trang web ở `https://bt2.<tenmien>` gọi thẳng `http://localhost:1880`, trình duyệt sẽ báo **CORS** (khác nguồn gốc) và **Mixed Content** (trang HTTPS gọi HTTP). Giải pháp: web chỉ gọi đường dẫn tương đối `/api/...` trên cùng tên miền HTTPS, Nginx chuyển tiếp yêu cầu vào Node-RED trong mạng Docker:

```
Trình duyệt ──HTTPS──► bt2.<hoangdinhdiep.id.vn>/api/tacke ──► Nginx ──► nodered:1880/api/tacke
```

Đoạn cấu hình trong `default.conf`:

```nginx
location /api/ {
    proxy_pass http://nodered:1880/api/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

```bash
docker exec diep_nginx nginx -t && docker exec diep_nginx nginx -s reload
curl https://bt2.<hoangdinhdiep.id.vn>/api/tacke
```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/daf2516d-dc6c-47f1-ad4b-31bce1180b82" />


## 2.3. Tích hợp Frontend (JavaScript fetch)

File `HOÀNG ĐÌNH ĐIỆP, K235480106016, K59 KTP.K01`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Bài tập 2 - Điệp</title>
  <style>
    body{font-family:Arial,sans-serif;background:#f0f4f8;padding:40px}
    .card{background:#fff;padding:30px 40px;border-radius:12px;box-shadow:0 2px 10px #0002;max-width:700px;margin:auto}
    h1{color:#1565c0}
    table{border-collapse:collapse;width:100%;margin-top:16px}
    th,td{border:1px solid #ccc;padding:8px 12px;text-align:left}
    th{background:#1565c0;color:#fff}
    button{padding:8px 18px;background:#1565c0;color:#fff;border:0;border-radius:6px;cursor:pointer}
  </style>
</head>
<body>
<div class="card">
  <h1>BÀI TẬP LỚN - BÀI TẬP 2: REST API với Node-RED</h1>
  <p>Họ và tên: <b>&lt;Họ tên&gt;</b> | MSV: <b>&lt;MSV&gt;</b> | Lớp: <b>&lt;Lớp&gt;</b> | Học phần: <b>Lập trình Web</b></p>

  <label>Lọc số tiền tối thiểu: <input id="min" type="number" value="0"></label>
  <button onclick="loadData()">Gọi API</button>
  <p id="status"></p>
  <table>
    <thead><tr><th>#</th><th>Tên</th><th>Số tiền</th></tr></thead>
    <tbody id="tbody"></tbody>
  </table>
  <p id="sum"></p>
</div>

<script>
async function loadData() {
  const min = document.getElementById('min').value || 0;
  const status = document.getElementById('status');
  try {
    const res = await fetch('/api/tacke?min=' + encodeURIComponent(min));
    const data = await res.json();
    status.textContent = 'ok = ' + data.ok + ' | msg = ' + data.msg;
    const tb = document.getElementById('tbody');
    tb.innerHTML = '';
    data.dssv.forEach((sv, i) => {
      tb.innerHTML += `<tr><td>${i + 1}</td><td>${sv.name}</td><td>${sv.money.toLocaleString('vi-VN')}</td></tr>`;
    });
    document.getElementById('sum').textContent = 'Tổng tiền: ' + data.tong.toLocaleString('vi-VN');
  } catch (e) {
    status.textContent = 'Lỗi gọi API: ' + e;
  }
}
loadData();
</script>
</body>
</html>
```

Giải thích: `fetch('/api/tacke?...')` dùng đường dẫn tương đối nên cùng tên miền và HTTPS với trang; `res.json()` chuyển phản hồi thành đối tượng JavaScript; `forEach` thêm từng dòng vào bảng; `try...catch` hiển thị lỗi khi API không phản hồi.

## 2.4. Kết quả vận hành thực tế qua tên miền thật

Truy cập [https://bt2.`<tenmien>`](https://bt2.hoangdinhdiep.id.vn/):

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2da75e54-ca96-4f7f-83af-8dc92cfd3e64" />


Tab Network trong DevTools (F12) cho thấy yêu cầu `tacke` trả về mã 200:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/db9bc9a4-3c03-4633-b7ba-4acdf1c471a3" />


## 2.5. Tổng kết và bài học kinh nghiệm (Bài tập 2)

**Kết quả:** xây dựng thành công RESTful API bằng Node-RED (`http in`, `function`, `http response`), cấu hình Nginx reverse proxy bằng `location` + `proxy_pass`, frontend dùng `fetch` gọi API và hiển thị dữ liệu dạng bảng qua tên miền thật, không còn lỗi CORS và Mixed Content.

**Lỗi đã gặp, cách khắc phục và kiến thức rút ra:**

| Lỗi gặp phải | Nguyên nhân | Cách khắc phục | Kiến thức rút ra |
|---|---|---|---|
| `Cannot GET /api/tacke` | Chưa bấm Deploy hoặc sai URL/method ở node `http in` | Bấm Deploy, kiểm tra lại URL và method | Thay đổi trong Node-RED chỉ có hiệu lực sau khi Deploy |
| Lỗi CORS khi gọi API | Gọi thẳng `localhost:1880` từ tên miền khác | Dùng đường dẫn tương đối `/api/...` và proxy qua Nginx | Cùng origin thì không bị CORS |
| Mixed Content | Trang HTTPS gọi API HTTP | Gọi qua cùng tên miền HTTPS | Trình duyệt chặn HTTP trong trang HTTPS |
| 502 Bad Gateway ở `/api/` | Viết `proxy_pass http://localhost:1880` | Đổi thành `http://nodered:1880` | Trong Docker phải dùng tên dịch vụ |
| Tiếng Việt bị lỗi font | Thiếu charset | Thêm `charset=utf-8` ở header và `<meta charset="UTF-8">` | Thống nhất UTF-8 từ server đến trình duyệt |
| Tham số `min` so sánh sai | Query string luôn là chuỗi | Ép kiểu bằng `Number(...)` | Dữ liệu từ query string luôn là `string` |

---


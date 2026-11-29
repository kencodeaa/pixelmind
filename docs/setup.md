# Hướng dẫn cài đặt môi trường phát triển

Tài liệu này mô tả cách dựng môi trường phát triển PIXELMIND trên **Windows 11** (máy chính) và **macOS** (máy thử nghiệm). Các bước đã được kiểm chứng ngày 28/11/2026 trên Windows 11 Pro và macOS 11.7.10 (Big Sur, chip Intel).

## 1. Phiên bản đã kiểm chứng

| Thành phần | Phiên bản | Ghi chú |
|---|---|---|
| Python | 3.13.17 | Cùng bản trên cả hai máy |
| Flask | 3.1.3 | `backend/requirements.txt` |
| pytest | 9.2.0 | `backend/requirements-dev.txt` |
| ruff | 0.17.6 | `backend/requirements-dev.txt` |
| Git | 2.56 (Windows), 2.30 (macOS) | Cả hai đều dùng được |
| Visual Studio Code | 1.146 | Chỉ cần trên máy phát triển chính |
| Safari | 16.6.1 | Trình duyệt cũ dùng để thử giao diện trên Mac |

**Vì sao Python 3.13 mà không phải 3.12:** các bản 3.12 sau 3.12.10 chỉ phát hành mã nguồn, không có trình cài đặt cho Windows, nên không nhận được bản vá bảo mật. Python 3.13 vẫn có trình cài đặt cho Windows và macOS 10.13 trở lên.

## 2. Windows 11

### 2.1 Mở PowerShell

Nhấn phím Windows, gõ `PowerShell`, chọn **Windows PowerShell** (không cần "Run as administrator"). Tài liệu này dùng PowerShell 5.1 đi kèm Windows, nên không dùng cú pháp chỉ có ở PowerShell 7 (ví dụ `&&`).

Nếu cửa sổ mở ở `C:\WINDOWS\system32`, hãy chuyển về thư mục cá nhân trước khi làm việc:

```powershell
Set-Location $HOME
```

### 2.2 Kiểm tra máy

```powershell
$PSVersionTable.PSVersion.ToString()
py --list
git --version
code --version
winget --version
```

Lệnh nào báo "không nhận ra" thì thành phần đó chưa cài.

### 2.3 Cài Python 3.13

```powershell
winget install --id Python.Python.3.13 --exact --source winget --accept-package-agreements --accept-source-agreements
```

**Quan trọng:** sau khi cài, hãy **đóng toàn bộ cửa sổ PowerShell và VS Code đang mở rồi mở lại**. Cửa sổ mở trước khi cài sẽ không nhận được đường dẫn Python mới. Với VS Code, chọn File, Exit, rồi mở lại từ một cửa sổ PowerShell mới. Kiểm tra:

```powershell
py -3.13 --version
python --version
```

### 2.4 Cấu hình danh tính Git

Repository công khai nên tên và email trong commit ai cũng đọc được. Hãy dùng địa chỉ email *noreply* của GitHub thay cho email thật:

1. Trên github.com: Settings, Emails, tick **Keep my email addresses private** và **Block command line pushes that expose my email**.
2. Chép địa chỉ có dạng `12345678+tendangnhap@users.noreply.github.com` (không có dấu chấm ở cuối).

```powershell
git config --global user.name "TenCuaBan"
git config --global user.email "12345678+tendangnhap@users.noreply.github.com"
git config --global init.defaultBranch main
```

### 2.5 Lấy mã nguồn và tạo môi trường ảo

Đặt dự án **ngoài** các thư mục Documents, Desktop và Downloads, vì OneDrive thường đồng bộ những thư mục đó và có thể gây lỗi.

```powershell
New-Item -ItemType Directory -Path "$HOME\Projects" -Force | Out-Null
Set-Location "$HOME\Projects"
git clone https://github.com/kencodeaa/pixelmind.git
Set-Location pixelmind
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend/requirements-dev.txt
```

Chỉ định `py -3.13` để dự án luôn dùng đúng 3.13, kể cả khi máy có nhiều bản Python khác.

### 2.6 Kiểm tra

```powershell
python --version
python -m pip check
python -m pytest --version
python -m ruff --version
```

Kết quả đúng: `Python 3.13.17`, `No broken requirements found.`, `pytest 9.2.0`, `ruff 0.17.6`.

## 3. macOS

Phần này áp dụng cho Mac Intel chạy macOS 10.13 trở lên.

### 3.1 Mở Terminal

Nhấn Cmd + Space, gõ `Terminal`, nhấn Enter.

### 3.2 Command Line Tools

```zsh
xcode-select -p
```

Nếu báo lỗi, chạy `xcode-select --install` (dung lượng tải khá lớn).

### 3.3 Cài Python 3.13

Tải bản macOS installer của Python 3.13.x từ trang python.org/downloads (yêu cầu macOS 10.13 trở lên) rồi cài như ứng dụng thông thường. Kiểm tra:

```zsh
python3.13 --version
```

### 3.4 Lấy mã nguồn và tạo môi trường ảo

```zsh
mkdir -p ~/Projects
cd ~/Projects
git clone https://github.com/kencodeaa/pixelmind.git
cd pixelmind
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements-dev.txt
python -m pip check
python -m pytest --version
python -m ruff --version
```

### 3.5 Lưu ý riêng cho máy Mac

- Mac này dung lượng trống thấp (khoảng 5 GB), không nên cài thêm công cụ nặng như Docker.
- Mac dùng làm **máy thử nghiệm**: chỉ `git pull`, chạy kiểm thử và trình diễn. Không commit hay push từ Mac vì máy chưa cấu hình danh tính Git và đăng nhập GitHub.

## 4. Quy trình đồng bộ hằng ngày

- Windows: sửa code, `git add` đúng từng file, `git commit`, `git push`.
- Mac: `cd ~/Projects/pixelmind`, `git pull`, `source .venv/bin/activate`. Nếu `backend/requirements-dev.txt` có thay đổi thì chạy lại `python -m pip install -r backend/requirements-dev.txt`.

## 5. Quy tắc bảo mật Git (bắt buộc)

- Repository này **công khai**: mọi thứ đã commit đều có thể bị người khác đọc, và rất khó xóa khỏi lịch sử.
- Tệp `.env` thật **không bao giờ** được commit. Chỉ commit `.env.example` (chỉ chứa tên biến và giá trị mẫu). Tệp `.gitignore` đã chặn `.env` và `.env.*`.
- Không đưa `service_role`, `secret key` hoặc bất kỳ khóa bí mật nào vào frontend hay repository.
- Không dùng `git add .`. Hãy `git add` đúng từng tệp, rồi xem `git status` và `git diff --cached --stat` trước khi commit.
- Dùng email noreply của GitHub (mục 2.4), không dùng email thật.
- Không dùng `git push --force`.

## 6. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|
| `py` hoặc `python` không nhận ra ngay sau khi cài | Cửa sổ PowerShell hoặc VS Code mở trước khi cài, chưa nhận đường dẫn mới | Đóng hết, mở lại (VS Code: File, Exit). |
| `python --version` báo "Python was not found; run without arguments to install from the Microsoft Store" | Lối tắt Microsoft Store che lệnh `python` | Dùng `py -3.13`, hoặc tắt "App execution aliases" trong Settings, Apps, Advanced app settings. |
| Không chạy được `Activate.ps1` ("running scripts is disabled") | Execution Policy mặc định của Windows | `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` |
| Dòng nhắc chuyển thành `>>` và không chạy lệnh | Dán khối nhiều dòng chưa đóng được (thiếu dòng đóng `'@`) | Nhấn Ctrl + C, rồi dán lại từng lệnh một. |
| `Unexpected token` kèm ký tự trống | Ký tự điều khiển lạ dính vào lệnh khi dán | Xóa dòng đó và dán lại. |
| `git push` báo 403 `denied to <tài khoản khác>` | Windows lưu đăng nhập GitHub của tài khoản khác | Control Panel, Credential Manager, Windows Credentials, xóa mục `git:https://github.com`, rồi push lại và đăng nhập đúng tài khoản. |
| `Author identity unknown` khi commit | Chưa cấu hình `user.name` và `user.email` | Làm lại mục 2.4. |
| Commit không gắn với tài khoản GitHub | Email cấu hình sai (ví dụ thừa dấu chấm ở cuối) | Sửa `user.email` **trước** khi commit. |
| Terminal mở ở `C:\WINDOWS\system32` | Cài đặt mặc định của cửa sổ | `Set-Location $HOME`, hoặc dùng terminal tích hợp của VS Code. |
| pip báo có bản mới (`[notice]`) | Chỉ là thông báo | Không phải lỗi. Chưa nâng cấp nếu dự án chưa yêu cầu. |
| `ruff` hoặc gói khác lỗi trên Mac | Gói biên dịch sẵn theo hệ điều hành | Gửi nguyên văn thông báo lỗi để xử lý, không tự cài gói khác thay thế. |
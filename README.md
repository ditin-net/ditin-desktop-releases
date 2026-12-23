# Ditin cho máy tính

[English](README.en.md) · [Trang giới thiệu](https://ditin.net/tai-ung-dung) · [Hướng dẫn](https://ditin.net/huong-dan)

App miễn phí cho Windows và Linux để gắn proxy riêng cho từng hồ sơ Chrome, từng cửa sổ giả lập LDPlayer, BlueStacks, từng ứng dụng, hoặc cho cả máy. Dùng được với proxy HTTP, SOCKS5 bạn đã có, kể cả mua ở nơi khác.

**[Tải cho Windows](https://github.com/ditin-net/ditin-desktop-releases/releases/latest/download/Ditin-Setup.exe)** · [Linux (.deb)](https://github.com/ditin-net/ditin-desktop-releases/releases/latest/download/Ditin.deb) · [Linux (AppImage)](https://github.com/ditin-net/ditin-desktop-releases/releases/latest/download/Ditin.AppImage)

![Màn Ứng dụng & giả lập của app Ditin: 2 cửa sổ LDPlayer, mỗi cửa sổ đi qua 1 proxy](anh/gia-lap.webp)

*Ảnh chụp từ app, dùng dữ liệu mẫu.*

## App làm được gì

### Mỗi cửa sổ giả lập một proxy

App tự nhận từng cửa sổ giả lập đang chạy trên Windows, kể cả 2 cửa sổ của cùng một phần mềm, rồi cho mỗi cửa sổ đi qua một proxy. Bạn chỉ thao tác trong app Ditin, máy ảo giữ nguyên: không cần root, ADB hay cài thêm app vào trong đó. LDPlayer và BlueStacks chạy ổn; MEmu, Nox và MuMu đang thử nghiệm.

[Cách gắn proxy cho giả lập](https://ditin.net/huong-dan/gia-lap)

### Mỗi hồ sơ Chrome một proxy

![Màn Hồ sơ Chrome của app Ditin: mỗi hồ sơ có proxy, IP và hạn dùng riêng](anh/ho-so-chrome.webp)

Tạo hồ sơ Chrome cho từng tài khoản và gắn cho mỗi hồ sơ một proxy. Mỗi hồ sơ giữ cookie và lần đăng nhập của nó. Hai hồ sơ ra cùng một IP thì app báo để bạn đổi.

[Cách tạo hồ sơ Chrome](https://ditin.net/huong-dan/ho-so-chrome)

### Cổng cố định cho công cụ không nhập được mật khẩu proxy

![Màn Cổng cố định của app Ditin: 1 cổng 127.0.0.1 đi 1 proxy, 1 cổng đi nhóm xoay 3 proxy](anh/cong-co-dinh.webp)

Công cụ chỉ có ô địa chỉ và cổng? Điền `127.0.0.1` và cổng app cấp. Đổi IP hay đổi proxy thì địa chỉ vẫn giữ nguyên.

[Cách dùng cổng cố định](https://ditin.net/huong-dan/cong-co-dinh)

### Cả máy đi một proxy

![Màn Cả máy của app Ditin: chọn proxy, bật chặn mạng khi proxy lỗi](anh/ca-may.webp)

Bật một công tắc là mọi ứng dụng trên máy đi qua proxy đã chọn. Hồ sơ Chrome và ứng dụng đã gắn proxy riêng vẫn dùng proxy của chúng.

[Cách bật proxy cho cả máy](https://ditin.net/huong-dan/ca-may)

### Proxy lỗi thì chặn mạng

Proxy lỗi hay hết hạn thì hồ sơ, cửa sổ giả lập hoặc ứng dụng đang gắn nó bị chặn mạng tới khi bạn đổi proxy, thay vì đi ra bằng IP thật của máy.

## Chọn file nào

| Máy của bạn | File | Tính năng |
|---|---|---|
| Windows 10, 11 (64-bit) | `Ditin-Setup.exe` | Đủ |
| Ubuntu 22.04, 24.04, Debian 12 (64-bit) | `Ditin.deb` | Đủ, trừ giả lập (chỉ có trên Windows) |
| Linux khác (64-bit) | `Ditin.AppImage` | Hồ sơ Chrome và Cổng cố định |

Trên Ubuntu 24.04, muốn đăng nhập tài khoản Ditin thì dùng bản `.deb`. Chưa có bản cho macOS và điện thoại.

Ở mỗi bản phát hành còn có file ghi số phiên bản, file `.sig` và `latest.json`: đó là phần app dùng để tự cập nhật, bạn không cần tải.

## Cài đặt

**Windows:** mở `Ditin-Setup.exe`. App chưa có chữ ký số của nhà phát hành nên Windows có thể hiện "Windows protected your PC" ở lần mở đầu: bấm **More info**, rồi **Run anyway**. Các bước có thêm ở [trang tải](https://ditin.net/tai-ung-dung#mo-lan-dau).

**Ubuntu, Debian:**

```bash
sudo apt install ./Ditin.deb
```

**AppImage:** cần gói `libfuse2t64` (Ubuntu 24.04) hoặc `libfuse2` (Ubuntu 22.04, Debian 12).

```bash
chmod +x Ditin.AppImage
./Ditin.AppImage
```

## Kiểm tra file tải về

Mỗi bản có file [`SHA256SUMS.txt`](https://github.com/ditin-net/ditin-desktop-releases/releases/latest/download/SHA256SUMS.txt). Tính mã của file bạn vừa tải rồi tìm mã đó trong danh sách; có dòng trùng là file đúng bản Ditin phát hành.

```powershell
# Windows, trong PowerShell
Get-FileHash .\Ditin-Setup.exe -Algorithm SHA256
```

```bash
# Linux
sha256sum Ditin.deb Ditin.AppImage
```

## Hỏi đáp

**App có mất phí không?** Không. Ditin sống nhờ bán proxy nên app có vài gợi ý mua, tắt được ở Cài đặt.

**Dùng proxy mua ở nơi khác được không?** Được, và không cần tài khoản Ditin. Với proxy mua ở nơi khác, app giới hạn số ứng dụng gắn cùng lúc; có proxy Ditin thì không giới hạn.

**App cập nhật thế nào?** App tự kiểm tra bản mới, tải về, kiểm chữ ký của Ditin rồi nhắc bạn khởi động lại.

Cần giúp thì mở mục **Hỗ trợ** trong app hoặc vào [ditin.net](https://ditin.net).

## Mã nguồn

Kho này chỉ chứa file cài, mã nguồn app không nằm ở đây. Lõi mạng đi kèm bộ cài là bản sửa của [sing-box](https://github.com/SagerNet/sing-box); mã nguồn phần đó ở [ditin-net/ditin-router](https://github.com/ditin-net/ditin-router), giấy phép GPL-3.0-or-later.

LDPlayer, BlueStacks, MEmu, Nox, MuMu, Google Chrome là tên của các hãng tương ứng. Ditin không thuộc các hãng này.

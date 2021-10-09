Windows 10 không làm được, Arch thì có.
- Cài đặt ``cups`` để có quản lý máy in.
- Khởi động ``CUPS Service``:
```bash
systemctl enable cups.service
systemctl start cups.service
```
- Thêm user vào group ``lp``:
```bash
sudo lpadmin -p LBP1210 -m CNCUPSLBP1210CAPTK.ppd -v ccp://localhost:59687 -E
```
- Cài đặt ``capt-src`` qua ``yay`` để có driver.
- Nhét máy in vào hệ thống:
```bash
sudo lpadmin -p LBP1210 -m CNCUPSLBP1210CAPTK.ppd -v ccp://localhost:59687 -E
sudo ccpdadmin -p LBP1210 -o /dev/usb/lp0
```
- Khởi động ``CCPD Service``:
```bash
systemctl enable ccpd
systemctl start ccpd
```
Đến đây thì có vẻ mọi thứ đã OK. Nhưng có 1 vấn đề nhỏ: Rút ra cắm vào thì mình sẽ phải làm lại từ đầu.
Để xử lý vấn đề này thì tạo 1 ``udev rule``. Bây giờ bật máy in. Trong folder ``/dev/usb`` sẽ xuất hiện 1 thư mục có đầu là ``lp``.
Máy mình thì là ``lp0``.
- Kiểm tra nào:
```bash
udevadm info -a -p $(udevadm info -q path -n /dev/usb/lp0) | grep ATTRS{serial}==
```
Lúc đó sẽ có 2 dòng xuất hiện. Copy Serial ở dòng đầu tiên nha. Của mình là ``00000000``.
- Chỉnh sửa file ``/etc/udev/rules.d/99-printer.rules`` và thêm dòng này:
```
SUBSYSTEMS=="usb", ATTRS{serial}=="00000000", SYMLINK+="canonLBP"
```
- Khởi động lại ``udev service``:
```bash
sudo systemctl restart systemd-udevd.service
```
- Giờ thì tắt máy in, bât lại và kiểm tra ``udev rule``:
```bash
ls -al /dev/canonLBP
```
- Và cuối dùng thì, update ``CCPD``:
```bash
sudo ccpdadmin -p LBP1210 -o /dev/canonLBP
```
Xong rồi đó!
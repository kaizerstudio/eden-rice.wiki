- Cài đặt ``plymouth`` qua ``yay``
- Tắt ``SDDM`` qua ``systemctl`` và bật ``lightdm``
```bash
sudo systemctl disable sddm-plymouth
sudo systemctl enable lightdm-plymouth
sudo systemctl enable lightdm -f
```
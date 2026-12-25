---
title: SysTidy – System Data Cleaner for Mac
---

# SysTidy – System Data Cleaner for Mac

SysTidy shows what is inside the grey "System Data" bar in macOS Storage settings: caches, logs, temporary files, installers, developer tools, backups and app data. Each part comes with its size, a label and what happens if you delete it, so you decide what to remove. From version 1.2 it also finds duplicate files and uninstalls apps with their leftovers.

![SysTidy](screenshots/02-systemdata.png)

**[Download on the Mac App Store](https://apps.apple.com/app/id6835868083)** · [systidy.com](https://systidy.com) · [How-to guide](https://systidy.com/guide/)

## Support

Questions, bug reports or feature ideas: **support@systidy.com**

Please include your macOS version and, for bugs, what you were doing when it happened.

You can also send feedback from inside the app: Help › Send feedback / report a bug. It opens a message in your own Mail app; SysTidy itself sends nothing.

## Frequently asked questions

**Why does SysTidy ask me to choose my Home folder?**
Apps from the Mac App Store run in a sandbox. Choosing your Home folder once lets SysTidy measure caches, logs and app data inside `~/Library`. The permission is remembered; you can revoke it by deleting the app and its container in `~/Library/Containers`.

**Why can't SysTidy see Mail, Messages or the Trash?**
macOS protects those folders. You can grant SysTidy Full Disk Access in System Settings › Privacy & Security › Full Disk Access. It is optional, and SysTidy explains the risks before you do it.

**Does SysTidy delete anything on its own?**
No. Nothing is removed until you select items and confirm. From version 1.2 the Trash is the main choice, and deleting permanently is a separate button.

**Can I undo a cleanup?**
From version 1.2, yes, if you moved the items to the Trash. Click Restore in the bar that appears after cleaning, or Restore last cleanup in Overview. It works while SysTidy is still open and the Trash hasn't been emptied. After that, look in the Trash yourself.

**I cleaned, but my disk has no more free space. Why?**
Files in the Trash still take up space until you empty it. Local Time Machine snapshots can also keep deleted files for about a day.

**Does the duplicate search in version 1.2 read my files?**
Yes, that is how it knows two files are identical. It compares files of 1 MB and larger in your Home folder, on your Mac. Nothing is stored or sent. It skips files that are still in iCloud, and at least one copy always stays.

**Why can't SysTidy uninstall some apps?**
Version 1.2 can uninstall apps, but macOS doesn't allow it for some, including those from the App Store. SysTidy shows the app in Finder, you move it to the Trash, then SysTidy cleans up the files it left behind.

**Why do some items show a command instead of a Delete button?**
Some parts of System Data, such as local Time Machine snapshots or the Spotlight index, can only be changed by macOS tools. SysTidy copies the right command so you can review it and run it in Terminal yourself.

**What is SysTidy Pro?**
Scanning, explanations, labels and folder analysis are free, and so is duplicate search from version 1.2. The free version cleans up to 5 GB in total (version 1.0 had no limit). SysTidy Pro is a one-time purchase (not a subscription) that adds unlimited cleaning, cleaning of everything suggested (Quick clean from version 1.2), Pick for me in Duplicates (from version 1.2), scan history showing exactly what grew, alerts when System Data grows, and cleanup of node_modules, virtual environments and build folders in projects you haven't touched. It supports Family Sharing.

**How do I restore my purchase?**
Open Settings › SysTidy Pro › Restore purchase, signed in with the same Apple ID.

**How do I update SysTidy?**
Updates come through the Mac App Store. From version 1.2, choose Check for Updates in the SysTidy menu to open the updates page.

**Does SysTidy collect my data?**
No. See the [Privacy Policy](privacy.html).

---

# Hỗ trợ (Tiếng Việt)

SysTidy cho bạn thấy phần "System Data" màu xám trong Cài đặt › Dung lượng gồm những gì: cache, log, tệp tạm, bộ cài, công cụ lập trình, sao lưu và dữ liệu ứng dụng, kèm dung lượng, nhãn và chuyện gì xảy ra nếu xóa. Từ bản 1.2, app còn tìm tệp trùng và gỡ ứng dụng kèm phần còn sót.

Góp ý, báo lỗi hoặc đề xuất tính năng: **support@systidy.com**

Bạn cũng có thể gửi góp ý ngay trong app qua menu Trợ giúp. Thư mở trong app Mail của bạn; SysTidy không tự gửi gì.

- **Chọn thư mục Home:** app App Store chạy trong sandbox, cần bạn chọn thư mục Home một lần để đo cache và log.
- **Mail, Tin nhắn, Thùng rác:** cần cấp quyền Truy cập toàn bộ ổ đĩa (không bắt buộc).
- **Không tự xóa:** SysTidy chỉ xóa khi bạn chọn và xác nhận. Từ bản 1.2, Thùng rác là lựa chọn chính, xóa vĩnh viễn là một nút riêng.
- **Khôi phục (từ bản 1.2):** bấm Khôi phục ở thanh hiện ra sau khi dọn, hoặc *Khôi phục lần dọn gần nhất* ở Tổng quan, khi SysTidy còn mở và Thùng rác chưa đổ.
- **Dọn xong mà ổ chưa trống thêm:** tệp trong Thùng rác vẫn chiếm chỗ cho tới khi bạn đổ Thùng rác.
- **Tệp trùng (từ bản 1.2):** app đọc nội dung các tệp từ 1 MB trong thư mục Home để so, ngay trên máy, không lưu và không gửi đi. Luôn giữ ít nhất một bản.
- **Có app không gỡ được (từ bản 1.2):** macOS không cho SysTidy gỡ một số app, gồm app tải từ App Store. SysTidy mở app trong Finder, bạn chuyển vào Thùng rác, rồi SysTidy dọn phần còn sót.
- **SysTidy Pro:** mua một lần (không phải thuê bao): dọn không giới hạn, dọn mọi mục được đề xuất (từ bản 1.2 là Dọn nhanh), Chọn giúp tôi ở Tệp trùng (từ bản 1.2), lịch sử quét, cảnh báo khi System Data tăng, dọn dự án lập trình. Bản miễn phí dọn tổng cộng 5 GB (bản 1.0 không giới hạn).
- **Cập nhật:** qua Mac App Store. Từ bản 1.2 có mục *Kiểm tra bản cập nhật…* ở menu SysTidy.

[Chính sách quyền riêng tư](privacy.html)

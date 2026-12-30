# Session 13 – Ex12: Soát diff refactor

## Bảng so sánh thay đổi hành vi (Trước vs Sau)

| # | Chỗ khác | Yêu cầu thử | Trước (`master` / gốc) | Sau (`refactor-diff`) | Giữ hay bỏ |
|---|---|---|---|---|---|
| 1 | `GET /api/bookings?owner=...` bỏ `b.start_time ASC` trong `ORDER BY` (`server/bookings.js#L26`) | Tạo lịch `14:00` trước, `09:00` sau cùng ngày `2030-07-01` cho `owner: "An"`, rồi gọi `GET /api/bookings?owner=An` | Trả về `["Họp sáng" (09:00), "Họp chiều" (14:00)]` | Trả về `["Họp chiều" (14:00), "Họp sáng" (09:00)]` | **Bỏ** — giữ lại `b.start_time ASC` |
| 2 | `POST /api/bookings` nhánh đặt đơn (`!repeatWeekly`) tự `.trim()` `owner` và `title`, không đồng nhất với nhánh lặp tuần (`server/bookings.js#L67`) | Tạo lịch với `"owner": " Nam "`, `"title": " Họp nhanh "`, rồi gọi `GET /api/bookings?owner=%20Nam%20` | `200 OK`, trả về 1 phần tử có `owner: " Nam "`, `title: " Họp nhanh "` | `200 OK`, trả về `[]` (do DB đã lưu `"Nam"`, `"Họp nhanh"`) | **Bỏ** — giữ nguyên dữ liệu nhận từ JSON body (muốn trim thì tách task riêng cho cả 2 nhánh) |
| 3 | `/api/bookings/:id/cancel` bỏ hỗ trợ HTTP method `POST`, chỉ còn `PATCH` (`server/bookings.js#L124`) | `POST /api/bookings/1/cancel` với body `{"scope": "single"}` | `200 OK` `{"ok": true, "id": 1, "status": "cancelled", "cancelledIds": [1]}` | `404 Not Found` `{"error": "Không tìm thấy"}`, lịch không bị hủy | **Bỏ** — giữ lại cả `PATCH` và `POST` |
| 4a | `PATCH /api/bookings/:id/cancel` thêm chặn sớm `existing.status === 'cancelled'` → mất tính idempotent (`server/bookings.js#L144`) | Gọi `PATCH /api/bookings/1/cancel` `{"scope": "single"}` 2 lần liên tiếp trên lịch tương lai | Lần 2 trả `200 OK` `{"ok": true, "id": 1, "status": "cancelled", "cancelledIds": []}` | Lần 2 trả `409 Conflict` `{"error": "Lịch này đã được hủy"}` | **Bỏ** — tách thành task riêng nếu muốn đổi rule hủy lại |
| 4b | `PATCH /api/bookings/:id/cancel` với `scope: "following"` từ một buổi đã `cancelled` trong chuỗi bị chặn sớm (`server/bookings.js#L144`) | Tạo chuỗi 3 buổi (`10, 11, 12`), hủy riêng buổi `10`, rồi gọi `PATCH /api/bookings/10/cancel` `{"scope": "following"}` | `200 OK` `{"ok": true, "id": 10, "status": "cancelled", "cancelledIds": [11, 12]}` | `409 Conflict` `{"error": "Lịch này đã được hủy"}`, buổi `11, 12` vẫn `booked` | **Bỏ** — giữ nguyên hành vi cũ |
| 4c | `PATCH /api/bookings/:id/cancel` trên lịch đã qua và đã `cancelled` trả sai câu lỗi do đổi thứ tự check (`server/bookings.js#L144`) | `PATCH /api/bookings/20/cancel` `{"scope": "single"}` với lịch đã qua giờ bắt đầu và đang `cancelled` | `409 Conflict` `{"error": "Không thể hủy lịch đã bắt đầu hoặc đã qua"}` | `409 Conflict` `{"error": "Lịch này đã được hủy"}` | **Bỏ** — giữ thứ tự check `isBookingNotStarted` trước |

## Các phần xác nhận giữ nguyên hành vi
- `PATCH /api/bookings/:id/reschedule` (`server/bookings.js#L173-L212`)
- Các route `/api/health`, `/api/rooms`, phục vụ static frontend và fallback 404 trong `server/index.js`

## Kết luận
Bản `docs/refactor.diff` không chỉ chuyển code sang `server/bookings.js` mà còn lén thay đổi 4 điểm hành vi (6 tình huống API) mà 27 test cũ không bắt được. Không nên merge diff này; cần làm lại bản refactor sạch giữ nguyên hành vi cũ và bổ sung test hồi quy cho 4 điểm trên.

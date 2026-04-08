# SPEC draft — Nhom_AI_Voice_Booking

## Track: XanhSM (AI cho vận tải / hành khách)

## Problem statement
Việc đặt xe thủ công khi đang di chuyển hoặc bận tay (mang đồ, đi bộ) tốn thời gian và thao tác (30-60 giây). Người dùng thường có các nhu cầu lặp lại như "về nhà" hoặc "đến công ty". AI có thể sử dụng giọng nói để hiểu ý định, tự động gọi dữ liệu vị trí (GPS, Database) để điền sẵn đơn đặt xe, giúp rút ngắn thời gian xuống dưới 5 giây.

## Canvas draft

| | Value | Trust | Feasibility |
|---|-------|-------|-------------|
| **Nội dung** | **User:** Người bận rộn, đang di chuyển. **Pain:** Thao tác nhập điểm đến thủ công lâu. **Value:** Đặt xe nhanh bằng 1 khẩu lệnh + 1 chạm. | **Precision ưu tiên cao:** Sai điểm đến gây tốn tiền và thời gian. Phải hiện bản đồ preview trước khi "Accept" để người dùng kiểm soát cuối cùng. | **Data tích hợp:** CRM/User Profile cho "nhà tôi", API GPS cho "vị trí hiện tại". Latency voice-to-UI < 2s. Rủi ro: Môi trường ồn làm sai lệch giọng nói. |

**Auto hay aug?** **Augmentation** — AI tự điền form (suggestion), người dùng nhấn "Accept" để quyết định cuối cùng. Không tự động đặt xe ngay để tránh "đặt nhầm" (cost of error cao).

**Learning signal:**
- **Implicit:** % người dùng nhấn "Accept" ngay sau khi AI điền form.
- **Correction:** Nếu người dùng sửa lại điểm đến sau khi AI gợi ý → Gửi tọa độ đúng về để fine-tune khả năng hiểu địa điểm.

## Hướng đi chính
- **Prototype:** Voice interface nhận lệnh -> Tool call lấy "Home address" -> Hiển thị UI đặt xe đã điền sẵn.
- **Eval:** 
    - **Precision:** Tỷ lệ điền đúng điểm đến "Nhà/Cơ quan" đạt > 90%.
    - **Latency:** Thời gian từ lúc dứt câu lệnh đến khi hiện UI < 2 giây.
- **Main failure mode:**
    - **Trigger:** Người dùng nói địa danh mơ hồ (vd: "đến quán Phở").
    - **Hậu quả:** Chọn sai quán phở ở xa hoặc sai quận.
    - **Mitigation:** AI hiển thị list 3 quán phở gần nhất hoặc hỏi lại: "Bạn muốn đến quán Phở ở đường nào?".

## 4-path user stories
1. **Happy Path:** User nói "Đặt xe máy về nhà tôi". AI gọi Database lấy địa chỉ nhà, lấy GPS hiện tại, hiện UI Xanh Bike về địa chỉ đúng. User nhấn "Accept".
2. **Low-confidence Path:** User nói "Về nhà". Hệ thống thấy user có 2 địa chỉ (Nhà riêng & Nhà nội). AI hỏi: "Bạn muốn về Nhà riêng hay Nhà nội?".
3. **Failure Path:** AI nhận diện nhầm "về nhà" thành một địa chỉ có tên gần giống. UI hiện sai địa chỉ trên bản đồ.
4. **Correction Path:** User thấy địa chỉ sai trên UI, nhấn vào ô điểm đến để sửa thủ công hoặc nói lại lệnh mới. Hệ thống ghi nhận đây là 1 lỗi để cải thiện model.

## ROI 3 kịch bản
- **Thận trọng:** Độ chính xác nhận diện kém do tiếng ồn môi trường, chỉ 10% user dùng voice. ROI hòa vốn nhờ tiết kiệm chi phí CSKH cho các ca đặt xe lỗi.
- **Thực tế:** Nhận diện đúng 85% các địa điểm quen thuộc (Nhà/Cơ quan). Tăng 15% lượng booking từ những người đang di chuyển trên đường.
- **Lạc quan:** Voice booking trở thành thói quen chính, Flywheel hoạt động (nhiều data địa điểm -> AI càng thông minh), tăng sự trung thành với app XanhSM so với đối thủ.

## Phân công
- **TODO**
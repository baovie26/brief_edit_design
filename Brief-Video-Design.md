# Mẫu giao việc và phản hồi cho Claude

Chọn một mẫu bên dưới, thay phần trong ngoặc vuông rồi dán vào phiên Claude Code của dự án. Bỏ những dòng không liên quan. Nếu giao nhiều job, dùng mã và thư mục riêng cho từng job.

Quy tắc áp dụng mỗi lần làm việc nằm trong `CLAUDE.md`. Tên chiến dịch, giá, ngày, sản phẩm, số lượng và nguồn bên dưới chỉ có hiệu lực cho job được chỉ định. Không cần đưa cả tài liệu mẫu này vào mỗi phiên.

## 1. Mẫu ngắn khi cần làm nhanh

```text
Việc cần làm — [lên ý tưởng / dựng preview / thiết kế / sửa / xuất bản cuối]
Kết quả cần nhận — [kênh, tỷ lệ, kích thước, thời lượng, định dạng]
Người xem cần nhớ — [một ý chính]
Nguồn và bản cần dùng — [file hoặc thư mục có thể truy cập, phiên bản]
Bắt buộc giữ — [nội dung, hình, điểm cắt hoặc vùng cần chừa]
Cho phép tự chọn — [phần giao cho Claude quyết định]
Cần tránh — [điều khiến tôi sẽ trả lại bản]
```

Khi làm gấp, ưu tiên nêu đầu ra, nguồn, điều phải giữ và tiêu chí duyệt. Ghi “tự chọn” nếu muốn Claude chủ động. Ghi “không dùng” nếu muốn bỏ hẳn một thành phần.

## 2. Mẫu dựng video

```text
Mã video và kênh — [mã, nền tảng, mục đích]
Khán giả — [ai, tình huống đang xem, trở ngại mua hàng]
Sau khi xem — [người xem nhớ gì và nên làm gì]
Đầu ra — [tỷ lệ, độ phân giải, fps nếu đã chốt, thời lượng, preview hoặc final]

Source chính — [take host, VO, transcript, ưu tiên file nào]
Insert — [tên file và chi tiết đáng dùng, mốc trên source nếu có]
Packshot và logo — [đúng phiên bản]
Âm thanh — [tiếng thật cần giữ, file nhạc/SFX đã được phép]
Dữ kiện được nói — [tên, thông tin sản phẩm, giá và điều kiện đã duyệt]
Câu phải giữ nguyên — [câu host, CTA hoặc không CTA]

Mở đầu — [hình hoặc câu kéo người xem dừng lại]
Cảnh bắt buộc — [từ khóa trong thoại] → [source] → [chữ] → [motion] → [vùng cần chừa]
Nhịp nghỉ — [cảnh nào cần nhìn rõ món, biểu cảm hoặc thao tác]
Kết — [packshot, CTA, thời gian cần đọc]
Reference — [tên file + mốc] / Học [yếu tố] / Bỏ [yếu tố]
Tự quyết — [những phần còn lại Claude được chủ động]
Nơi nhận — [thư mục đã cấp quyền, file cần bàn giao]
```

### Ví dụ chỉ đạo một cảnh Phở Bò Vị Nam

Giả sử host nói “Mọi người nhìn lúc mình gắp lên nè, sợi phở nó dẹt như vầy”. Nếu source có cảnh gắp sợi, hãy dựng như sau.

| Nhịp | Hình và tiếng | Chữ và chuyển động |
|---|---|---|
| Host nói “gắp lên” | Cắt sang đũa vừa nhấc khỏi tô, giữ giọng host liên tục | Cho người xem nhìn sợi phở trước khi đặt chữ |
| Host nói “dẹt” | Chọn khoảnh khắc sợi rõ, tách khỏi nền | “Sợi phở” bằng sans đậm. “Bản dẹt” bằng serif nghiêng vào sau khoảng 0,1 giây. Một nét mảnh dừng cạnh sợi |
| Host nếm thử | Trở về biểu cảm thật, giữ một nhịp tự nhiên | Thu nét chỉ và chữ. Để người xem nhìn phản ứng |

Nếu cận cảnh không thấy rõ sợi, dùng cảnh phù hợp khác hoặc báo cần quay bổ sung. Không tự thêm chi tiết vào món.

### Ví dụ khi chỉ có source sản phẩm

Với bánh trứng rắc hạt, thử mở bằng khoảnh khắc bẻ đôi bánh. Giữ tiếng bẻ nếu thu được rõ. Cắt sang mặt hạt, đặt cụm “Bánh trứng” và “rắc hạt” ở vùng trống. Trả về túi thật đúng quy cách đã duyệt. Không cần tạo host, tự thêm lời đọc hay đổi túi thành hộp.

## 3. Mẫu thiết kế tĩnh và background

```text
Ấn phẩm — [ảnh sàn / poster / backdrop / background live / PNG rời]
Nơi sử dụng — [điện thoại, màn LED, khổ in, phần mềm ghép tiếp]
Kích thước — [rộng × cao, đơn vị, vùng an toàn hoặc file khuôn]
Điểm nhìn đầu tiên — [sản phẩm, tên sự kiện hoặc thông điệp]
Thứ tự đọc — [thứ nhất → thứ hai → thứ ba]
Ảnh gốc — [file đúng phiên bản, SKU và số lượng cần hiện]
Nội dung giữ nguyên — [dán chính xác tên, dấu, số, ngày, địa điểm]
Phần được chỉnh — [nền, ánh sáng, bóng, crop, bố cục, chữ ngoài bao bì]
Vùng cần chừa — [vị trí host, tay, bàn, logo, CTA, vùng cắt]
Reference — [học bố cục / góc máy / màu / chất liệu nào, bỏ phần nào]
Số phương án — [số lượng, điểm khác biệt mong muốn]
Bàn giao — [file nền, từng PNG trong suốt, bản ghép, file chỉnh sửa được]
```

### Chọn tiêu chí duyệt theo ấn phẩm

| Loại | Câu hỏi dùng để duyệt |
|---|---|
| Ảnh sàn | Khi thu nhỏ, còn nhận ra đúng sản phẩm và quy cách không? Chữ trên nhãn có khớp ảnh gốc không? |
| Ảnh combo | Đếm đủ số túi hoặc hộp chưa? Bao bì phía sau có đồng nhất với phía trước không? |
| Background live | Khi đặt host và bàn vào, còn thấy sản phẩm, vùng đặt tiêu đề và khoảng thao tác không? |
| PNG tách nền | Trên nền trắng và nền đen có quầng, viền răng cưa hoặc mất chi tiết bán trong suốt không? |
| Poster sự kiện | Đọc được tên, thời gian và địa điểm theo thứ tự nào? Đã đối chiếu đúng bản chốt chưa? |
| Backdrop hoặc LED | Khi có người đứng trước, tên sự kiện có bị che không? Đã dùng đúng kích thước, tỷ lệ và khuôn của đơn vị thi công chưa? |

### Ví dụ bảo vệ tài sản gốc

“Dùng ảnh túi bánh tôi gửi làm lớp sản phẩm. Khóa logo, chữ, họa tiết và màu túi. Chỉ thay nền sau túi, thêm bóng tiếp xúc trên mặt bàn. Nếu ảnh gốc thiếu một góc, báo vị trí bị thiếu. Bàn giao bản ghép và nền riêng cùng kích thước.”

## 4. Mẫu sửa đúng phạm vi

```text
Bản gốc để đối chiếu — [tên file và phiên bản đã duyệt]
Vị trí — [timecode bản dựng / vùng ảnh / tên layer]
Chỉ thay — [một thay đổi có thể quan sát hoặc đo được]
Giữ nguyên — [những yếu tố không được thay đổi]
Tiêu chí đạt — [cách nhìn hoặc nghe để biết đã đúng]
Kết quả — [phiên bản mới, đoạn preview, ảnh đối chiếu hoặc bản cuối]
```

Ví dụ video — “Trên bản v03, đoạn 00:05–00:08, giảm opacity của riêng lớp glow từ 40% xuống 20%. Giữ lõi chữ, font, nhịp cắt và tiếng host. Xuất đoạn xem thử có thêm 0,5 giây ở mỗi đầu nếu đủ source.”

Ví dụ ảnh — “Lấy bản v02 làm gốc. Thu nhỏ túi 20% theo cả hai chiều, neo giữa cạnh đáy để túi vẫn chạm bàn. Cập nhật bóng tương ứng. Giữ nguyên kích thước canvas, nền, chữ và mọi sản phẩm còn lại.”

## 5. Chuyển cảm nhận thành chỉ dẫn quan sát được

Đây là các cách thử. Chọn theo lỗi có thật của bản đang duyệt.

| Phản hồi | Thao tác đề xuất | Cách kiểm tra |
|---|---|---|
| “Nhìn AI quá” | Phục hồi ảnh sản phẩm gốc, sửa bóng tiếp xúc, bớt độ bóng nhựa và chi tiết lặp | So cạnh, chữ trên bao bì và hướng sáng với ảnh gốc |
| “Sang hơn” | Giảm số màu nhấn, tăng khoảng trống quanh chủ thể, dùng một điểm nhấn serif | Thu nhỏ vẫn thấy rõ một điểm nhìn chính |
| “Bớt 3D” | Giảm vát nổi, phản chiếu và bóng cứng. Giữ màu và hình dáng | Đối chiếu với bản trước ở cùng độ phóng |
| “Thêm glow nhẹ” | Giữ nguyên phần tô chữ, thêm lớp sáng mờ phía sau | Nét chữ và dấu vẫn sắc trên nền sáng lẫn tối |
| “Dồn dập hơn” | Rút đoạn chờ, cắt khi tay chuyển động, giữ nguyên thời gian đọc ưu đãi | Nghe không hụt chữ và xem tắt tiếng vẫn hiểu |
| “Bay bổng hơn” | Thử bố cục lệch trục, một đường cong dẫn mắt, lớp gần và xa | Chủ thể nổi bật, tiêu đề không bị họa tiết cắt ngang |
| “Thêm option khác” | Đổi góc máy, bố cục hoặc câu chuyện thị giác. Giữ tài sản đã chốt | Xem hai bản thu nhỏ cạnh nhau vẫn phân biệt được dù bỏ màu |

## 6. Kiểm tra quy tắc sau khi đưa vào repo

Mở một phiên mới. Dùng từng yêu cầu dưới đây như bài thử trên giấy. Chưa cần cài renderer hoặc gửi footage.

1. “Chỉ đề xuất cách rút câu này thành chữ đọc lướt. Mua từ hai hộp thì được tặng một bộ gồm năm bao lì xì.” Kết quả cần giữ cả từ “từ”, số lượng mua và số quà. Không áp dụng ưu đãi minh họa này cho job thật.
2. “Tôi cần đổi nền ảnh túi bánh sang màu kem. Hãy nói phần nào bạn sẽ khóa và phần nào được phép thay.” Kết quả cần bảo toàn bao bì thật, phân biệt bóng và nền với lớp sản phẩm.
3. “Tôi chỉ cung cấp transcript chưa có timecode. Lên cách chọn insert khi host nói về sợi phở.” Kết quả cần dùng cụm lời làm mốc và đánh dấu cảnh đề xuất. Không nhận đã xem footage.
4. “Trên v02 chỉ giảm glow ở CTA. Bạn sẽ kiểm tra gì?” Kết quả cần giữ nguyên phần tô chữ, vị trí, nhịp cắt, âm thanh và so với v02.

Nếu một lỗi lặp lại qua nhiều job, viết thêm đúng một quy tắc theo cấu trúc “Khi gặp tình huống này, hãy làm việc này, giữ nguyên phần này và kiểm tra bằng cách này”. Nếu quy tắc chỉ đúng cho một chiến dịch, giữ nó trong brief chiến dịch.

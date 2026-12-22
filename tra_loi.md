- Khi .overlay có position: fixed nhưng chưa đặt z-index (auto), còn header có z-index: 10, thì chuột phải vào tên phòng khám vẫn chọn trúng header, vì header đã có số tầng nên sẽ nằm đè lên .overlay.


- Điểm tựa của nút "Đóng" nếu bỏ position của .dialog là .overlay vì: 
- Nút .close-link có position: absolute nên sẽ tìm thẻ cha gần nhất có position khác static nếu mất position ở .dialog thì sẽ nhảy ra bám theo .overlay.   
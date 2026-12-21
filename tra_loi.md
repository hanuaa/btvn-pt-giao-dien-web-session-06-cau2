Mức giả lập mạng chậm: Slow 4G 
| Bản | Phông của h1 / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau style.css |
|---|---|---|---|
| ban-link | h1: Merriweather, Georgia, serif / đoạn văn: Source Sans 3, Arial / câu thơ: Source Sans 3, Arial| 6 | trước style.css |
| ban-import | h1: Merriweather, Georgi, serif / đoạn văn: Source Sans 3, Arial / câu thơ: Source Sans 3, Arial | 6 | sau style.css |
| ban-import-sau | h1: Merriweather, Georgia, serif / đoạn văn: Source Sans 3, Arial / câu thơ: Source Sans 3, Arial, sans-serif  | không có | không tải: import nằm sau quy tắc khác nên bị bỏ qua 
| ban-moi-kieu | h1: Merriweather, Georgia, serif / đoạn văn: Merriweather, Georgia, Serif / câu thơ: Source Sans 3 , Arial, sans-serif | 9 | trước style.css |

Câu 2: đo mạng 
- Lần 1: ban-import gần bằng ban-link, sau đó ban-moi-kieu. ban-import-sau không tải phông Google
- Lần 2: ban-link gần bằng ban-import, sau đó ban-moi-kieu. ban-import-sau không tải phông Google
  
Câu 3:
- Dự đoán ban-import-sau sẽ dùng Merriweather và Source Sans 3, nhưng khi đo các phông Google không được tải. Trong style.css, @import nằm sau quy tắc body; CSS yêu cầu @import phải đứng trước các quy tắc khác nên trình duyệt bỏ qua nó. Vì vậy tiêu đề dùng Georgia và thân bài/câu thơ dùng Arial dự phòng. 
- Trình kiểm CSS của bản ban-import-sau thông báo Dòng 8: @import are not allowed after any valid statement other than @charset and @import. @import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@700&family=Source+Sans+3:wght@400&display=swap ')
- ban-moi-kieu cũng tải nhiều tệp hơn dự đoán 9 thay vì 6 do khai báo thêm các kiểu chữ đậm và nghiêng. Những kiểu được trang sử  dụng cần các tệp phông tương ứng; các tệp phông còn được chia theo bộ ký tự

Câu 4 Em chọn bản ban-link
Vì:
-  CSS Google tải trước style.css vì thế phông có thể được nhận diện sớm hơ0n và bản này tránh lỗi đặt import sau quy tắc CSS
-  Bản này tải đúng các phông cần dùng với 6 tệp, ít hơn 3 tệp so với ban-moi-kieu; đồng thời không gặp lỗi khiến phông Google bị bỏ qua như ban-import-sau

Mức mạng giả lập đã chọn: **Slow 4G** (tắt bộ nhớ đệm / Disable cache, đo 2 lần mỗi bản).

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---|---|
| `ban-link` | `h1`: Merriweather (700) / đoạn văn: Source Sans 3 (400);câu thơ: Source Sans 3  | 6 tệp | Trước `style.css` ;dùng `<link>` đặt trên `css/style.css` và có `preconnect`|
| `ban-import` | `h1`: Merriweather (700) / đoạn văn: Source Sans 3 (400) / câu thơ: Source Sans 3|6 tệp | Sau `style.css` (dùng `@import` trong `css/style.css`)|
| `ban-import-sau` | `h1`: Georgia / serif; đoạn văn: Arial / sans-serif; câu thơ: Arial / sans-serif | 0 tệp | Không tải |
| `ban-moi-kieu` | `h1`: Merriweather (700) / đoạn văn: Source Sans 3 (400) / câu thơ: Source Sans 3  | 9 tệp | Trước `style.css`  |


**Câu 3:**
Số tệp phông: Dự đoán 2 tệp nhưng thực tế ban-link tải 6 tệp và ban-moi-kieu tải 9 tệp vì Google Fonts tách nhỏ bộ chữ (vietnamese, latin...) và ở ban-moi-kieu còn tải thêm nhiều độ đậm/nghiêng.  

Câu thơ nghiêng (blockquote): Có font-style: italic trong style.css nhưng ở ban-link không khai báo biến thể nghiêng riêng nên dễ bị trình duyệt giả nghiêng; ban-moi-kieu mới có nghiêng thật.   

ban-import-sau: Dự đoán có phông Google, nhưng thực tế 0 tệp (rơi về Georgia/Arial) vì @import đặt sau body nên bị bỏ qua.  
**Câu 4**:
Ít tệp, tải nhanh hơn trên mạng yếu: 6 tệp (~153 kB, ~3.16 s trên Slow 4G), nhẹ hơn ban-moi-kieu (9 tệp, ~381 kB, 4.56 s).

Đúng thứ tự và không lỗi: CSS Google tải trước style.css nhờ <link> + preconnect (nhanh hơn @import), không bị bỏ qua mất phông như ban-import-sau.      
- **Thông báo trình kiểm CSS của `ban-import-sau` (W3C CSS Validator - CSS cấp 3 + SVG):**
  > 1 lỗi tại `style.css`, dòng 8: `@import không được phép xuất hiện sau bất kỳ khai báo nào khác ngoài @charset và @import. @import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@700&family=Source+Sans+3:wght@400&display=swap');`
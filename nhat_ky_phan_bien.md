# Nhật ký giữ – sửa – loại bỏ (Phần C, Mức AI: AI-2)

Họ tên: Nguyễn Tiến Hùng  Mã sinh viên: B25DTCN174...............

Quyết định: **giữ** (đúng ở mọi trường hợp biên, giữ nguyên), **sửa** (giữ cách làm của AI, thêm hoặc thay vài dòng), **loại bỏ** (bỏ cách làm của AI, viết lại).
Bằng chứng: tên test `test_em_` em viết, kết quả của test đó với bản của AI (xanh hay đỏ, dòng thông báo của pytest) và với bản em đã sửa.

| Hàm | Trường hợp biên em thử | Test em viết | Kết quả với bản AI | Quyết định | Dòng gây lỗi và cách sửa | Kết quả sau khi sửa |
|---|---|---|---|---|---|---|
| `remove_all` | Bảng rỗng, khớp đầu/cuối, 2 node khớp liền nhau, mọi node khớp | `test_em_remove_all_empty_and_all_match`, `test_em_remove_all_head_tail_adjacent`, `test_em_remove_all_last_node` | Đỏ (`FAILED` khi xóa node cuối/xóa hết/liền kề do sai `tail`, `size`, bỏ sót node) | **sửa** | Dời `prev = prev.next` cả khi xóa làm bỏ sót node kế tiếp; không cập nhật `board.tail` khi xóa cuối/hết. Sửa: chỉ dời `prev` khi không xóa, cập nhật đúng `board.tail` và `board.size`. | Xanh (`passed`) |
| `count_with_prefix` | Bảng rỗng, khớp đầu, cuối, 2 phần tử liền nhau, tất cả khớp | *(Đã bao phủ ở `test_count_with_prefix` và kiểm tra biên trực tiếp)* | Xanh (`passed`) | **giữ** | Duyệt hết danh sách và đếm `startswith(prefix)` đúng mọi trường hợp biên. | Xanh (`passed`) |
| `oldest` | Bảng rỗng | `test_em_oldest_empty` | Đỏ (`AttributeError: 'NoneType' object has no attribute 'value'`) | **sửa** | Dòng `return board.tail.value` lỗi khi `board.tail` là `None`. Sửa: thêm `if board.tail is None: return None`. | Xanh (`passed`) |

Kết quả cuối cùng của `python -m pytest -q test_ai_bang_tin.py`: Tất cả các test.đều xanh (passed)...............................

Vì sao 4 test AI viết sẵn đều xanh mà module vẫn sai? Trả lời trong 1-2 câu:

.chỉ kiểm tra các tình huống cơ bản/thuận lợi và chưa đụng tới các trường hợp biên như bảng rỗng ở oldest, xóa trúng phần tử cuối/xóa hết hoặc hai phần tử trùng nhau liên tiếp ở remove_all, đồng thời chưa kiểm tra kỹ tail và size sau khi xóa.
.............................................................................................

Nếu em dùng AI trong phần này, ghi lại câu lệnh đã gửi và chỗ em không đồng ý với câu trả lời:

Câu lệnh: Gửi đề bài / mã nguồn `bang_tin.py`, `ai_bang_tin.py`, `test_ai_bang_tin.py`, `nhat_ky_phan_bien.md` yêu cầu làm đúng yêu cầu đề bài.
- Chỗ không đồng ý và bằng chứng: Ở các lượt trước trả lời chưa bám gọn đúng cấu trúc từng file (`bang_tin.py`, `ai_bang_tin.py`, `test_ai_bang_tin.py`, `nhat_ky_phan_bien.md`) và chưa tách bạch rõ ràng theo yêu cầu nộp bài của mục 3 & 5 trên LMS.
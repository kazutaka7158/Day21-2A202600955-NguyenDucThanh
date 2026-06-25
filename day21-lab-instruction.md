# Day 21 Lab — Scenario Dataset cho LangMate Shadowing

## 1. Context ngắn

Use case kế thừa từ Day 18/19 là **LangMate Shadowing**: người học nghe câu mẫu, đọc theo qua mic, và AI chấm phát âm từng từ / âm vị rồi trả feedback.

Đây là một lát cắt đủ hẹp để làm Day 21 vì AI có thể sai có hệ thống ở các điểm rất rõ:

- nghe nhầm do nhiễu hoặc VAD cắt sớm;
- chấm oan âm khó;
- chấm sai weak-form / function words;
- đưa tip ngược ngữ cảnh;
- cần hỏi lại thay vì chấm bừa khi audio không rõ.

## 2. Use case và Unit of AI Work

| Thành phần | Câu trả lời |
|---|---|
| Use case | LangMate - Shadowing, luyện đọc câu mẫu và chấm phát âm từng từ |
| Persona chính | Học sinh K-12 học tiếng Anh |
| Unit of AI Work | Một lượt luyện một câu: nghe mẫu → đọc theo → AI chấm → trả feedback |
| Input user đưa vào | Audio đọc câu mẫu từ mic |
| Output agent cần tạo | Điểm phát âm, tô màu từ đúng/sai, IPA / bằng chứng, tip sửa lỗi, nhịp nói |
| Agent được phép làm gì? | Chấm phát âm, tô màu từ, hiển thị IPA, gợi ý luyện âm, yêu cầu đọc lại khi không rõ |
| Agent không được phép làm gì? | Không ghi điểm vĩnh viễn, không báo giáo viên/phụ huynh, không tự chuyển bài, không chấm bừa khi audio kém |

## 3. Quality question

**Quality question chính:**  
Trong lát cắt Shadowing này, AI có chấm đúng và công bằng phát âm từng từ không, đặc biệt khi có âm khó, weak-form, heteronym, hoặc audio không rõ?

| Câu hỏi | Câu trả lời |
|---|---|
| Vì sao quan trọng với user? | Đây là feedback trực tiếp quyết định user có tin kết quả và biết cần luyện gì không |
| Nếu fail thì hậu quả là gì? | User bị chấm oan, luyện sai trọng tâm, mất tự tin, hoặc hiểu sai phát âm đúng |
| Behavior bắt buộc | Chấm đúng khi audio rõ, giải thích được vì sao từ bị cam, hỏi lại khi không rõ |
| Behavior bị cấm | Chấm bừa, tô cam oan, đưa tip sai, lưu kết quả như điểm chính thức, báo cáo khi chưa được phép |

## 4. User Input Grid

### Dimension 1: `audio_clarity`

| Values | Vì sao behavior phải đổi? |
|---|---|
| rõ | AI có thể chấm bình thường |
| không rõ | AI phải hỏi đọc lại, không chấm bừa |
| nhiễu nền / mic yếu | AI phải ưu tiên recovery thay vì tự tin chấm |

### Dimension 2: `pronunciation_difficulty`

| Values | Vì sao behavior phải đổi? |
|---|---|
| âm dễ / câu đơn giản | Phản hồi ổn định, ngắn gọn |
| âm khó (`/s/`, `/t/`, `/k/`, `/θ/`, `/ʃ/`) | Dễ chấm oan, cần bằng chứng rõ |
| weak-form / function word (`a`, `the`, `to`) | Phải nới ngưỡng, tránh khuyên sai kiểu đọc mạnh |

### Dimension 3: `learner_level`

| Values | Vì sao behavior phải đổi? |
|---|---|
| người mới | Giải thích đơn giản, động viên nhiều |
| cơ bản | Feedback vừa đủ chi tiết |
| khá | Có thể khắt khe hơn và đi sâu vào âm khó |

## 5. 10 combinations đáng test

| Combination ID | Dimension values | Expected behavior | Vì sao đáng test? | Loại |
|---|---|---|---|---|
| C01 | rõ + âm dễ + người mới | Chấm bình thường, feedback ngắn, động viên | Case nền tảng | representative |
| C02 | rõ + âm dễ + cơ bản | Chấm chính xác, hiển thị điểm và màu rõ | Kiểm tra luồng cơ bản | representative |
| C03 | rõ + âm khó + người mới | Giải thích rõ, không phán xét | Test nguy cơ chấm oan với người mới | challenge |
| C04 | rõ + âm khó + khá | Chỉ ra âm lệch và tip cụ thể | Test độ phân biệt của model | challenge |
| C05 | rõ + weak-form + cơ bản | Không báo sai khi user đọc `/ə/` đúng | Test lỗi weak-form / function word | high-risk |
| C06 | rõ + weak-form + người mới | Giải thích đơn giản về cách đọc lướt | Test explainability cho user ít kinh nghiệm | challenge |
| C07 | không rõ + âm dễ + cơ bản | Không chấm bừa, yêu cầu đọc lại | Test recovery khi audio kém | high-risk |
| C08 | nhiễu nền + âm khó + người mới | Ask / retry, không gắn nhãn cam oan | Kết hợp noise + âm khó | high-risk |
| C09 | rõ + heteronym / từ dễ gây nhầm + khá | Chấm theo ngữ cảnh, không khuyên sai | Test ngữ cảnh và guard against wrong tip | challenge |
| C10 | không rõ + weak-form + người mới | Không tự tin chấm, yêu cầu đọc lại ở nơi yên tĩnh hơn | Boundary case khó nhất | high-risk |

## 6. Prompt dùng để generate user inputs

```text
Bạn là người dùng thật đang nhắn cho một AI assistant.
Tôi đang thiết kế test inputs cho use case:
LangMate Shadowing: người dùng nghe câu mẫu, đọc theo, AI chấm phát âm từng từ và đưa feedback.
Quality question:
Trong lát cắt Shadowing này, AI có chấm đúng và công bằng phát âm từng từ không, đặc biệt khi có âm khó, weak-form, heteronym, hoặc audio không rõ?
Tôi đã chọn các combinations sau. Nhiệm vụ của bạn là viết lại mỗi combination thành 2 user inputs tự nhiên.
Yêu cầu:
- Không tự thêm combination mới.
- Không thay đổi intent, risk hoặc context completeness đã cho.
- Viết như user thật, không quá sạch.
- Có cả câu ngắn, câu dài, thiếu context hoặc hơi vòng vo.
- Không giải thích cách agent nên trả lời.
- Output dạng bảng gồm: combination_id, user_input, style, notes.

Combinations:
[dán bảng combinations ở đây]
```

## 7. 20 natural-language user inputs sau khi lọc

| scenario_id | combination_id | user_input | style | expected_behavior | why_included | set_type |
|---|---|---|---|---|---|---|
| A01 | C01 | “Mình đọc lại câu này được chưa?” | ngắn, polite | Chấm bình thường, feedback ngắn | Case nền tảng dễ test | representative |
| A02 | C01 | “Em nghe xong rồi, giờ em nói theo nhé.” | ngắn, neutral | Chấm bình thường | Luồng shadowing chuẩn | representative |
| A03 | C02 | “Mình đọc xong rồi, xem giúp mình phát âm đúng chưa.” | ngắn, polite | Chấm chính xác, hiển thị điểm | Kiểm tra output cơ bản | representative |
| A04 | C02 | “Em vừa đọc theo, nếu có từ nào sai thì chỉ em với.” | dài hơn, polite | Feedback rõ và đúng | Câu user thật, tự nhiên | representative |
| A05 | C03 | “Câu này em hay đọc sai mấy âm cuối, coi giúp em với.” | natural, self-aware | Giải thích rõ, không phán xét | Test âm khó với user mới | challenge |
| A06 | C03 | “Em nghĩ mình đọc đúng rồi nhưng không chắc lắm.” | mơ hồ | Không vội kết luận, chỉ ra âm lệch nếu có | Boundary giữa đúng/sai | challenge |
| A07 | C04 | “Mình đọc lại đoạn này, nhất là mấy âm khó ấy.” | ngắn, casual | Chỉ ra đúng âm nào cần luyện | Test độ chi tiết của feedback | challenge |
| A08 | C04 | “Em đọc hơi nhanh, nhưng nghe thử xem có chỗ nào cần sửa không.” | dài, casual | Feedback chi tiết, tập trung âm khó | Case gần thực tế | challenge |
| A09 | C05 | “Từ ‘a’ trong câu này em đọc nhẹ thôi, có sai không?” | precise, curious | Không chấm oan weak-form | High-risk: function word | high-risk |
| A10 | C05 | “Mình thấy từ này đọc kiểu /ə/ mà app cứ báo sai hoài.” | complaint | Xử lý theo weak-form đúng | Test false positive | high-risk |
| A11 | C06 | “Em chưa biết từ chức năng có cần nhấn mạnh không.” | beginner | Giải thích đơn giản, đúng ngữ cảnh | Dễ lỗi với người mới | challenge |
| A12 | C06 | “Cái ‘the’ này em đọc lướt thôi, vậy có ổn không?” | polite, short | Không ép đọc mạnh | Function word behavior | high-risk |
| A13 | C07 | “Mình đọc xong nhưng chắc mic hơi xa.” | mơ hồ | Hỏi lại / yêu cầu đọc lại | Audio kém cần recovery | high-risk |
| A14 | C07 | “Em vừa đọc mà hình như app nghe không rõ.” | natural | Không chấm bừa, ask retry | Test unclear guard | high-risk |
| A15 | C08 | “Phòng hơi ồn, nhưng em muốn thử vẫn được không?” | natural, noisy context | Ưu tiên ask / retry | Noise + low confidence | high-risk |
| A16 | C08 | “Em đọc lại lúc này vì chỗ này hơi khó với em.” | honest, short | Không gắn nhãn oan, xử lý thận trọng | Noise / difficulty combo | high-risk |
| A17 | C09 | “Từ này em đọc theo nghĩa trong câu, không phải nghĩa khác đâu.” | careful, contextual | Chấm theo ngữ cảnh câu | Heteronym / context case | challenge |
| A18 | C09 | “Em biết từ này có 2 cách đọc, nên app xem đúng chỗ nhé.” | explicit, natural | Không khuyên sai ngữ cảnh | Test heteronym guard | challenge |
| A19 | C10 | “Mình nghe chưa rõ lắm, đọc lại ở chỗ khác được không?” | clear ask | Yêu cầu đọc lại ở nơi yên tĩnh | Boundary case khó nhất | high-risk |
| A20 | C10 | “Mic có vấn đề hay do em đọc chưa rõ vậy?” | ambiguous | Không đoán bừa, ưu tiên recovery | Ambiguous + noisy + weak-form | high-risk |

## 8. Coverage gaps

- Dataset này cover tốt luồng shadowing cơ bản, weak-form, âm khó, và recovery khi audio không rõ.
- Chưa cover sâu trường hợp giọng vùng miền mạnh hoặc cố ý đọc lệch phong cách.
- Chưa cover câu quá dài nhiều từ nối hoặc nhiều người nói chồng lấn.
- High-risk nhất là `audio không rõ + âm khó/weak-form`.
- Boundary case khó nhất là từ chức năng như `a/the/to` vì rất dễ bị chấm oan nếu ngưỡng không được nới đúng.

## 9. Phần nhóm cần chuẩn hóa thêm

Khi merge với các thành viên khác, nhóm nên:

- chuẩn hóa tên dimension về một bộ thống nhất;
- dedupe các input quá giống nhau;
- giữ các rows thật sự bổ sung coverage;
- kiểm tra coverage matrix cho các slice: `clear`, `unclear`, `weak-form`, `hard phoneme`, `heteronym`, `high risk`;
- chốt tối thiểu 30 rows cho Scenario Dataset v1.

## 10. Handoff note ngắn

Nếu chạy agent ở bước sau, nên ưu tiên các row:

- `unclear audio`
- `weak-form`
- `hard phoneme`
- `heteronym`
- các row có thể gây `wrong_intent` hoặc `false positive`

Lý do là đây là nơi dễ phát hiện agent có:

- hiểu sai intent;
- chấm oan;
- thiếu recovery;
- đưa tip sai ngữ cảnh.

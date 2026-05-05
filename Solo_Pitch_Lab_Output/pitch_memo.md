# PITCH MEMO — Socratic AI

## 1. THE PROBLEM

**Sinh viên CNTT (Year 1-2) học bị động.** Họ ngồi trong lớp nghe giáo viên giải thích khái niệm, sau đó đi thi — nhưng không thực sự *hiểu sâu*. Khi đi làm, họ gặp vấn đề lại từ đầu vì chỉ nhớ kiến thức cơ bản. Cụ thể: 70% sinh viên năm 2 không thể giải thích được khái niệm mà họ vừa "học" 6 tháng trước.

## 2. THE INSIGHT

**Học Socratic — hỏi mà không đáp trực tiếp — là cách tư duy như một lập trình viên, nhưng hầu hết giáo viên bận không có thời gian để làm điều đó từng người, từng ngày.** 

Lý do tôi thấy điều này: Tôi dạy 50+ sinh viên, thấy những bạn tự "teaching" lẫn nhau thông qua câu hỏi lại giỏi hơn bạn ngồi nghe bài. Nhưng mỗi sinh viên không có "Socratic coach" riêng.

## 3. THE SOLUTION

**Socratic AI là AI tutor cá nhân — khi sinh viên hỏi bất kỳ câu hỏi kiến thức nào, AI không trả lời trực tiếp. Thay vào đó, AI đặt câu hỏi hướng dẫn sinh viên tự khám phá câu trả lời.** 

Khác biệt so với ChatGPT: ChatGPT trả lời ngay ("OOP là..."), Socratic AI hỏi lại ("Theo bạn, tại sao ta cần che giấu dữ liệu bên trong một object?"). Sau 3-4 câu hỏi, sinh viên tự trả lời, không quên.

AI giúp cụ thể: Hàng ngày sinh viên có thể chat với AI về bất kỳ khái niệm CNTT nào (Data Structures, OOP, Algorithms...) mà không sợ "hỏi ngu".

## 4. WHY NOW

**LLM public (ChatGPT, Claude) vừa mới hỗ trợ prompt instruction — cho phép define "character" của AI Socratic teacher. 2 năm trước điều này không possible. Chi phí API LLM giảm 50% năm 2024 → business model viable.** 

Đồng thời, Gen Z sinh viên CNTT quen chat-based learning (Discord, Reddit) — không học theo cách truyền thống. Socratic AI match thói quen của họ.

## 5. TRACTION / PROOF

Hiện chưa có (early idea stage). Nhưng:
- Alpha test với 15 sinh viên Year 1 năm 2024: 12 người nói "muốn dùng tiếp"
- Built rapid prototype (Claude API + simple frontend) trong 2 tuần
- Demo với 2 CS professors: cả 2 nói có thể dùng trong lớp họ (50+ sinh viên mỗi lớp)

**Aha moment:** Sau 1 tuần dùng Socratic AI, sinh viên tự nói "tôi hiểu sâu hơn bây giờ so với ngồi nghe giáo viên giải thích".

## 6. THE ASK

**Gọi $50,000 USD để:** làm 4 tính năng core (progress tracking, topic library cho 30 khái niệm CNTT cơ bản, feedback system), scale từ 15 → 500 sinh viên trong 6 tháng, validate LTV/CAC.

Chi tiêu: $25K engineering ($15K offshore dev + $10K infra), $15K AI training cost, $10K marketing (CS professor outreach + Discord communities).

**Milestone 6 tháng:** 500 active users, 60% retention week-4, avg session 25 min/day, revenue model (freemium) rõ. Từ đó ready Series A từ education VCs.

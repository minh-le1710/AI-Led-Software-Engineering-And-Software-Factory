# AI-Led Software Engineering & Software Factory

Ghi chép buổi talkshow của **DurrowJones** tại văn phòng **AWS** (TP.HCM), sáng 19/12/2026.

![Diễn giả Anurag trình bày phần Outer Harness](images/dien-gia.jpg)

| | |
|---|---|
| Diễn giả chính | **Anurag**, CEO DurrowJones (trình bày bằng tiếng Anh) |
| Diễn giả phần thực hành | **Nhân**, Solution Architect DurrowJones (trình bày bằng tiếng Việt) |
| Chủ đề | Làm phần mềm với AI agent: harness, các đánh đổi, "software factory" và 3 năng lực của kỹ sư |

> Ghi chép cá nhân dựa trên ảnh chụp slide và bản ghi âm của người tham dự. Lời diễn giả đã được tóm lược và dịch ý sang tiếng Việt; các câu trích để nguyên tiếng Anh. Bản ghi âm không ghi được phần mở đầu, và khoảng 15 phút giữa phần của Nhân không chép lời được, nên mục 1 và một phần mục 6 chủ yếu dựa vào slide. Khán giả phát biểu được ghi ẩn danh.

## Mục lục

1. [Agent cần gì để làm việc: Context, Loop, Harness](#1-agent-cần-gì-để-làm-việc-context-loop-harness)
2. [Chọn model và đọc benchmark](#2-chọn-model-và-đọc-benchmark)
3. [Rủi ro của agentic software engineering](#3-rủi-ro-của-agentic-software-engineering)
4. [Session 2: 5 đánh đổi khi làm phần mềm bằng AI](#4-session-2-5-đánh-đổi-khi-làm-phần-mềm-bằng-ai)
5. [Software Factory](#5-software-factory)
6. [Thực hành: Knowledge Hub và 3 năng lực (Nhân)](#6-thực-hành-knowledge-hub-và-3-năng-lực-nhân)
7. [Điều mình mang về](#7-điều-mình-mang-về)

---

## 1. Agent cần gì để làm việc: Context, Loop, Harness

### Context

![What Is Context?](images/slides/01-what-is-context.jpg)

Context là kiến thức agent cần để hiểu **dự án cụ thể, vấn đề cụ thể**, không chỉ câu yêu cầu trong prompt. Slide chia làm 4 nhóm:

- **Codebase**: kiến trúc, service, dependency, pattern, tech stack.
- **Documents**: spec, design doc, API contract, runbook, biên bản họp.
- **Business Rules**: ràng buộc nghiệp vụ, quy định, compliance, chính sách.
- **History**: quyết định cũ, cách làm trước đây, cái gì từng hỏng và vì sao.

### Loop Engineering

![Loop Engineering](images/slides/02-loop-engineering.jpg)

Trước đây **bạn chính là vòng lặp**: hỏi, đọc câu trả lời, viết prompt tiếp. Bây giờ agent tự lặp *Goal → Act → Observe → Adjust → Stop*. Việc của người là đặt **goal đủ cụ thể để agent biết khi nào dừng**:

- Mơ hồ: *"Make checkout better"*
- Cụ thể: *"Stop when every unit test in the checkout suite passes"*

### Ba lớp của một coding agent

![Claude Code — Anatomy of a Coding Agent](images/slides/03-anatomy-of-a-coding-agent.jpg)

**Model** (suy luận) nằm trong **Inner harness** (Claude Code chạy vòng lặp agent, quản lý context, gọi tool), và Inner harness nằm trong **Outer harness** (những gì team tự dựng). Mỗi lớp có chủ sở hữu và kỷ luật kỹ thuật riêng. Frontier lab làm hai lớp trong, **kỹ sư như chúng ta làm lớp ngoài cùng**.

### Outer harness: 5 điểm mở rộng

![Engineering the Outer Harness for your Project](images/slides/04-outer-harness.jpg)

| # | Thành phần | Vai trò |
|---|---|---|
| 01 | `CLAUDE.md` | Luật dự án, coding convention, "trí nhớ" bền; agent đọc mỗi đầu phiên |
| 02 | Skills | Playbook dùng lại cho quy trình nhiều bước (deploy checklist, PR review, migration) |
| 03 | MCP | Nối agent với Jira/Linear, Slack, database, API nội bộ |
| 04 | Hooks | Script chạy trước/sau mỗi lần gọi tool: chặn lệnh nguy hiểm, format, ghi log audit |
| 05 | Governance | Tool nào được dùng, permission mode, giới hạn chi phí, audit trail (SOC2, GDPR), ranh giới repo/branch/môi trường |

Luồng thực tế: *Jira ticket → đọc codebase → viết code → chạy test → branch + commit → mở PR và **dừng chờ người duyệt***. Anurag nhấn mạnh tầng governance: trước khi agent hoàn tất và tạo pull request, phải có người phê duyệt.

### Ví dụ: tính năng hoàn tiền từng món

![Example: An Itemized Refund Feature](images/slides/05-itemized-refund-example.jpg)

Hãy coi agent như **đồng đội mới ngày đầu đi làm**: biết code, nhưng chưa biết team làm việc ra sao. Bài toán: khách trả $60 cho 3 món, trả lại 1 món, cần hoàn $20.

| Thành phần | Giống như | Team chuẩn bị | Agent làm |
|---|---|---|---|
| MCP | Thông tin đăng nhập | Cho đọc task board | Mở task, đọc yêu cầu |
| CLAUDE.md | Sổ tay của team | Không sửa payment cũ, thêm record mới | Giữ nguyên $60, thêm record −$20 |
| Skill | Checklist | Viết → test → thử double click | Phát hiện double click hoàn tiền 2 lần và sửa |
| Hook | Khóa an toàn | Chặn mọi lệnh xóa payment | Định xóa dữ liệu test thì bị chặn, chuyển sang bản test riêng |
| Governance | Chữ ký của sếp | PR phải có người duyệt | Mở PR rồi chờ |

---

## 2. Chọn model và đọc benchmark

### Model nào cho việc nào?

![But which model should I pick for my task?](images/slides/06-which-model.jpg)

- **Đã biết rõ phải làm gì** ("Nút hoàn tiền hiện sai giá, sửa đi") → Sonnet: nhanh và rẻ hơn.
- **Phải tự tìm ra cần làm gì** ("Khách than hoàn tiền lâu, tìm nguyên nhân và thiết kế lại") → Opus: mạnh hơn khi cần phán đoán.

Anurag kể đến nay chọn model vẫn là việc của người, nhưng AWS (Bedrock) và Microsoft (Azure AI Foundry) đã có **model router**: agent đi qua router, router chọn model hợp nhất cho từng bước, ví dụ vòng viết code dùng Sonnet, vòng viết spec phức tạp dùng Opus.

Một khán giả hỏi có nên dùng model này để kiểm tra model kia không. Anurag trả lời là **có**: mỗi model mang "thiên kiến" riêng, nên để một model khác review sẽ tốt hơn để model tự review. Bản thân ông làm slide bằng Claude rồi nhờ Copilot hoặc GPT góp ý, và thường nhận được phản hồi tốt hơn so với để Claude tự review.

### Benchmark

![Benchmarks - Claude-powered coding agents](images/slides/07-benchmarks.jpg)

Điểm SWE-bench của coding agent chạy bằng Claude tăng từ 33,4% (3/2024) lên 95% (6/2026). Khi model đã đạt khoảng 95%, benchmark mất giá trị: vừa **bão hòa**, vừa bị **nhiễm dữ liệu** (code public trên GitHub có thể đã nằm sẵn trong dữ liệu huấn luyện, *"giống như làm bài thi mà đã xem đáp án"*). SWE-bench Verified bị ngưng từ 9/2026.

![Newer Coding Benchmarks](images/slides/08-newer-benchmarks.jpg)

Benchmark thế hệ mới hỏi những câu khó hơn: AI có **giải được bài toán kỹ thuật** không (SWE-bench Pro), có **hoàn thành cả quy trình** không (Terminal-Bench), và code làm ra có **đủ tốt để merge** không (FrontierCode).

> "The real measure is not how much code AI writes, but how reliably it delivers production-quality software."

### Tổng kết giữa chặng

![What We've Learned So Far](images/slides/09-learned-so-far-1.jpg)

> "In most organizations today, a human is still ultimately responsible for shipping code to production."

Anurag: nếu production hỏng, bạn không thể nói *"tôi không biết, AI làm đấy"*. Người vẫn phải đọc kỹ những gì AI làm: kiểm `CLAUDE.md`, context, acceptance criteria và test case.

---

## 3. Rủi ro của agentic software engineering

![Risks / Challenges with Agentic software engineering](images/slides/10-risks-challenges.jpg)

| Rủi ro | Ý chính (lời Anurag) |
|---|---|
| **Speed gap** | Agent viết nhanh hơn người review. Tính năng dồn đống chờ duyệt thì vẫn không lên production nhanh hơn được |
| **Security gap** | Agent có thể "ảo giác" làm việc khác, hoặc bị prompt injection |
| **Compliance gap** | Nhiều ngành ở Việt Nam yêu cầu dữ liệu không rời khỏi Việt Nam. Ông nhắc AWS có phương án đặt model trong lãnh thổ Việt Nam và không dùng prompt để huấn luyện lại |
| **Cost gap** | Agent chạy vòng lặp hàng giờ, có khi hàng ngày; chưa ai biết chắc nên kiểm soát token ra sao |
| **Comprehension debt** | Code chạy, test pass, nhưng không ai hiểu hết. Ba tháng sau có sự cố gấp mới thấy khổ |
| **Intent debt** | Code cho biết *nó làm gì*, không cho biết *vì sao*. Người mới vào team sẽ rất khó hiểu |

Rủi ro lớn nhất là **Total Cognitive Surrender**: ngừng suy nghĩ và chấp nhận mọi thứ AI nói.

> "Claude says, 'Hey, I think it should be this way,' and it has a long list … we don't have time to read everything, so people say approve."

Anurag cho rằng thói quen này đã bắt đầu xuất hiện ở hầu hết chúng ta. Nếu nó thành bình thường thì rất nguy hiểm, nhất là với phần mềm doanh nghiệp, nơi người ta *"thích sự ổn định và chắc chắn"*.

**Hỏi đáp:** Một khán giả người Đức so sánh việc không đoán được AI tốn bao nhiêu token để đạt mục tiêu với thời Agile ước lượng story point. Anurag đáp: thời gian không còn là "đơn vị tiền tệ" đúng, vì agent có thể làm xong trong vài phút. Hiện chưa ai đoán trước được chi phí; mô hình kinh doanh của các lab cũng dựa trên lượng token khách dùng. Đã có doanh nghiệp nhận hóa đơn AI lớn bất ngờ. Cách làm được lúc này là chia các sáng kiến theo độ phức tạp, giao cho AI những việc ít rủi ro trước.

---

## 4. Session 2: 5 đánh đổi khi làm phần mềm bằng AI

![5 Tensions in AI Led Software Engineering](images/slides/11-session-2-five-tensions.jpg)

### Speed vs. Quality

![Speed vs. Quality](images/slides/12-speed-vs-quality.jpg)

Tuần đầu có thể đóng 50 ticket. Sáu tháng sau, mỗi thay đổi lại làm hỏng thứ khác, và team còn chậm hơn trước khi có AI. Anurag dẫn lời Dex Horthy (HumanLayer): output AI không được review sẽ làm codebase xuống cấp trong vài tháng.

Cách gỡ theo ông nằm ở **outer harness**: *"to a large extent we can control what is generated"*. Ta có thể không đọc hết code, nhưng kiểm soát được những gì agent sinh ra.

### Autonomy vs. Control

![Autonomy vs. Control](images/slides/13-autonomy-vs-control.jpg)

Thang tự chủ đi từ *AI gợi ý, bạn viết* đến *AI tự chạy*. Doanh nghiệp lớn sợ mất kiểm soát nên phần lớn vẫn dừng ở nấc đầu, dùng AI như trợ lý, *"dù năng lực của AI gần như đã có sẵn"*. Tình huống trên slide: 3 giờ sáng, agent đưa lên production một tính năng nhạy cảm về bảo mật mà không ai review, chỉ có test pass. Bạn tự tin tới đâu?

Một khán giả là bác sĩ kiêm chuyên gia tin học y tế góp ý: phải hiểu kiến trúc để chọn cách làm theo từng vùng. Vùng nhạy cảm (y tế, bảo mật) cần kiểm chặt; vùng ít rủi ro (*lịch đi chơi cuối tuần ở Sài Gòn*) thì sai một quán cà phê cũng chẳng sao. Anurag đồng ý: *"there is no one-size-fits-all"*. Vai trò của kỹ sư và tư vấn là xác định guardrail và lằn ranh đỏ khi chia sẻ dữ liệu với AI.

### Generation vs. Verification

![Generation vs. Verification](images/slides/14-generation-vs-verification.jpg)

Sinh code giờ **nhanh và rẻ**, kiểm chứng vẫn **chậm và đắt**. Theo khảo sát Qodo năm 2026, 36% developer cho rằng review code AI tốn thời gian như trước nhưng nặng đầu hơn. Khi một AI làm hết Plan → Code → Test → Review, lỗi nhỏ ở bước đầu sẽ bị chuyền đi và lớn dần. Lời khuyên: **dùng một model khác, với chỉ dẫn và guardrail khác**, để kiểm output.

### Power vs. Safety

![Power vs. Safety](images/slides/15-power-vs-safety.jpg)

Ba mức quyền: tool cố định (an toàn, hạn chế), chạy code trong sandbox (mạnh, có giới hạn), chạy code không sandbox (mạnh, rủi ro). PostHog từng viết 44 tool riêng cho agent, rồi nhận ra cho agent tự viết code trong sandbox hiệu quả hơn. Theo Anurag, ngành bị quản lý chặt nên chọn tool cố định; một trang e-commerce có thể chọn sandbox.

### Productivity vs. Learning

![Productivity vs. Learning](images/slides/16-productivity-vs-learning.jpg)

Kỹ sư học bằng cách làm. Nếu AI làm hết các bậc đầu (viết code, sửa bug, thấy hậu quả), làm sao lên được tới **good judgment**?

Anurag kể trong giờ giải lao có bạn sinh viên hỏi còn nên học sâu OOP, Python, Java không. Quan điểm của ông: thời AI có lợi cho người **generalist** có óc phán đoán tốt và hiểu nghiệp vụ, hơn là chuyên gia một ngôn ngữ. Kiến thức nền vẫn cần, nhưng để **đặc tả và kiểm chứng** việc AI làm.

Thảo luận với khán giả cho nhiều góc nhìn khác nhau:

- Một bạn đi làm trái ngành (từ kinh tế sang) thấy entry-level giờ nên mạnh về **giao tiếp và hiểu nghiệp vụ** để phán xét kết quả AI.
- Khán giả là bác sĩ cho rằng con người cần giỏi **trừu tượng hóa**. Khám bệnh và làm phần mềm giống nhau ở chỗ phân tích vấn đề rồi đưa ra giải pháp, và đó là phần AI còn yếu.
- Một người phản biện: AI vẫn đang được huấn luyện. Rút người khỏi vòng lặp (ví dụ để AI tóm tắt cuộc họp rồi tự nạp lại cho AI) là để AI dạy nhau ra thứ con người không hiểu.
- Một người làm marketing: nếu phụ thuộc AI quá, ta không lớn lên được, thậm chí thành *"cái API nối giữa hai con AI"*. Lời khuyên của chị: phải tò mò, đặt câu hỏi, **đừng tin AI**.

Anurag còn thấy nhiều bạn trẻ quá dựa vào AI vì nghĩ có đường tắt. Theo ông, sự trưởng thành đến từ việc tự làm qua nhiều năm.

> "There is a maturity you get when you do things by yourself over the years."

### Tổng kết Session 2

![What We've Learned So Far — Session 2](images/slides/17-learned-so-far-2.jpg)

> "There is no perfect answer. We have to choose the balance depending on project context."

---

## 5. Software Factory

![Your attention is the limit](images/slides/18-attention-is-the-limit.jpg)

Khi bạn chạy coding agent trên laptop, mọi thứ trừ việc gõ code **vẫn là bạn**: chọn task, xem agent chạy, đọc diff, merge. **Sự chú ý của bạn là giới hạn.**

![Your advantage (moat) is in your factory](images/slides/19-moat-is-your-factory.jpg)

Software factory chuyển phần lớn bước thủ công của con người lên một hạ tầng an toàn và mở rộng được: luật tiếp nhận yêu cầu, workspace cô lập cho từng agent, nhiều agent chạy song song, tự kiểm chứng. Con người chỉ quyết định ở cuối. Trước đây có kỹ sư giỏi là lợi thế. Giờ ai cũng dùng được AI, nên lợi thế nằm ở **cách bạn sản xuất code**, chất lượng code đó và tốc độ đưa tính năng ra thị trường.

Một số ví dụ Anurag đưa ra:

- **Kiểm chứng tự động:** trong 100 thay đổi, có thể 60 cái đã được agent kiểm tới mức người cần, còn 40 cái bị trả về cho agent làm lại trước khi tới tay reviewer.
- **StrongDM** có hai luật: code **không do người viết** và **không do người review**. Người chỉ viết spec và kịch bản ở đầu vào.
- **DurrowJones** vẫn giữ người làm QA ở cuối để soi edge case và *"rainy day scenario"* mà agent bỏ sót.
- **Context graph** giúp agent phản biện yêu cầu. Ví dụ khách đòi "làm trang mật khẩu và quên mật khẩu", nhưng agent biết ứng dụng đã đăng nhập bằng SSO (Microsoft Entra) nên báo lại là không nên làm.

![The Factory We Built at DurrowJones](images/slides/20-factory-at-durrowjones.jpg)

Factory của DurrowJones đã chạy cho một số khách ở châu Âu: *Interview → Triage → **G1** Product owner chọn việc → Plan (reviewer agent kiểm) → Tests Driven → **G2** Architect duyệt plan và test → Build → Review agent → **G3** Developer duyệt PR → UAT → **G4** Product owner nghiệm thu → **G5** Release manager cho lên production.*

> "Agents do the work. A person decides at all five gates."

Anurag thừa nhận quy trình này *"còn xa mới gọi là tự chủ"*, nhưng đã giúp họ giao hàng nhanh hơn trước.

![How much autonomy can a factory have?](images/slides/21-how-much-autonomy.jpg)

Factory tự chủ tới đâu **tùy dự án**. Ứng dụng chuyên ngành (với DurrowJones là nuôi trồng thủy sản, năng lượng), nghiệp vụ phức tạp, quy định chặt thì cần nhiều cổng và nhiều người. E-commerce (sản phẩm, catalog, chiến dịch) thì gần như không cần người trong vòng lặp. Ngân sách của khách cũng là một yếu tố.

> "Start with more gates. Remove one only when you trust the results."

![Software Factory as System to ship software faster](images/slides/22-n-times-faster.jpg)

"N lần nhanh hơn" không có con số chuẩn: có khi gấp 1,5 lần, có khi gấp 10 lần, tùy ràng buộc ngành, sở thích và khẩu vị rủi ro của khách. Anurag kể có những ứng dụng trước đây khách không đủ ngân sách để làm, giờ làm được với một phần nhỏ chi phí.

---

## 6. Thực hành: Knowledge Hub và 3 năng lực (Nhân)

Phần này anh Nhân trình bày bằng tiếng Việt, kể lại cách team DurrowJones áp dụng vào dự án thật cho khách hàng.

### Knowledge Hub (context graph)

![The Knowledge Hub](images/slides/23-knowledge-hub.jpg)

Một repo git chung cho cả người lẫn agent, chia theo lớp: `00-Overview` (glossary, decision log), `01-Analysis` (feature intake, AC), `02-Design` (ADR), `03-Code` (coding standard), `04-Test` (test case, validation), `05-Deployment` (runbook), cộng với `CLAUDE.md` và `.claude/` (skill, command). Mọi quyết định và thảo luận của dự án được lưu và phân tích có cấu trúc. Team gọi nó là **context graph**.

Cách dùng hằng ngày:

- **Mỗi sáng:** mỗi kỹ sư sync hub trước khi mở Claude Code.
- **Mỗi phiên:** agent đọc `CLAUDE.md` và hub trước khi viết bất cứ thứ gì.
- **Mỗi repo:** skill và command dùng chung được chép từ hub sang.
- **Mỗi quyết định:** ghi ngược về hub trước khi kết thúc phiên.

> "Code is produced by agents. Knowledge is engineered by people."

### Một tính năng, năm bước

![One Feature, Five Steps](images/slides/24-one-feature-five-steps.jpg)

*Feature Intake* (người, lệnh `/feature-intake`) → *ADR* (người, `/new-adr`) → *Build* (agent, Claude Code) → *Validation Report* (cả hai, `/validate-implementation`) → *As-built + Runbook* (người, ghi lại phiên làm việc).

Nhân coi **feature intake** là bước quan trọng bậc nhất. Khách thường chỉ nói hai, ba câu kiểu *"tôi muốn tính năng này"*, nên phải hỏi tiếp để lộ ra edge case và câu hỏi còn bỏ ngỏ rồi mới viết acceptance criteria. Với bài toán hoàn tiền, có 4 AC:

1. Hoàn đúng giá món hàng.
2. Bấm đúp nút hoàn tiền chỉ hoàn một lần.
3. Không bao giờ hoàn nhiều hơn số đã trả.
4. Hoàn theo số tiền khách **thực trả**.

AC-03 và AC-04 nghe giống nhau, nhưng gắn với hai use case khác hẳn nhau. Thiếu một trong hai là hệ thống chạy khác, vì AI sinh test case và thiết kế giải pháp dựa trên chính các AC này.

> "Four of the five steps are engineering work. Only one is code generation."

### Năng lực 1: Systems Thinking

![Systems Thinking](images/slides/25-systems-thinking.jpg)

Hiểu model, dữ liệu, hạ tầng và logic nghiệp vụ tương tác với nhau thế nào. Một thao tác hoàn $20 đụng tới payment provider (có hoàn một phần được không?), kho (món hàng có về kho không?), sổ cái (sửa payment cũ hay thêm record mới?) và thông báo (báo ai, khi nào?).

Nhân phân biệt hai loại tài liệu:

- **AC trả lời *What*:** khách muốn gì.
- **ADR (Architecture Decision Record) trả lời *How* và *Why*:** làm thế nào, và vì sao chọn cách này mà không chọn cách khác.

Cùng một vấn đề có nhiều giải pháp, nên mỗi giải pháp AI đề xuất phải được đối chiếu với các ADR và AC đã có. Ví dụ ADR: *mỗi lần hoàn tiền là một record mới trong sổ cái, không bao giờ sửa record cũ*.

![Write the ADR](images/slides/26-write-the-adr.jpg)

Bài tập tại chỗ: payment provider không hoàn được một phần. Khách trả $60 và trả lại món $20. Chọn A (hoàn đủ $60 rồi charge lại $40), B (tặng $20 store credit) hay C (không cho hoàn một phần)? Viết lý do trong một câu, và câu đó chính là ADR. Vì yêu cầu đã nằm trong context graph, AI đủ ngữ cảnh để chỉ ra mỗi phương án vi phạm AC nào.

### Năng lực 2: Engineering Judgement

![Engineering Judgement](images/slides/27-engineering-judgement.jpg)

Agent trả về code kèm 12 test, tất cả xanh. Ai dám ship? Validation report cho thấy mới **2/4 AC được chứng minh → BLOCKED**. Đơn có giảm giá 10% (khách trả $54) đáng lẽ hoàn $18 nhưng hệ thống hoàn $20, và trường hợp này chưa từng được test. Test xanh chưa có nghĩa là xong, khi chưa chứng minh được mọi AC.

### Năng lực 3: System Ownership

![System Ownership](images/slides/28-system-ownership.jpg)

2 giờ sáng, khách báo hoàn tiền sai, còn người viết code đang ngủ. Hệ thống phải tự giải thích được bằng ba thứ:

- **As-built note:** cái gì thực sự đã ship, kèm commit.
- **Decision log:** vì sao nó chạy như vậy.
- **Runbook:** sửa ngay thế nào. Đảo một lần hoàn sai bằng một record bù, không bao giờ xóa record.

Quy ước của team: một task chỉ xong khi as-built note ghi lại commit, và mỗi phiên làm việc kết thúc bằng việc ghi quyết định về hub.

> "Ownership means the system can explain itself — without its author."

![Three Capabilities That Matter](images/slides/29-three-capabilities.jpg)

> "Automation changes where engineering effort is applied — it does not eliminate the need for engineering itself."

### Một ngày của team AI-native

![A Day in an AI-Native Team](images/slides/30-day-in-ai-native-team.jpg)

| Bước | Ai làm | Thời gian | Việc |
|---|---|---|---|
| 1. Sync the hub | Người | 1 phút | Kéo luật, ADR, skill mới nhất |
| 2. Specify | Người | 5 phút | Kiểm requirement, viết prompt |
| 3. Implement | Agent | 10–30 phút | Đọc hub, viết code và test |
| 4. Review | Người | 10–20 phút | Mọi AC đã làm và đã test |
| 5. Correct | Agent | khi cần | Sửa những gì review tìm ra |
| 6. Pull request + CI | Cả hai | tự động | Chạy test, kỹ sư thứ hai duyệt |
| 7. Merge + deploy | Người | 2 phút | Squash merge, chạy pipeline |
| 8. Capture | Cả hai | 5 phút | Ghi quyết định về hub |

> "If you find yourself writing source code, stop — write a correction prompt."

### Học thế nào bây giờ

![How You Learn Now](images/slides/31-how-you-learn-now.jpg)

Việc gõ code từ ticket đang co lại, và chỗ học chuyển sang các bước xung quanh nó. Junior học bằng cách:

- **viết** acceptance criteria;
- **soạn** ADR kèm lý do;
- **đọc** validation report và chặn một bản phát hành lỗi;
- **giữ** một runbook.

Ở team DurrowJones, người mới học dự án bằng cách đọc hub: glossary, ADR, decision log.

Có thể bắt đầu ngay tuần này với knowledge hub của riêng mình gồm ba file:

- `CLAUDE.md`: luật agent đọc đầu tiên.
- `decisions.md`: mỗi quyết định một dòng, kèm lý do.
- `checklist.md`: mỗi requirement có một test chứng minh.

> "You learn by owning the decisions, not by typing faster."

### Hỏi đáp với Nhân

- **Lưu context graph sao cho hiệu quả?** Team dùng **Obsidian**. "Hiệu quả" gồm hai ý:
  - *Đúng:* tài liệu luôn cập nhật.
  - *Gọn:* tài liệu không còn dùng sau 2–3 tháng thì bỏ hoặc thay.

  Khi thêm tài liệu mới, AI đi theo đồ thị để tìm tài liệu liên quan và gắn quan hệ. Ví dụ tính năng kho sẽ liên quan tới mua hàng, đặt hàng, tích điểm. Khi một người merge tài liệu riêng của họ vào graph chung, hệ thống kiểm tra xem có ghi đè cái cũ không và bản nào mới hơn. Không gộp được thì tạo một **open question** gắn mức độ (đỏ là phải xử lý ngay). Nhân nói với cách làm này, câu trả lời đều truy được về record trong tài liệu nên gần như không còn ảo giác.
- **Hỏi lại cùng câu, AI lần nào cũng báo thiếu một quan hệ khác?** Không bị, vì luồng là requirement → AC → ADR. Người chọn một trong các giải pháp AI đưa ra, trả lời hết câu hỏi follow-up, rồi mọi quyết định (kể cả data model) được lưu thành node trong graph. Lần sau AI trỏ thẳng vào đó.
- **Sao lưu thiết kế bằng văn bản mà không dùng UML hay BPMN?** Team vẫn có sơ đồ, dùng **C4 model** để nhìn từ trên xuống: context → container → component → code.

  ![The C4 Model](images/slides/33-c4-model.jpg)

- **Phần implement chạy agent thế nào?** Khi ADR xong, phần design sinh ra **work breakdown**: danh sách task theo từng repo (frontend, backend, infra), kèm độ ưu tiên và dependency. Trước đây với tính năng rắc rối, Nhân phải kiểm từng đoạn. Giờ requirement đã tốt, anh giao nguyên danh sách task cho Claude Code, và các agent backend, frontend tự nhận task, nhắn cho nhau khi xong phần phụ thuộc. Gặp tình huống requirement chưa nói tới, agent vẫn đánh dấu xong task nhưng để lại feedback. Cuối cùng một đội agent test kiểm lại test case và các feedback đó; cái nào **critical** mới gọi người vào review.

### Kết

![The engineer of tomorrow](images/slides/32-engineer-of-tomorrow.jpg)

> "The engineer of tomorrow may spend less time writing code and more time deciding what should be built, directing how it is built, and taking responsibility for what gets delivered."

Anurag cho biết DurrowJones dự định tổ chức khoảng một buổi mỗi tháng để đi sâu hơn về software factory, và mời những ai quan tâm cùng tham gia.

---

## 7. Điều mình mang về

- **Viết code không còn là phần khó; phần khó là đặc tả và kiểm chứng.** Bốn trên năm bước của một tính năng là việc kỹ thuật: hỏi cho ra yêu cầu, viết AC, ra quyết định (ADR), đọc validation report. Chỉ một bước là sinh code.
- **Test xanh chưa phải là xong.** Phải chứng minh được từng AC, và nên để một model khác, hoặc một người khác, kiểm output.
- **Ghi lại *vì sao*, không chỉ *làm gì*.** ADR, decision log, as-built note và runbook là cách trả "intent debt" và "comprehension debt", để hệ thống tự giải thích được khi tác giả vắng mặt.
- **Bắt đầu với nhiều cổng duyệt, chỉ bỏ bớt khi đã tin kết quả.** Mức tự chủ của agent tùy ngành, tùy rủi ro, tùy ngân sách của khách.
- **Cảnh giác với "cognitive surrender".** Đừng bấm approve khi chưa đọc. Đọc, đặt câu hỏi, và đừng tin AI mặc định.
- **Người mới học bằng cách sở hữu quyết định, không phải bằng cách gõ nhanh hơn.** Có thể bắt đầu ngay với `CLAUDE.md`, `decisions.md` và `checklist.md` cho dự án của chính mình.

# Tohru — Triết lý sản phẩm & Hướng dẫn phát triển

[English](product-guidelines.md) · [Tiếng Việt](product-guidelines.vi.md)

Bản tiếng Việt là nguồn ban đầu, dùng để đối chiếu với bản tiếng Anh (tài liệu
mặc định).

## 1. Tầm nhìn sản phẩm

Tohru hướng tới việc trở thành một không gian để ghi lại và quản lý các dự định,
công việc cùng thông tin mà người dùng muốn lưu giữ để có thể hành động khi cần.

Tohru không đặt mục tiêu trở thành một hệ thống quản lý công việc phức tạp với
nhiều quy trình, metadata và cơ chế lập kế hoạch bắt buộc.

Thay vào đó, Tohru tập trung vào ba giá trị:

- Ghi lại nhanh chóng những gì người dùng không muốn quên.
- Cho phép nội dung phát triển và được tổ chức dần theo nhu cầu thực tế.
- Đảm bảo dữ liệu luôn thuộc quyền kiểm soát của người dùng, không phụ thuộc vào
  ứng dụng.

**Triết lý cốt lõi: Ghi lại trước. Sắp xếp một cách tự nhiên.
Làm chủ dữ liệu của bạn.**

(*Capture first. Organize naturally. Own your data.*)

## 2. Nguyên tắc cốt lõi của sản phẩm

### 2.1. Ghi lại trước khi tổ chức

Ghi lại phải dễ dàng hơn việc tổ chức.

Khi một ý định xuất hiện, người dùng nên có thể lưu lại ngay mà không cần suy
nghĩ trước về:

- Nó thuộc dự án nào.
- Nó có mức ưu tiên như thế nào.
- Khi nào phải hoàn thành.
- Nó cần những tag nào.
- Nó thuộc quy trình quản lý nào.

Một task có thể bắt đầu chỉ bằng một tiêu đề ngắn.

Người dùng có thể bổ sung mô tả, ngữ cảnh, checklist hoặc phân loại sau đó.

**Hướng dẫn phát triển:**

- Giảm số trường bắt buộc khi tạo task.
- Ưu tiên nhập liệu trực tiếp, ít bước.
- Không yêu cầu phân loại trước khi lưu.
- Hỗ trợ ghi nhận từ nhiều ngữ cảnh, bao gồm khi người dùng đang sử dụng ứng
  dụng khác.
- Không làm gián đoạn dòng suy nghĩ chỉ để hoàn thiện metadata.

### 2.2. Chỉ tạo cấu trúc khi cần

Cấu trúc tổ chức nên phát triển từ nhu cầu thực tế, không phải từ một hệ thống
phân loại được thiết lập trước.

Tohru sử dụng mô hình:

`Group → Topic → Task`

Group đại diện cho phạm vi công việc lớn. Topic đại diện cho chủ đề cụ thể bên
trong Group. Task là đơn vị nội dung và hành động.

Một task không bắt buộc phải thuộc Group hoặc Topic.

Không cần tạo cấu trúc trước khi có nội dung cần tổ chức.

**Hướng dẫn phát triển:**

- Cho phép task tồn tại độc lập.
- Cho phép tạo Group và Topic từ quá trình sử dụng.
- Không ép người dùng xây dựng hệ thống phân cấp dự án.
- Giữ cấu trúc đơn giản và dễ hiểu.
- Chỉ bổ sung cấp độ tổ chức mới khi có nhu cầu thực sự rõ ràng.

### 2.3. Task là đơn vị ý định linh hoạt

Task không nhất thiết phải là một công việc có deadline hoặc quy trình thực hiện
rõ ràng.

Nó có thể là:

- Một hành động đơn giản cần nhớ.
- Một việc cần kiểm tra.
- Một ý tưởng muốn thử nghiệm.
- Một điều cần tìm hiểu.
- Một dự định chưa xác định cách thực hiện.
- Một công việc có thể phát triển thành nội dung phức tạp hơn.

Một task có thể luôn chỉ là một dòng ngắn. Nó cũng có thể phát triển thành một
tài liệu Markdown với mô tả, checklist, liên kết và nhiều ngữ cảnh.

Không nên buộc mọi task phải trở thành dự án hoặc tài liệu dài.

**Hướng dẫn phát triển:**

- Giữ task đơn giản khi nội dung đơn giản.
- Cho phép mở rộng nội dung khi cần.
- Không áp đặt cấu trúc phức tạp lên task nhỏ.
- Hỗ trợ Markdown như một phương tiện biểu đạt tự nhiên.
- Phân biệt trạng thái hoàn thành của task với trạng thái checklist bên trong nội
  dung.

### 2.4. Filesystem là nền tảng

Dữ liệu của Tohru là các file Markdown được tổ chức trong filesystem và quản lý
bằng Git.

Ứng dụng không nên là nơi duy nhất có thể đọc, chỉnh sửa hoặc diễn giải dữ liệu.

Cấu trúc trong ứng dụng phải phản ánh cấu trúc dữ liệu bên ngoài.

| Trong ứng dụng | Trong filesystem                        |
| -------------- | --------------------------------------- |
| Group          | Thư mục                                 |
| Topic          | Thư mục con                             |
| Task           | Tệp Markdown                            |
| Done           | `_done/`                                |
| Archived       | `_archived/`                            |
| Manual order   | `_order.json`                           |
| Task content   | Nội dung Markdown                       |
| Task identity  | Stable ID trong frontmatter và filename |

**Hướng dẫn phát triển:**

- Ưu tiên định dạng file mở và phổ biến.
- Dữ liệu phải đọc được bằng công cụ bên ngoài.
- Không phụ thuộc vào database độc quyền để diễn giải nội dung task.
- Hạn chế metadata riêng chỉ có ứng dụng hiểu.
- Giữ cấu trúc thư mục dễ dự đoán.
- Đảm bảo các thao tác trong app có ý nghĩa tương ứng trong filesystem.
- Không làm mất dữ liệu khi người dùng chuyển sang công cụ khác.

### 2.5. Người dùng sở hữu dữ liệu

Dữ liệu là của người dùng, không phải của dịch vụ.

Tohru đóng vai trò là công cụ tương tác với dữ liệu, không phải nền tảng sở hữu
dữ liệu.

Git được sử dụng để lưu lịch sử thay đổi, sao lưu và đồng bộ giữa các thiết bị.

**Hướng dẫn phát triển:**

- Không yêu cầu tài khoản hoặc server độc quyền để truy cập dữ liệu.
- Không khóa dữ liệu vào một định dạng riêng.
- Không tự động fetch, pull hoặc push khi người dùng chưa yêu cầu. Commit local
  khi lưu task là cơ chế bảo toàn dữ liệu, không phải đồng bộ mạng.
- Giữ quyền kiểm soát commit, fetch, pull, push và xử lý conflict.
- Không âm thầm ghi đè hoặc loại bỏ thay đổi của người dùng.
- Ưu tiên khả năng khôi phục và tính minh bạch của dữ liệu.

### 2.6. Ứng dụng là lớp hiển thị trên tệp của người dùng

Tohru nên được xem là một giao diện thuận tiện để tương tác với kho dữ liệu, thay
vì một hệ thống tách biệt khỏi filesystem.

Người dùng có thể thao tác với cùng dữ liệu thông qua Tohru, Markdown editor,
file manager hoặc Git client.

**Hướng dẫn phát triển:**

- Giữ cách tổ chức bên trong app nhất quán với filesystem.
- Không tạo ra những khái niệm tổ chức không thể biểu diễn bên ngoài ứng dụng nếu
  không có lý do rõ ràng.
- Hỗ trợ chỉnh sửa dữ liệu bên ngoài.
- Xử lý thay đổi bên ngoài một cách an toàn.
- Phát hiện những dữ liệu không hợp lệ và tránh tự ý di chuyển hoặc xóa chúng.
- Tài liệu hóa cấu trúc file và quy ước dữ liệu.

## 3. Nguyên tắc tương tác và trải nghiệm

### 3.1. Giảm tối đa ma sát

Mọi thao tác ghi nhận nên có ít bước nhất có thể.

Ưu tiên:

- Quick Add (thêm nhanh).
- Quick Task Overlay (lớp phủ nhiệm vụ nhanh).
- Tự động lưu bản nháp.
- Nhập tiêu đề trước, mô tả sau.
- Thao tác trực tiếp trên danh sách task.

Không biến việc tạo task thành một quy trình điền biểu mẫu.

### 3.2. Tổ chức dần

Người dùng có thể tổ chức dữ liệu dần dần.

Một task có thể đi qua quá trình:

`Ghi nhận → Bổ sung ngữ cảnh → Tổ chức → Hành động → Hoàn thành`

Nhưng đây không phải workflow bắt buộc.

Người dùng có thể bỏ qua bất kỳ bước nào. Một task được ghi nhận có thể được hoàn
thành ngay mà không cần phân loại hoặc bổ sung thông tin.

### 3.3. Linh hoạt, không áp đặt quy trình

Tohru không nên áp đặt một phương pháp quản lý công việc cụ thể.

Người dùng có thể sử dụng Tohru theo cách riêng:

- Capture-first (ghi lại trước).
- Personal task management (quản lý nhiệm vụ cá nhân).
- Một phần của GTD.
- Quản lý công việc cá nhân theo PARA.
- Just-in-time task management (quản lý nhiệm vụ đúng lúc).
- Ghi lại những dự định chưa rõ cách thực hiện.

Tohru cung cấp cấu trúc nền tảng, không bắt người dùng phải tuân theo một phương
pháp luận.

### 3.4. Tương tác nhẹ nhàng và dễ đoán

Giao diện nên ưu tiên sự rõ ràng và khả năng dự đoán.

- Không thêm cảnh báo hoặc thông báo không cần thiết.
- Không biến mọi task thành một vấn đề cần tối ưu.
- Không thúc ép người dùng liên tục cập nhật trạng thái.
- Không tạo áp lực hoàn thành thông qua gamification không cần thiết.
- Ưu tiên thao tác trực tiếp và phản hồi dễ hiểu.

## 4. Nguyên tắc tổ chức

### 4.1. Giữ cấu trúc nông

Cấu trúc mặc định nên duy trì:

`Group → Topic → Task`

Không mở rộng thành nhiều tầng thư mục tùy ý nếu chưa có nhu cầu rõ ràng.

Cấu trúc nông giúp người dùng dễ hiểu, dễ duyệt và dễ quản lý bên ngoài ứng dụng.

### 4.2. Tránh metadata bắt buộc

Không bắt buộc các thuộc tính như:

- Priority.
- Deadline.
- Reminder.
- Tags.
- Context.
- Project.

Metadata kỹ thuật tối thiểu để định danh và sắp xếp (`id`, `title`, `created`,
`updated`) là bắt buộc. Các thuộc tính quản lý công việc như priority, deadline
hay tag thì không.

Chỉ bổ sung những thuộc tính thực sự giúp ích cho trải nghiệm cốt lõi.

Mọi metadata mới cần được đánh giá về chi phí nhập liệu, khả năng biểu diễn trong
Markdown và tính tương thích với công cụ bên ngoài.

### 4.3. Giữ task đơn giản

Không tạo ra các khái niệm phụ như subtask, project hoặc workflow chỉ để làm cho
hệ thống có vẻ đầy đủ hơn.

Nếu người dùng chỉ cần ghi:

`Mua cà phê`

thì task đó nên tiếp tục đơn giản như vậy.

## 5. Nguyên tắc phát triển kỹ thuật

### 5.1. Ưu tiên toàn vẹn dữ liệu

Tính đúng đắn của dữ liệu quan trọng hơn sự tiện lợi ngắn hạn.

- ID task ổn định.
- Đường dẫn file có quy ước rõ ràng.
- Frontmatter nhất quán.
- Relative link được duy trì khi di chuyển task.
- Không ghi đè thay đổi bên ngoài một cách âm thầm.
- Khi buộc phải xử lý dữ liệu trùng hoặc không hợp lệ, ưu tiên giữ bản mới nhất
  và tránh xóa dữ liệu khi chưa xác định được bản đúng.
- Có cơ chế phát hiện và xử lý dữ liệu không hợp lệ.

### 5.2. Tương thích filesystem

Mọi thay đổi về cấu trúc dữ liệu cần xem xét:

- Khả năng đọc bằng Markdown editor.
- Khả năng quản lý bằng file manager.
- Khả năng version control bằng Git.
- Khả năng tương thích với dữ liệu cũ.
- Khả năng phục hồi khi người dùng chỉnh sửa thủ công.

### 5.3. Đồng bộ tường minh

Đồng bộ phải minh bạch và do người dùng kiểm soát.

- Không tự động push hoặc pull trong nền.
- Hiển thị rõ thay đổi cần đồng bộ.
- Không thực hiện thao tác phá hủy dữ liệu khi chưa có cơ chế bảo vệ.
- Conflict phải được giải quyết rõ ràng.
- Giữ lại dữ liệu của cả hai phía khi xảy ra xung đột.

### 5.4. Tiến hóa từng bước

Ưu tiên cải tiến từng bước thay vì liên tục mở rộng hệ thống.

Mỗi thay đổi cần giữ khả năng tương thích với kho dữ liệu hiện tại hoặc có phương
án migration rõ ràng.

## 6. Khung đánh giá tính năng

Trước khi phát triển một tính năng mới, cần đánh giá các câu hỏi sau:

1. Tính năng này có giúp người dùng ghi lại hoặc tìm lại dự định dễ dàng hơn
   không?
2. Nó có làm tăng số thao tác hoặc quyết định bắt buộc không?
3. Nó có yêu cầu người dùng tổ chức dữ liệu trước khi sử dụng không?
4. Nó có làm cấu trúc dữ liệu phức tạp hơn không?
5. Nó có thể biểu diễn và quản lý bên ngoài Tohru không?
6. Nó có làm tăng sự phụ thuộc vào ứng dụng hoặc dịch vụ độc quyền không?
7. Nó có giải quyết một nhu cầu thực tế hay chỉ bổ sung tính năng để bắt kịp các
   ứng dụng khác?

Một tính năng nên được ưu tiên khi nó cải thiện trải nghiệm cốt lõi mà không làm
suy yếu các nguyên tắc nền tảng.

### Mức ưu tiên tính năng

#### **Cốt lõi**

- Ghi lại nhanh.
- Soạn Markdown.
- Tổ chức Group / Topic.
- Tìm kiếm.
- Đã xong / Lưu trữ.
- Lưu trữ dựa trên tệp.
- Đồng bộ Git.
- Toàn vẹn dữ liệu.

#### **Hỗ trợ**

- Điều hướng tốt hơn.
- Tìm nhiệm vụ tốt hơn.
- Cải thiện Markdown.
- Tương thích chỉnh sửa bên ngoài.
- Thao tác hàng loạt nhanh hơn.
- Nhắc nhở tuỳ chọn khi nhu cầu thực tế chứng minh cần thiết.

#### **Cân nhắc kỹ**

- Quản lý dự án phức tạp.
- Nhiều trường metadata bắt buộc.
- Cây thư mục sâu.
- Lập lịch tự động.
- Hệ thống cộng tác nhóm.
- Tính năng cần hạ tầng cloud độc quyền.

Những tính năng trong nhóm cuối không bị cấm tuyệt đối, nhưng cần chứng minh rõ
giá trị và mức độ phù hợp với định hướng sản phẩm.

## 7. Điều không hướng đến

Tohru không hướng đến việc trở thành:

- Một hệ thống quản lý dự án doanh nghiệp.
- Một công cụ lập lịch và quản lý thời gian toàn diện.
- Một nền tảng cộng tác nhóm.
- Một cơ sở dữ liệu ghi chú đa chiều.
- Một hệ thống productivity áp đặt workflow.
- Một dịch vụ cloud nơi dữ liệu chỉ có thể truy cập thông qua ứng dụng.

Tohru có thể hỗ trợ một phần nhu cầu của những lĩnh vực này, nhưng không nên đánh
đổi bản sắc cốt lõi để cạnh tranh trực tiếp với chúng.

## 8. Nguyên tắc ra quyết định sản phẩm

Khi có xung đột giữa hai lựa chọn thiết kế, hãy ưu tiên theo thứ tự:

1. Sở hữu và toàn vẹn dữ liệu.
2. Dễ ghi lại.
3. Đơn giản trong tổ chức.
4. Tương thích filesystem.
5. Tương tác dễ đoán.
6. Năng lực năng suất bổ sung.

Không phải tính năng nào hữu ích cũng phù hợp để đưa vào Tohru.

Một tính năng tốt không chỉ cần giải quyết được vấn đề, mà còn phải giải quyết
vấn đề theo cách phù hợp với triết lý của sản phẩm.

## 9. Triết lý sản phẩm trong một câu

**Tohru là trình quản lý nhiệm vụ nhẹ, dựa trên tệp, giúp mọi người ghi nhận ý
định với ít ma sát nhất, tổ chức chúng một cách tự nhiên theo thời gian và giữ
quyền sở hữu hoàn toàn dữ liệu của mình.**

*Tohru is a lightweight, file-based task manager that helps people capture
intentions with minimal friction, organize them naturally over time, and retain
complete ownership of their data.*

Tohru không yêu cầu người dùng phải biết trước cách tổ chức cuộc sống và công
việc của mình.

Họ chỉ cần ghi lại điều quan trọng. Cấu trúc có thể hình thành sau đó, khi nhu
cầu xuất hiện.

Ứng dụng nên giúp việc làm việc với dữ liệu cá nhân trở nên dễ dàng hơn, mà
không làm dữ liệu phụ thuộc vào ứng dụng.

Giấy phép: [CC BY-SA 4.0](../LICENSE).

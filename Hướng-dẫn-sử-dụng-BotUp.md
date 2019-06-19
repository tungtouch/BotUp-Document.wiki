Chào mừng bạn đến với BotUp.

### 1. Phiên bản hiện tại có gì, làm được gì?
=> Phiên bản hiện tại của BotUp:

* `Phù hợp`: Với những bạn làm Marketing, với việc tạo Form thu Lead trên Chatbot và tích hợp Pixel (Để tạo chuyển đổi) đồng thời tích hợp Chatbot để tương tác với người dùng. Giai đoạn này bạn sẽ cần tự thiết kế nhiều hơn.

* `Sẽ chưa phù hợp` : Với những bạn cần tạo ra ứng dụng có các tính năng cao cấp hoặc đáp ứng các khả năng phức tạp. Hoặc bạn cần có sẵn các giao diện mẫu để tái sử dụng.

### 2. Lộ trình (Roadmap)

### 3. Khái niệm về Platform BotUp:

#### 3.1 Thành phần App (**Block**)
* `Block` gồm những thành phần nhỏ tạo dựng ra 1 App như: Text, Input(ô nhập), Button (nút bấm)..

#### 3.2 Lưu trữ dữ liệu (**Model**)
* `Model` là nơi lưu trữ các dữ liệu của người dùng tương tác hoặc dữ liệu của App. Cách sử dụng ấn `{{` để gọi tên biến dữ liệu sau khi tạo.

* Ví dụ : Khi người dùng chọn 1 sản phẩm Iphone bạn cần lưu lại thông tin Iphone để đến màn hình giao hàng bạn sẽ hiển thị thông tin sản phẩm Iphone mà khách hàng đã chọn.

#### 3.3 Kết nối API (**API**)
* `API` là cách thức kết nối với máy chủ để lấy xuống/đẩy lên các dữ liệu của ứng dụng.

* Ví dụ : Trước khi hiện giao diện giao hàng bạn sẽ cần lấy xuống thông tin "Tỉnh / Thành phố", quận huyện để người dùng lựa chọn.

#### 3.4 Hành động (**Action**)
* `Action` là một kịch bản giúp bạn thực hiện các hành động tuần tự khi người dùng click vào một nút bấm hoặc bất kỳ block nào.

* Ví dụ : Khi người dùng điền Form và ấn nút "Xác nhận" thì tiến hành thực hiện các hành động sau: 1. Tracking Facebook (đưa vào Lead)  -> 2. Gửi dữ liệu về Google Sheet -> 3. Gửi tiếp dữ liệu về máy bán hàng qua API -> 4. Chuyển sang trang "Cảm ơn" người dùng đã đăng ký. -> 5. Sau đó tắt cửa sổ của Messenger.

#### 3.5 Điều kiện hiện Block (**Condition**)
* `Condition` giúp một block được hiện hoặc ẩn đi trên App thông qua Model. 

* Ví dụ : Model `first_name` là "Tùng", bạn chỉ muốn hiện nút "Xác nhận" với những ai có "first_name" là "Tùng".)

#### 4. Hướng dẫn "Tạo Form thu Lead với Google Sheet".

#### 5. Hướng dẫn "Tích hợp Chatbot qua API".

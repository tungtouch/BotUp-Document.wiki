Chào mừng bạn đến với BotUp.

![](https://i.imgur.com/AD2Yvr0.png)

### 1. Phiên bản hiện tại có gì, làm được gì?
=> Phiên bản hiện tại của BotUp:

* `Phù hợp`: Với những bạn làm Marketing, với việc tạo Form thu Lead trên Chatbot và tích hợp Facebook Pixel (tạo chuyển đổi) đồng thời tích hợp Chatbot Messenger để tương tác với người dùng. Giai đoạn này bạn sẽ cần tự thiết kế nhiều hơn.

* `Sẽ chưa phù hợp` : Với những bạn muốn tạo ra ứng dụng có các tính năng cao cấp, hiệu ứng phong phú, các chức năng phức tạp... Hoặc bạn cần có sẵn các giao diện mẫu để tái sử dụng. (Thời gian từ 06/07 ~ 15/07 đáp ứng được nhu cầu này của bạn)

### 2. Lộ trình ngắn hạn (Roadmap)

* 20/06 : Khởi động phiên bản đầu tiên 1.0 (Beta)

* 06/07 : Hoàn tất phiên bản 1.0 (Release). (Hoàn thiện các Bugs phát sinh, ra mắt Template với các giao diện được thiết kế sẵn, bổ sung các Blocks). Hỗ trợ đa ngôn ngữ (Tiếng việt, English)

* 15/07 : Bổ sung một số chức năng cao cấp để hỗ trợ xây dựng ứng dụng chuyên nghiệp. Tích hợp Zalo tại Việt Nam.

* 25/07 : Ra mắt Marketplace - BotUp Community (Creator/Developer), cùng cộng đồng cùng xây dựng ứng dụng, giao diện...

### 3. Chức năng

* Base 
- [x] Model
- [x] API
- [x] Tracking
- [x] Function

* Action
- [x] Link 
- [x] Phone
- [x] Email
- [x] Page
- [x] Position
- [x] API
- [x] Model
- [x] Tracking
- [x] Function
- [x] Google Form

* Block:
- [x] Column
- [x] Text 
- [x] Button
- [x] Image
- [x] Video
- [x] Input
- [x] Textarea
- [x] Checkbox
- [x] Radio
- [ ] Select
- [ ] List 
- [ ] Group Button 
- [ ] Range
- [ ] Slider
- [ ] Go back
- [ ] LightBox

* Advance 
- [ ] Template
- [ ] Marketplace 
- [ ] Multi Language
- [ ] Animation
 
### 4. Khái niệm về Platform BotUp:

#### Thành phần App (**Block**)
* `Block` gồm những thành phần nhỏ tạo dựng ra 1 App như: Text, Input(ô nhập), Button (nút bấm)..

#### Lưu trữ dữ liệu (**Model**)
* `Model` là nơi lưu trữ các dữ liệu của người dùng tương tác hoặc dữ liệu của App. Cách sử dụng ấn `{` để gọi tên biến dữ liệu sau khi tạo.

* Ví dụ : Khi người dùng chọn 1 sản phẩm Iphone bạn cần lưu lại thông tin Iphone để đến màn hình giao hàng bạn sẽ hiển thị thông tin sản phẩm Iphone mà khách hàng đã chọn.

#### Kết nối API (**API**)
* `API` là cách thức kết nối với máy chủ để lấy xuống/đẩy lên các dữ liệu của ứng dụng.

* Ví dụ : Trước khi hiện giao diện giao hàng bạn sẽ cần lấy xuống thông tin "Tỉnh / Thành phố", quận huyện để người dùng lựa chọn.

#### Hành động (**Action**)
* `Action` là một kịch bản giúp bạn thực hiện các hành động tuần tự khi người dùng click vào một nút bấm hoặc bất kỳ block nào.

* Ví dụ : Khi người dùng điền Form và ấn nút "Xác nhận" thì tiến hành thực hiện các hành động sau: 1. Tracking Facebook (đưa vào Lead)  -> 2. Gửi dữ liệu về Google Sheet -> 3. Gửi tiếp dữ liệu về máy bán hàng qua API -> 4. Chuyển sang trang "Cảm ơn" người dùng đã đăng ký. -> 5. Sau đó tắt cửa sổ của Messenger.

#### Điều kiện hiện Block (**Condition**)
* `Condition` giúp một block được hiện hoặc ẩn đi trên App thông qua Model. 

* Ví dụ : Model `first_name` là "Tùng", bạn chỉ muốn hiện nút "Xác nhận" với những ai có `first_name` là "Tùng".

### 5. Hướng dẫn "Tạo Form thu Lead với Google Sheet".

### 6. Hướng dẫn "Tích hợp Facebook Pixel và sử dụng".

### 7. Hướng dẫn "Tích hợp Chatbot qua API".

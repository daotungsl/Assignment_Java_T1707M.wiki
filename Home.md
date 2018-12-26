3.1 User accounts
3.1.1 Khách hàng mua vé, hay trong bài sẽ được gọi là user, sẽ được cho 3 lựa chọn bởi hệ thống đặt vé, đây là bước tương tác đầu giữa user và hệ thống. User sẽ được chọn 1 trong 3 lựa chọn này, và lựa chọn của user sẽ dc quản lý bởi quyền của user (registered user hoặc guest) hoặc user muốn check số vé còn , đặt vé hoặc mua vé. Định nghĩa của registered user và guest ở bên dưới.
3.1.1.1 User khi đã bay 1 lần với hãng sẽ được cho 1 user id và 1 password. Thông tin của user sẽ được lưu tại database “DB-user”. Thông tin của user trong suốt văn bản này sẽ được gọi là profile. User khi có profile trong DB-user sẽ được gọi là registered user. 1 registered user sẽ được quyền check số vé còn cũng như có thể đặt và mua vé bằng cách đăng nhập vào hệ thống.
3.1.1.2 1 user mới sẽ phải :
a) Đăng ký vào hệ thống bằng cách cung cấp thông tin cá nhân hoặc
b) Đăng nhập vào hệ thống dưới quyền guest.
Trong trường hợp a, user mới sẽ trở thành registered user.
Trong trường hợp b,user vẫn chỉ là guest mà thôi :v.
1 guest thì chỉ có thể check số vé còn và không thể đặt hoặc mua vé. Nhưng nếu registered user muốn thì cũng có thể trở thành guest và chỉ check số vé còn. “Số vé còn” ở đây ám chỉ về lịch trình chuyến bay , giá của vé và vé có ưu đãi. Hệ thống sẽ cho phép user thoát khỏi hệ thống trong bất cứ giai đoạn nào nêu trên.

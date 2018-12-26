
3.1 User accounts
3.1.1 Khách hàng mua vé, hay trong bài sẽ được gọi là user, sẽ được cho 3 lựa chọn bởi hệ thống đặt vé, đây là bước tương tác đầu giữa user và hệ thống. User sẽ được chọn 1 trong 3 lựa chọn này, và lựa chọn của user sẽ dc quản lý bởi quyền của user (registered user hoặc guest) hoặc user muốn check số vé còn , đặt vé hoặc mua vé. Định nghĩa của registered user và guest ở bên dưới.
3.1.1.1 User khi đã bay 1 lần với hãng sẽ được cho 1 user id và 1 password. Thông tin của user sẽ được lưu tại database “DB-user”. Thông tin của user trong suốt văn bản này sẽ được gọi là profile. User khi có profile trong DB-user sẽ được gọi là registered user. 1 registered user sẽ được quyền check số vé còn cũng như có thể đặt và mua vé bằng cách đăng nhập vào hệ thống.
3.1.1.2 1 user mới sẽ phải :
a) Đăng ký vào hệ thống bằng cách cung cấp thông tin cá nhân hoặc
b) Đăng nhập vào hệ thống dưới quyền guest.
Trong trường hợp a, user mới sẽ trở thành registered user.
Trong trường hợp b,user vẫn chỉ là guest mà thôi :v.
1 guest thì chỉ có thể check số vé còn và không thể đặt hoặc mua vé. Nhưng nếu registered user muốn thì cũng có thể trở thành guest và chỉ check số vé còn. “Số vé còn” ở đây ám chỉ về lịch trình chuyến bay , giá của vé và vé có ưu đãi. Hệ thống sẽ cho phép user thoát khỏi hệ thống trong bất cứ giai đoạn nào nêu trên.
3.2 Đăng kí và tạo ra user profile
Hệ thống sẽ bắt người dùng phải đăng ký khi muốn thực hiện bất cứ hoạt động giao dịch nào trừ check số vé còn. Hệ thống sẽ bắt user điền ít nhất các thông tin sau: user id, password, họ tên,địa chỉ,sđt, địa chỉ email, giới tính, thông tin thẻ tín dụng. Hệ thống sẽ tự động tạo ra 1 trường gọi là “sky miles” và đặt về 0 trong user profile (cái sky mile này là 1 kiểu tích điểm).
3.3 Check số vé còn
3.3.1 Sau khi log in (registered hoặc guest), hệ thống sẽ bắt user điền các thông tin sau : Thành phố đang ở và thành phố muốn tới. Các thông tin trên sẽ được điền vào dưới dạng text.
3.3.2 Bây giờ hệ thống sẽ chuyển đến database của lịch chuyến bay, kiểm tra xem tên các thành phố có sai hay không. Trong trường hợp user nhập 2 tên thành phố như nhau Hệ thống sẽ liệt kê tất cả các thành phố có chuyến bay và hỏi người dùng chọn 1 trong những thành phố trên. Trong trường hợp cả 2 tên thành phố đều không nằm trong dịch vụ của hãng hàng không, hệ thống sẽ gợi ý những thành phố lân cận nằm trong dịch vụ.
3.3.3 Sau khi thành phố đi và đến đã được nhập vào và kiểm tra thì hệ thống sẽ bắt đầu truy cập vào lịch bay database và kiểm tra xem có chuyến bay thẳng giữa 2 thành phố hay không. Nếu không có  hệ thống sẽ gợi ý đến các đường bay khác và các điểm trung chuyển dựa trên thuật toán ‘route selection algorithm’.User sẽ được giới thiệu đến các đường bay khác này và khi user chọn 1 đường bay, hệ thống tự điền các điểm trung chuyển vào và tạo ra nhiều hành trình cho user ( giống kiểu google map).
3.3.4 Tiêp đó hệ thống sẽ bắt người dùng điền những thông tin sau: hạng vé, 1 chiều hay khứ hồi, ngày bay, số người lớn, người già và trẻ nhỏ.
3.3.4.1 Hạng vé ở đây là to business class/first class/club class/smoking/non smoking. Được hiển thị ra bằng 1 cái drop down menu mà chỉ ra tất cả các kết hợp của các lựa chọn trên.
3.3.4.2 Vé chiều và khứ hồi cũng để dưới dạng drop down hoặc check box. Ngày khởi hành có thể là 1 ngày hoặc là 1 phạm vi ngày, nhập dưới dạng lịch. Cái lịch này sẽ không được hiện thị ngày đã qua và nhưng ngày quá xa tùy vào chính sách của công ty. Trong trường hợp mua vé khứ hồi user sẽ được hỏi cả ngày quay lại.
3.3.4.3 Sau khi nhập hết thông tin trên, hệ thống sẽ check xem có sai sót gì không( ngày về < ngày đi,…).Trong trường hợp có sai sót thì hệ thống sẽ báo lỗi và bắt người dùng nhập lại.
3.3.5 Sau đó hệ thống sẽ truy cập vào database lịch bay và truy vấn nó dựa trên thông tin cung cấp bởi user.
3.3.6 Hệ thống sẽ truy vấn vào database đặt vé để tìm ghế trống trên các chuyến bay phù hợp.Hệ thống sẽ hiển thị kết quả dưới dạng bảng để miêu tả các thông tin sau đây của mỗi chuyến bay: tên chuyến bay, thời gian xuất phát, thời gian hạ cánh và số ghế còn trống.
3.3.6.1 Sẽ có thể có nhiều chuyến bay từ thành phố đi đến thành phố muốn đến và tất cả chuyến bay này đều sẽ được hiển thị.
3.3.6.2 Nếu user đặt chuyến khứ hồi hệ thống sẽ hiển thị 2 bảng, 1 cho chuyến đi và 1 cho chuyến về. Bên cạnh mỗi dòng của mỗi bảng sẽ có 1 cái checkbox ở mỗi hàng để đại diện cho chuyến bay còn ghế ngồi.
3.3.6.3 User sẽ được hỏi để tích vào 1 trong những checkbox trên để chọn chuyến bay và ngày giờ mình muốn.Khi bay khứ hồi sẽ phải chọn ở cả 2 bảng.
3.3.7 Hệ thống bât giờ sẽ hiển thị giá vé. Đây là tổng giá của tất cả các vé mà user đặt.
3.3.7.1 Hệ thống cũng sẽ hiển thị tất cả các điều khoản nếu hủy vé(trong khoản thời gian nhất định sẽ được hoàn lại 1 phần giá vé).Cái này cũng hiển thị dưới dạng bảng.

3.4 Đặt vé/Giữ chỗ/Xác thực
3.4.1 Sau khi qua bước 3.3.Hệ thống sẽ hỏi user muốn mua vé hay giữ chỗ không.Nếu user chọn yes và:
a) Nếu người dùng vẫn đang là guest thì sẽ bắt phải đăng kí để trở thành registered user rồi đăng nhập lại vào hệ thống.
b) Nếu đã là registered user và đã đăng nhập rồi thì có thể mua/đặt vé, nếu như chưa đăng nhập vào tài khoản thì sẽ phải đăng nhập rồi ms được mua.
3.4.2 Sau khi đăng nhập vào, hệ thống sẽ check ngày khởi hành vs ngày giờ hiện tại, nếu cách nhau trong vòng 2 tuần hoặc nhỏ hơn, hệ thống sẽ báo vs user rằng không thể đặt vé và hỏi người dùng liệu có muốn mua vé không.
3.4.2.1 Nếu ngày khởi hành và thời gian thực cách nhau hơn 2 tuần, user sẽ có lựa chọn giữ chỗ vé miễn phí. Hệ thống sẽ phải thông báo với user rằng phải quyết định khi cách ngày khởi hành còn 2 tuần nếu không vé giữ chỗ sẽ bị hủy. Hệ thống sẽ gửi mail cho người dùng khi còn cách 3 tuần trước khi cất cánh.
3.4.3 Sau khi nhận được thông tin nhập vào của user từ bước 3.4.2, Hệ thống sẽ update database đặt vé. Nó sẽ trừ đi số ghế đã được đặt và giữ chỗ.
3.4.3.1 Trong trường hợp giữ chỗ vé, Hệ thống sẽ note lại trong database. Dùng trong trường hợp nếu user không nộp tiền vé trước 2 tuần khi cất cánh. Nó tạo ra 1 mã giữ chỗ để user note lại.
3.4.3.2 Trong trường hợp user mua vé, hệ thống sẽ truy cập vào profile của user và thanh toán qua số thẻ tín dụng. Đồng thời tạo ra 1 mã xác thực và hiển thị lên cho người dùng note lại. Lúc này vé đã được đặt.
3.4.3.3 Điểm tích lũy của user (skymiles sẽ được gia tang).
3.5 Xác thực vé
3.5.1 Sau khi user giữ chỗ qua bước 3.4 sẽ phải xác thực lại vé khi ngày bay còn cách 2 tuần hoặc vé giữ chỗ sẽ bị hủy.
3.5.2 Để user xác thực vé, hệ thống sẽ đăng nhập user vào và bắt nhập code giữ vé. Sau đó hệ thống truy cập vào database và gỡ bỏ dấu check ( dùng để dánh dấu ghế được giữ chỗ). Vé máy bay giờ đã được xác thực và được đặt cho user.
3.5.3 Hệ thống sẽ truy cập vào database , lấy tiền trong thẻ tín dụng và thanh toán tiền vé, đồng thời tạo ra 1 mã xác thực và hiển thị lên để user note lại. Vé bây giờ đã được đặt.
3.5.4 Điểm tích lũy skymiles sẽ được gia tang.
3.6 Đổi lịch bay
3.6.1 Hệ thống sẽ cho phép user được đổi lịch bay cho chuyến đi. Để làm điều này, Hệ thống sẽ đăng nhập vào tài khoản user và hỏi nhập mã xác thực. Vé được giữ chỗ sẽ không thể đổi ngày chỉ có vé đã được đặt. Sau khi sử dụng mã, hệ thống sẽ truy vấn database đặt vé và trình bày chi tiết về chuyến đi của user bao gồm : thành phố đi, thành phố muốn đến , ngày khởi hành và ngày đến( trong trường hợp vé khứ hồi).
3.6.2 Hệ thống sẽ hỏi user nhập ngày muốn khởi hành mới. Bây h sẽ đi qua bước 3.3.
3.6.2.1 Trong trường hợp không có vé máy bay cho ngày muốn đổi lịch, Hệ thống sẽ báo rằng không thể rời lịch sang hôm đó được.
3.6.2.2 Khi còn vé trong ngày muốn rời lịch, Hệ thống sẽ hỏi người dùng chọn chuyến bay mới ( và chuyến bay về mới nếu là vé khứ hồi) và update database.
3.6.3 Hệ thống sẽ truy cập vào database và giảm đi số ghế trong chuyến bay user mới đổi và tang lại số ghế ở chuyến bay cũ.
3.6.4 Hệ thống sẽ kiểm tra giá vé giữa 2 chuyến bay và nếu có khác biết thì sẽ cộng hoặc trừ tiền trong thẻ tín dụng của user. Hệ thống sẽ tạo ra một mã xác thực mới và hiển thị nó ra cho user.
3.7 Hủy vé
3.7.1 Hệ thống cho phép user lựa chọn hủy vé (đã mua hoặc đang giữ chỗ).
3.7.1.1 Để hủy vé giữ chỗ thì chỉ cần đăng nhập vào user hỏi mã giữ chỗ rồi tăng số ghế trống cho chuyến bay .
3.7.1.2 Trong trường hợp vé đã mua thì sẽ hỏi mã xác thực, rồi truy cập vào database rồi làm như bước 3.6.1
3.7.2 Sau đó liệt kê các điều khoản khi hủy vé và dựa vào ngày h thực và ngày cất cánh, nó sẽ hiển thị % số tiền mà user sẽ được hoàn lại nếu người dùng hủy vé.
3.7.3 Sau khi hủy vé, Hệ thống sẽ tạo ra 1 mã hủy và hiển thị cho user note lại. Sau đó truy cập vào database đặt vé và update database bằng cách tăng số vé máy bay còn rồi truy cập vào thẻ tín dụng của user và  hoàn lại 1 phần tiền vé. Điểm tích lũy skymiles sẽ bị trừ.
3.8 Update profile
User có thể update profile bất cứ lúc nào.
3.9 Xem chuyến bay
User có thể xem thông tin chuyến bay của mình bất cứ lúc nào, hệ thống sẽ hỏi mã xác thực hoặc mã giữ chỗ . Sau đó truy cập vào database đặt chỗ và lấy thông tin của chuyến bay và cung cấp thông tin cho người dùng dưới format phù hợp, bao gồm cả thay đổi h bay, v.v
3.10 Truy vẫn thông tin chuyến bay
Registered user hay guest đều có thể xem thời gian cất cánh và hạ cánh của bất kì chuyến bay nào bằng cách nhập tên chuyến bay và ngày bay. Hệ thống sẽ truy cập vào database lịch trình và truy xuất ra thông tin chuyến bay cho user.  





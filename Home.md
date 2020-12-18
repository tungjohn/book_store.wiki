# Website BÁN SÁCH

## Tính năng:

### Site:
	
	- List sản phẩm:
		+ Tên sách: 
		+ Tác giả: ->bổ sung sau
		+ Danh mục: 
		+ Ảnh:
		+ Mô tả: 
		+ Tìm kiếm: 
			. Theo tên ->bổ sung sau
			. Danh mục 
			. Tác giả ->bổ sung sau
		+ Sắp xếp theo giá:
			. Tăng dần ->bổ sung sau
			. Giảm dần ->bổ sung sau
                + Nút thêm vào giỏ hàng
		+ Phân trang pagination

	- Giỏ hàng:
		+ List sản phẩm khách hàng đã cho vào giỏ:
				. STT
				. Tên Sp:
				. Ảnh minh họa
				. Số lượng (cho phép người dùng thay đổi trực tiếp,   0 < số lượng mỗi sp < 10)
				. giá: cập nhật giá khi giỏ hàng thay đổi , số lượng sp thay đổi
				. nút checkout -> lưu dữ liệu đơn hàng, chuyển sang form nhập thông tin khách hàng
                                . nút remove 1 sản phẩm ra khỏi giỏ hàng
		+ Form nhập thông tin khách hàng:
			. Tên khách hàng: Tối đa 50 ký tự
			. Số điện thoại: 10 - 11 số
			. Email: 
			. Địa chỉ giao hàng: 
				Select tỉnh/thành phố/ phường
				input Nhập số nhà, tên đường
				-> lưu vào order_detail 1 trường địa chỉ duy nhất
			. Đơn vị vận chuyển: Select: J&T, GHN, GHTK....
		-> Lưu thông tin đơn hàng vào hệ thống
	 
	
### Admin:
	- Main: hiển thị
		+ Tổng sản phẩm
		+ Tổng số đơn hàng

	- CRUD sản phẩm:**
		+ READ (List sản phẩm): ID, Tên sách, Ảnh, Tác Giả, Danh mục, Mô tả, Giá
		+ CREATE (Thêm sản phẩm): Tên sách,Ảnh, Tác Giả, Danh mục, Mô tả, Giá
		+ UPDATE (Sửa sản phẩm): Tên sách,Ảnh, Tác Giả, Danh mục, Mô tả, Giá
		+ DELETE (Xóa sản phẩm): Xóa theo id, Hiển thị thông báo xác nhận xóa

	- CRUD Danh mục:
		+ READ (List danh mục): ID, Tên danh mục Ảnh,  Mô tả
		+ CREATE (Thêm danh mục): Tên danh mục Ảnh,  Mô tả
		+ UPDATE (Sửa danh mục): Tên danh mục Ảnh,  Mô tả
		+ DELETE (Xóa danh mục): Xóa theo id danh mục, Hiển thị thông báo xác nhận xóa

	- Xem chi tiết đơn hàng đã đặt:
		+ ID đơn hàng
		+ Tên khách hàng
		+ Email khách hàng
		+ Số điện thoại
		+ Địa chỉ
		+ Đơn vị vận chuyển ->bổ sung sau
		+ Danh sách sản phẩm trong đơn hàng:
			. Id sản phẩm
			. Tên sản phẩm
			. Ảnh sản phẩm
			. Giá sản phẩm
			. Số lượng
			. Tổng tiền đơn hàng


	- Sửa chi tiết đơn hàng đã đặt:
		+ Xóa sản phẩm khỏi đơn hàng
		+ Chuyển trạng thái đơn hàng
		+ Sửa các thông tin trong đơn hàng
		+ Xóa đơn hàng khỏi hệ thống




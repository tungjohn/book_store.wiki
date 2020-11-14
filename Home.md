MODULE BÁN SÁCH

Tính năng:

Site:
	
	- List sản phẩm:
		+ Tên sách: không quá 100 ký tự
		+ Tác giả: không quá 100 ký tự
		+ Danh mục: không quá 100 ký tự
		+ Ảnh:
		+ Mô tả: không quá 100 ký tự
		+ Tìm kiếm: 
			. theo tên 
			. danh mục 
			. tác giả
		+ Sắp xếp theo giá:
			. tăng dần 
			. giảm dần
		+ phân trang pagination
	- Giỏ hàng:
		+ list sản phẩm khách hàng đã cho vào giỏ:
				. STT
				. Tên Sp:
				. Số lượng (cho phép người dùng thay đổi trực tiếp,   0 < số lượng mỗi sp < 10)
				. giá: cập nhật giá khi giỏ hàng thay đổi , số lượng sp thay đổi
		+ Form nhập thông tin khách hàng:
			. Tên khách hàng: Tối đa 50 ký tự
			. Số điện thoại: 10 - 11 số
			. Email: 
			. Địa chỉ: 
				Select tỉnh/thành phố/ phường
				input Nhập số nhà, tên đường
				-> lưu vào order_detail 1 trường
			. Đơn vị vận chuyển: Select: J&T, GHN, GHTK....
		+ Lưu thông tin đơn hàng vào hệ thống
	 
	
Admin:

	- Main: 
		+ Tổng sản phẩm
		+ Tổng số đơn hàng
	- CRUD sản phẩm:
	
	- CRUD Danh mục:
	
	- Xem chi tiết đơn hàng đã đặt:
	
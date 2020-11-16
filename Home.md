# Website BÁN SÁCH

## Tính năng:

### Site:
	
	- List sản phẩm:
		+ Tên sách: 
		+ Tác giả: 
		+ Danh mục: 
		+ Ảnh:
		+ Mô tả: 
		+ Tìm kiếm: 
			. Theo tên 
			. Danh mục 
			. Tác giả
		+ Sắp xếp theo giá:
			. Tăng dần 
			. Giảm dần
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
		+ Đơn vị vận chuyển
		+ Danh sách sản phẩm trong đơn hàng:
			. Id sản phẩm
			. Tên sản phẩm
			. Ảnh sản phẩm
			. Giá sản phẩm
			. Số lượng
			. Tổng tiền đơn hàng

### Database: (Bookstory)
CREATE TABLE `nv4_vi_book_order_detail` (
  `order_id` int(11) NOT NULL COMMENT 'Id đơn hàng',
  `product_id` int(11) NOT NULL COMMENT 'id sản phẩm',
  `quantity` int(11) NOT NULL COMMENT 'Số lượng sản phẩm',
  `price` float NOT NULL COMMENT 'Giả của sản phẩm'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
COMMIT;

CREATE TABLE `nv4_vi_book_product` (
  `id` int(10) UNSIGNED NOT NULL,
  `name` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL COMMENT 'Tên sản phẩm',
  `image` varchar(200) CHARACTER SET utf8 COLLATE utf8_unicode_ci DEFAULT NULL COMMENT 'Ảnh ',
  `price` float NOT NULL COMMENT 'giá sản phẩm',
  `sale_price` float DEFAULT 0 COMMENT 'Giá sản phẩm khuyến mãi',
  `content` text CHARACTER SET utf8 COLLATE utf8_unicode_ci DEFAULT NULL COMMENT 'Nôi dung sản phẩm',
  `slug` varchar(200) CHARACTER SET utf8 COLLATE utf8_unicode_ci NOT NULL,
  `category_id` int(11) NOT NULL COMMENT 'id danh mục',
  `status` tinyint(1) DEFAULT 1 COMMENT 'Hiển thị',
  `weight` int(10) DEFAULT 1,
  `active` tinyint(4) DEFAULT 1,
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  `updated_at` timestamp NOT NULL DEFAULT current_timestamp()
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE `nv4_vi_book_category` (
  `id` int(10) UNSIGNED NOT NULL,
  `name` varchar(100) CHARACTER SET utf8 COLLATE utf8_unicode_ci NOT NULL COMMENT 'Tên danh mục sản phẩm',
  `status` tinyint(1) DEFAULT 1 COMMENT 'Hiển thị',
  `slug` varchar(100) CHARACTER SET utf8 COLLATE utf8_unicode_ci NOT NULL,
  `weight` int(10) DEFAULT 1,
  `active` tinyint(4) DEFAULT 1,
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  `updated_at` timestamp NOT NULL DEFAULT current_timestamp()
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

ALTER TABLE `nv4_vi_book_product`
  ADD PRIMARY KEY (`id`);

ALTER TABLE `nv4_vi_book_product`
  MODIFY `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT;

ALTER TABLE `nv4_vi_book_orders`
  ADD PRIMARY KEY (`id`);
ALTER TABLE `nv4_vi_book_orders`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;

ALTER TABLE `nv4_vi_book_category`
  ADD PRIMARY KEY (`id`);
ALTER TABLE `nv4_vi_book_category`
  MODIFY `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT;
COMMIT;
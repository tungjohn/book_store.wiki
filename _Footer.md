# Cách triển khai trên local

1. Clone kho code https://github.com/tungjohn/book_store.git về máy tính
2. Vào phpMyadmin tạo csdl "nukeviet4"
3. Vào gitbash trong kho code đã clone gõ lệnh "git checkout develop" để chuyển sang nhánh develop
4. Sau khi đã chuyển sang nhánh develop, vào folder "/note" và import file bookstore.sql vào "http://localhost/phpmyadmin/db_structure.php?server=1&db=nukeviet4"
5. Vào trình duyệt gõ URL: "localhost/tên_folder_đã_cài_đặt_book_store" để chạy chương trình

Demo: http://tungtt.demo.nukeviet.vn/
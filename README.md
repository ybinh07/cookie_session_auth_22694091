# set up môi trường
1. Clone repo về máy 
2. Cài đặt các gói phụ thuộc ( npm i )

# testing với postman 
1. Chạy demo app ( node app.js )
2. Tạo request tương ứng với các route cần test 

    2.1 /register

        - Tạo request POST cho /register (POST http://localhost:3000/auth/register )

        - Mở tab body nhập thông tin username và password ( {"username":"ybinh","password":"12345"} )

        - Bấm send để gửi request 

-> Kết quả: Status 200 OK, trả về { "message": "User registered successfully!" }

-> Nếu lỗi, kết quả : status 400 Bad Request, trả về {
    "error": "User registration failed",
}

    2.2 /login 

        - Tạo request POST cho /login (POST http://localhost:3000/auth/login )

        - Mở tab body nhập thông tin username và password ( {"username":"ybinh","password":"12345"} )

        - Bấm send để gửi request 

-> Kết quả: Status 200 OK, trả về { "message": "Login successful!" }

-> Nếu sai username | password | tài khoản chưa đăng ký, kết quả : Status 400 Bad Request,
trả về { "error": "Invalid username or password" }
    
    2.3 /profile 

        - Tạo request GET cho /profile (GET http://localhost:3000/auth/profile )

        - Mở tab body nhập thông tin username và password ( {"username":"ybinh","password":"12345"} )

        - Bấm send để gửi request 

-> Kết quả: Status 200 OK, trả về id, username và version key của tài khoản, {
    "_id": "68d933b93d6af33a09f975a9",
    "username": "ybinh",
    "__v": 0
}

-> Nếu chưa login, kết quả: Status 401 Unauthorized, trả về { "error": "Unauthorized" }

    2.4 /logout

        - Tạo request GET cho /profile (GET http://localhost:3000/auth/logout )

        - Bấm send để gửi request 

        - { "message": "Logout successful!" }

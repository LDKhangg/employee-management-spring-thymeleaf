# Employee Management — Spring Boot + Thymeleaf

Server-rendered CRUD web application for managing an employee directory, with login and role-based access control. Built while following the luv2code Spring Boot course and extended with Spring Security and SQL Server.

> 🇻🇳 Web quản lý nhân viên (CRUD) render phía server bằng Thymeleaf, có đăng nhập và phân quyền theo role. Tóm tắt tiếng Việt ở [cuối trang](#-tóm-tắt-tiếng-việt).

## Features

- List / add / update / delete employees (Thymeleaf views)
- **Authentication & authorization** with Spring Security — `User` / `Role` entities, custom login page
- REST endpoints alongside MVC (`EmployeeRestController`) for the same employee resource
- Data access via **Spring Data JPA** repositories
- SQL Server schema + seed data in [`sql-scripts/employee-directory.sql`](sql-scripts/employee-directory.sql)

## Tech stack

| Layer | Tech |
|---|---|
| Framework | Spring Boot (Web MVC + REST) |
| View | Thymeleaf + thymeleaf-extras-springsecurity6 |
| Security | Spring Security (form login, roles) |
| Data | Spring Data JPA / Hibernate |
| Database | Microsoft SQL Server (`mssql-jdbc`) |
| Build | Maven |

## Run locally

```bash
# 1. create the database and run sql-scripts/employee-directory.sql
# 2. set datasource url/username/password in src/main/resources/application.properties
./mvnw spring-boot:run     # http://localhost:8080
```

---

## 🇻🇳 Tóm tắt tiếng Việt

App web quản lý danh bạ nhân viên: xem/thêm/sửa/xóa nhân viên bằng giao diện **Thymeleaf**, đăng nhập bằng **Spring Security** với phân quyền theo role (entity User/Role riêng), kèm REST API song song với MVC. Dữ liệu lưu **SQL Server**, script tạo bảng + seed nằm trong thư mục `sql-scripts/`. Chạy bằng `./mvnw spring-boot:run` sau khi cấu hình datasource.

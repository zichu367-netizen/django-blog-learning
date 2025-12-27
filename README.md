# 📝 Django Blog Learning Project

这是一个基于 Python Django 框架构建的简易博客系统。
该项目是我学习《Python编程：从入门到实践》(Python Crash Course) 这里的练习作品，主要用于练习 Django 的基础功能、用户认证以及权限管理。

## 🚀 功能特性 (Features)

* **用户认证系统**：支持用户登录 (Login) 和注销 (Logout)。
* **博客管理 (CRUD)**：
    * 查看所有博客文章列表。
    * 注册用户可以发布新文章。
    * 用户可以编辑文章。
* **权限保护 (Permissions)**：
    * 实现了 **对象级权限 (Object-level permission)**：用户只能编辑**属于自己**的文章，无法编辑其他人的文章（对应练习 19-5）。
    * 非登录用户只能查看文章，无法发布或修改。
* **前端展示**：使用了 Django 模板语言 (DTL) 和基础 HTML/CSS 样式。

## 🛠️ 技术栈 (Tech Stack)

* **编程语言**: Python 3.13
* **Web 框架**: Django 6.0
* **数据库**: SQLite3 (开发环境默认)
* **版本控制**: Git & GitHub

## 💻 本地运行指南 (How to Run)

如果你想在本地查看这个项目，请按照以下步骤操作：

### 1. 克隆项目
```bash
git clone [https://github.com/zichu367-netizen/django-blog-learning.git](https://github.com/zichu367-netizen/django-blog-learning.git)
cd django-blog-learning
2. 创建并激活虚拟环境 (推荐)
Bash

python -m venv venv
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate
3. 安装依赖
Bash

pip install django
4. 迁移数据库
Bash

python manage.py migrate
5. 创建管理员账号 (可选)
如果你想访问后台管理系统：

Bash

python manage.py createsuperuser
6. 启动服务器
Bash

python manage.py runserver
打开浏览器访问 http://127.0.0.1:8000/ 即可看到效果。

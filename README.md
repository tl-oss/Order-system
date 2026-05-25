# Python 餐厅订餐管理系统

## 1. 项目介绍

本项目是一个基于 FastAPI 开发的餐厅订餐管理系统（Web 版），适合餐饮店、奶茶店、快餐店、小型餐馆等场景使用。系统采用前后端分离的设计思想，前端使用 Bootstrap 5 进行美化，后端使用 FastAPI 提供 RESTful API 服务，数据库采用 MySQL。

### 项目特色

- 代码结构清晰，模块化设计，适合初学者学习
- 每个模块都添加了详细的中文注释
- 采用 JWT 认证机制，安全性高
- 支持图片上传、分页、数据统计图表等高级功能
- 响应式布局，支持 PC 和移动端访问
- 完整的订单流程：购物车 → 下单 → 支付 → 配送 → 完成
- 强大的后台管理功能，支持用户、菜品、订单管理

---

## 2. 功能说明

### 2.1 用户功能

| 功能 | 说明 |
|------|------|
| 用户注册 | 支持用户名、邮箱、手机号注册 |
| 用户登录 | JWT 令牌认证，Cookie 存储 |
| 修改密码 | 验证原密码后设置新密码 |
| 退出登录 | 清除本地令牌 |
| 个人信息 | 修改昵称、邮箱、手机号、收货地址 |

### 2.2 菜品管理

| 功能 | 说明 |
|------|------|
| 菜品列表 | 分页展示，支持搜索、分类筛选 |
| 菜品分类 | 热菜、汤类、主食、饮品、甜点、其他 |
| 菜品图片 | 支持图片上传预览 |
| 菜品详情 | 显示价格、库存、销量、描述 |
| 添加菜品 | 后台管理员添加新菜品 |
| 编辑菜品 | 修改菜品信息 |
| 删除菜品 | 软删除（下架） |
| 标签管理 | 热销、推荐标签 |

### 2.3 购物车功能

| 功能 | 说明 |
|------|------|
| 加入购物车 | 支持指定数量添加 |
| 修改数量 | 增减商品数量，实时计算价格 |
| 删除商品 | 移除购物车中的商品 |
| 清空购物车 | 一键清空 |
| 自动计算 | 实时显示小计和总价 |
| 数量显示 | 导航栏显示购物车商品总数 |

### 2.4 订单功能

| 功能 | 说明 |
|------|------|
| 提交订单 | 从购物车生成订单，扣减库存 |
| 查看订单 | 分页查看我的订单，支持状态筛选 |
| 订单详情 | 完整的订单信息和菜品列表 |
| 取消订单 | 待支付订单可取消，恢复库存 |
| 订单支付 | 模拟支付流程 |
| 订单状态 | 待支付 → 已支付 → 配送中 → 已完成 / 已取消 |

### 2.5 管理员后台

| 功能 | 说明 |
|------|------|
| 仪表盘 | 核心数据统计概览 |
| 销售统计 | 销售额趋势图、分类占比、热销排行 |
| 用户管理 | 用户列表、启用/禁用用户 |
| 菜品管理 | 菜品的增删改查、上下架 |
| 订单管理 | 订单列表、发货、完成、标记支付 |
| 数据导出 | 支持图表可视化展示 |

---

## 3. 技术架构

### 3.1 后端技术栈

```
┌─────────────────────────────────────────┐
│              FastAPI 应用               │
├─────────────────────────────────────────┤
│  路由层  │  auth / food / cart / order / admin │
├─────────────────────────────────────────┤
│  服务层  │  业务逻辑处理                 │
├─────────────────────────────────────────┤
│  模型层  │  SQLAlchemy ORM 模型         │
├─────────────────────────────────────────┤
│  数据层  │  MySQL 数据库                 │
└─────────────────────────────────────────┘
```

### 3.2 前端技术栈

- **HTML5** - 页面结构
- **CSS3** - 样式设计
- **Bootstrap 5** - UI 框架
- **Jinja2** - 模板引擎
- **原生 JavaScript** - 交互逻辑（Fetch API）
- **Chart.js** - 数据可视化图表

### 3.3 目录结构

```
订餐系统/
├── app/                           # 应用主目录
│   ├── __init__.py
│   ├── main.py                    # 【待整合】主应用入口
│   ├── config.py                  # 配置文件
│   ├── database.py                # 数据库连接
│   ├── models.py                  # SQLAlchemy 模型
│   ├── schemas.py                 # Pydantic 数据模型
│   ├── utils.py                   # 工具函数
│   ├── routers/                   # 路由目录
│   │   ├── __init__.py
│   │   ├── auth.py                # 用户认证路由
│   │   ├── food.py                # 菜品管理路由
│   │   ├── cart.py                # 购物车路由
│   │   ├── order.py               # 订单管理路由
│   │   └── admin.py               # 管理员路由
│   ├── templates/                 # 模板目录
│   │   ├── base.html              # 基础模板
│   │   ├── index.html             # 首页
│   │   ├── login.html             # 登录页
│   │   ├── register.html          # 注册页
│   │   ├── foods.html             # 菜品列表页
│   │   ├── food_detail.html       # 菜品详情页
│   │   ├── cart.html              # 购物车页
│   │   ├── orders.html            # 订单列表页
│   │   ├── order_detail.html      # 订单详情页
│   │   ├── profile.html           # 个人中心页
│   │   └── admin/                 # 后台管理模板
│   │       ├── base.html          # 后台基础模板
│   │       ├── login.html         # 后台登录页
│   │       ├── index.html         # 后台首页（仪表盘）
│   │       ├── statistics.html    # 销售统计页
│   │       ├── users.html         # 用户管理页
│   │       ├── foods.html         # 菜品管理页
│   │       └── orders.html        # 订单管理页
│   └── static/                    # 静态资源
│       ├── css/
│       │   └── style.css          # 自定义样式
│       ├── js/
│       │   └── common.js          # 公共脚本
│       └── images/
│           └── default-food.svg   # 默认菜品图片
├── sql/                           # SQL 文件目录
│   └── init.sql                   # 数据库初始化脚本
├── uploads/                       # 上传文件目录（自动创建）
├── requirements.txt               # 依赖包列表
└── README.md                      # 项目文档
```

---

## 4. 数据库设计

### 4.1 数据库表结构

#### 4.1.1 用户表（users）

| 字段名 | 类型 | 说明 | 约束 |
|--------|------|------|------|
| id | INT | 用户ID | PRIMARY KEY, AUTO_INCREMENT |
| username | VARCHAR(50) | 用户名 | UNIQUE, NOT NULL |
| password | VARCHAR(255) | 密码哈希 | NOT NULL |
| nickname | VARCHAR(50) | 昵称 | |
| email | VARCHAR(100) | 邮箱 | UNIQUE |
| phone | VARCHAR(20) | 手机号 | |
| avatar | VARCHAR(255) | 头像URL | |
| address | VARCHAR(500) | 默认收货地址 | |
| status | TINYINT | 状态（0禁用，1正常） | DEFAULT 1 |
| created_at | DATETIME | 创建时间 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 更新时间 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

#### 4.1.2 菜品表（foods）

| 字段名 | 类型 | 说明 | 约束 |
|--------|------|------|------|
| id | INT | 菜品ID | PRIMARY KEY, AUTO_INCREMENT |
| name | VARCHAR(100) | 菜品名称 | NOT NULL |
| category | VARCHAR(50) | 分类 | NOT NULL, INDEX |
| price | DECIMAL(10,2) | 价格 | NOT NULL |
| stock | INT | 库存 | DEFAULT 0 |
| sales | INT | 销量 | DEFAULT 0 |
| description | TEXT | 描述 | |
| image | VARCHAR(255) | 图片URL | |
| is_hot | TINYINT | 是否热销（0否，1是） | DEFAULT 0 |
| is_recommend | TINYINT | 是否推荐（0否，1是） | DEFAULT 0 |
| status | TINYINT | 状态（0下架，1上架） | DEFAULT 1 |
| created_at | DATETIME | 创建时间 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 更新时间 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

#### 4.1.3 购物车表（carts）

| 字段名 | 类型 | 说明 | 约束 |
|--------|------|------|------|
| id | INT | 购物车ID | PRIMARY KEY, AUTO_INCREMENT |
| user_id | INT | 用户ID | FOREIGN KEY, NOT NULL |
| food_id | INT | 菜品ID | FOREIGN KEY, NOT NULL |
| quantity | INT | 数量 | DEFAULT 1 |
| created_at | DATETIME | 创建时间 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 更新时间 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

*联合唯一索引：(user_id, food_id)*

#### 4.1.4 订单表（orders）

| 字段名 | 类型 | 说明 | 约束 |
|--------|------|------|------|
| id | INT | 订单ID | PRIMARY KEY, AUTO_INCREMENT |
| order_no | VARCHAR(32) | 订单编号 | UNIQUE, NOT NULL |
| user_id | INT | 用户ID | FOREIGN KEY, NOT NULL |
| total_price | DECIMAL(10,2) | 订单总金额 | NOT NULL |
| pay_method | TINYINT | 支付方式（1微信，2支付宝，3货到付款） | DEFAULT 1 |
| pay_time | DATETIME | 支付时间 | |
| status | TINYINT | 订单状态（0待支付，1已支付，2配送中，3已完成，4已取消） | DEFAULT 0 |
| username | VARCHAR(50) | 收货人姓名 | |
| phone | VARCHAR(20) | 收货人电话 | |
| address | VARCHAR(500) | 收货地址 | |
| remark | VARCHAR(500) | 订单备注 | |
| created_at | DATETIME | 创建时间 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 更新时间 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

#### 4.1.5 订单详情表（order_items）

| 字段名 | 类型 | 说明 | 约束 |
|--------|------|------|------|
| id | INT | 详情ID | PRIMARY KEY, AUTO_INCREMENT |
| order_id | INT | 订单ID | FOREIGN KEY, NOT NULL |
| food_id | INT | 菜品ID | FOREIGN KEY, NOT NULL |
| name | VARCHAR(100) | 菜品名称快照 | NOT NULL |
| price | DECIMAL(10,2) | 菜品单价快照 | NOT NULL |
| quantity | INT | 购买数量 | NOT NULL |
| image | VARCHAR(255) | 菜品图片快照 | |
| created_at | DATETIME | 创建时间 | DEFAULT CURRENT_TIMESTAMP |

#### 4.1.6 管理员表（admins）

| 字段名 | 类型 | 说明 | 约束 |
|--------|------|------|------|
| id | INT | 管理员ID | PRIMARY KEY, AUTO_INCREMENT |
| username | VARCHAR(50) | 用户名 | UNIQUE, NOT NULL |
| password | VARCHAR(255) | 密码哈希 | NOT NULL |
| nickname | VARCHAR(50) | 昵称 | |
| role | VARCHAR(20) | 角色 | DEFAULT 'admin' |
| status | TINYINT | 状态（0禁用，1正常） | DEFAULT 1 |
| created_at | DATETIME | 创建时间 | DEFAULT CURRENT_TIMESTAMP |
| updated_at | DATETIME | 更新时间 | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

### 4.2 ER 关系图

```
users ───┐
         ├─> orders ──> order_items
         ├─> carts
         └─> (orders.user_id)

foods ───┐
         ├─> order_items
         ├─> carts
         └─> (order_items.food_id, carts.food_id)

admins （独立表，用于后台管理）
```

---

## 5. API 接口文档

所有 API 接口统一前缀：`/api`，统一返回格式：

```json
{
    "code": 200,
    "message": "success",
    "data": {}
}
```

| code | 说明 |
|------|------|
| 200 | 成功 |
| 400 | 参数错误 |
| 401 | 未授权 |
| 403 | 无权限 |
| 404 | 资源不存在 |
| 500 | 服务器错误 |

### 5.1 用户认证接口

| 方法 | 路径 | 说明 | 权限 |
|------|------|------|------|
| POST | /api/auth/register | 用户注册 | 公开 |
| POST | /api/auth/login | 用户登录 | 公开 |
| POST | /api/auth/logout | 退出登录 | 用户 |
| POST | /api/auth/change-password | 修改密码 | 用户 |
| GET | /api/auth/profile | 获取个人信息 | 用户 |
| PUT | /api/auth/profile | 更新个人信息 | 用户 |

### 5.2 菜品管理接口

| 方法 | 路径 | 说明 | 权限 |
|------|------|------|------|
| GET | /api/foods | 菜品列表（分页/搜索/筛选） | 公开 |
| GET | /api/foods/{id} | 菜品详情 | 公开 |
| POST | /api/foods | 添加菜品 | 管理员 |
| PUT | /api/foods/{id} | 编辑菜品 | 管理员 |
| DELETE | /api/foods/{id} | 删除菜品（下架） | 管理员 |
| GET | /api/foods/categories | 获取所有分类 | 公开 |

### 5.3 购物车接口

| 方法 | 路径 | 说明 | 权限 |
|------|------|------|------|
| GET | /api/cart | 购物车列表 | 用户 |
| POST | /api/cart/add | 添加到购物车 | 用户 |
| PUT | /api/cart/{id} | 修改数量 | 用户 |
| DELETE | /api/cart/{id} | 删除商品 | 用户 |
| DELETE | /api/cart/clear | 清空购物车 | 用户 |
| GET | /api/cart/count | 获取购物车数量 | 用户 |

### 5.4 订单管理接口

| 方法 | 路径 | 说明 | 权限 |
|------|------|------|------|
| GET | /api/orders | 我的订单列表 | 用户 |
| GET | /api/orders/{id} | 订单详情 | 用户 |
| POST | /api/orders | 创建订单 | 用户 |
| PUT | /api/orders/{id}/pay | 支付订单 | 用户 |
| PUT | /api/orders/{id}/cancel | 取消订单 | 用户 |
| PUT | /api/orders/{id}/confirm | 确认收货 | 用户 |

### 5.5 管理员接口

| 方法 | 路径 | 说明 | 权限 |
|------|------|------|------|
| POST | /api/admin/login | 管理员登录 | 公开 |
| POST | /api/admin/logout | 管理员退出 | 管理员 |
| GET | /api/admin/stats | 后台统计概览 | 管理员 |
| GET | /api/admin/users | 用户列表 | 管理员 |
| PUT | /api/admin/users/{id}/status | 修改用户状态 | 管理员 |
| GET | /api/admin/foods | 菜品列表（后台） | 管理员 |
| GET | /api/admin/orders | 订单列表（后台） | 管理员 |
| PUT | /api/admin/orders/{id}/status | 修改订单状态 | 管理员 |
| GET | /api/admin/statistics/sales | 销售统计 | 管理员 |
| GET | /api/admin/statistics/category | 分类统计 | 管理员 |
| GET | /api/admin/statistics/hot-foods | 热销排行 | 管理员 |

---

## 6. 核心代码说明

### 6.1 配置文件（config.py）

```python
# 数据库配置
DB_CONFIG = {
    'host': 'localhost',
    'port': 3306,
    'user': 'root',
    'password': 'root',
    'database': 'order_system',
    'charset': 'utf8mb4'
}

# JWT 配置
JWT_CONFIG = {
    'secret_key': 'your-secret-key-here',
    'algorithm': 'HS256',
    'access_token_expire_minutes': 60 * 24 * 7  # 7天
}

# 上传配置
UPLOAD_CONFIG = {
    'upload_dir': 'uploads',
    'allowed_extensions': ['jpg', 'jpeg', 'png', 'gif', 'webp'],
    'max_size': 5 * 1024 * 1024  # 5MB
}
```

### 6.2 数据库连接（database.py）

```python
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
from app.config import DB_CONFIG

# 构建数据库连接URL
SQLALCHEMY_DATABASE_URL = (
    f"mysql+pymysql://{DB_CONFIG['user']}:{DB_CONFIG['password']}"
    f"@{DB_CONFIG['host']}:{DB_CONFIG['port']}/{DB_CONFIG['database']}"
    f"?charset={DB_CONFIG['charset']}"
)

# 创建引擎
engine = create_engine(
    SQLALCHEMY_DATABASE_URL,
    pool_pre_ping=True,
    pool_recycle=3600,
    echo=False
)

# 创建会话工厂
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

# 基础模型类
Base = declarative_base()

def get_db():
    """获取数据库会话的依赖函数"""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### 6.3 JWT 认证工具（utils.py）

```python
from datetime import datetime, timedelta
from typing import Optional
from jose import JWTError, jwt
from passlib.context import CryptContext
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy.orm import Session
from app.config import JWT_CONFIG
from app.database import get_db
from app.models import User, Admin

# 密码加密上下文
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

# OAuth2 认证方案
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="api/auth/login")

def hash_password(password: str) -> str:
    """密码哈希"""
    return pwd_context.hash(password)

def verify_password(plain_password: str, hashed_password: str) -> bool:
    """验证密码"""
    return pwd_context.verify(plain_password, hashed_password)

def create_access_token(data: dict, expires_delta: Optional[timedelta] = None) -> str:
    """创建 JWT 令牌"""
    to_encode = data.copy()
    if expires_delta:
        expire = datetime.utcnow() + expires_delta
    else:
        expire = datetime.utcnow() + timedelta(minutes=JWT_CONFIG["access_token_expire_minutes"])
    to_encode.update({"exp": expire})
    encoded_jwt = jwt.encode(to_encode, JWT_CONFIG["secret_key"], algorithm=JWT_CONFIG["algorithm"])
    return encoded_jwt

def get_current_user(token: str = Depends(oauth2_scheme), db: Session = Depends(get_db)) -> User:
    """获取当前登录用户"""
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="无效的认证凭据",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, JWT_CONFIG["secret_key"], algorithms=[JWT_CONFIG["algorithm"]])
        user_id: str = payload.get("sub")
        if user_id is None:
            raise credentials_exception
        user_type: str = payload.get("type")
        if user_type != "user":
            raise credentials_exception
    except JWTError:
        raise credentials_exception
    
    user = db.query(User).filter(User.id == int(user_id)).first()
    if user is None or user.status != 1:
        raise credentials_exception
    return user
```

### 6.4 订单创建逻辑（order.py）

```python
@router.post("", response_model=ResponseModel)
def create_order(
    order_data: schemas.OrderCreate,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user)
):
    """创建订单"""
    # 1. 查询购物车商品
    cart_items = db.query(models.Cart).filter(
        models.Cart.user_id == current_user.id
    ).all()
    
    if not cart_items:
        return error_response("购物车为空")
    
    # 2. 验证库存并计算总价
    total_price = 0.0
    order_items_data = []
    
    for cart_item in cart_items:
        food = db.query(models.Food).filter(models.Food.id == cart_item.food_id).first()
        if not food or food.status != 1:
            return error_response(f"菜品 {food.name if food else ''} 已下架")
        if food.stock < cart_item.quantity:
            return error_response(f"菜品 {food.name} 库存不足")
        
        subtotal = food.price * cart_item.quantity
        total_price += subtotal
        
        order_items_data.append({
            "food_id": food.id,
            "name": food.name,
            "price": food.price,
            "quantity": cart_item.quantity,
            "image": food.image
        })
    
    # 3. 创建订单
    order_no = generate_order_no()
    db_order = models.Order(
        order_no=order_no,
        user_id=current_user.id,
        total_price=total_price,
        pay_method=order_data.pay_method,
        username=order_data.username or current_user.nickname or current_user.username,
        phone=order_data.phone or current_user.phone,
        address=order_data.address or current_user.address,
        remark=order_data.remark,
        status=0
    )
    db.add(db_order)
    db.flush()
    
    # 4. 创建订单项
    for item_data in order_items_data:
        db_order_item = models.OrderItem(
            order_id=db_order.id,
            **item_data
        )
        db.add(db_order_item)
        
        # 扣减库存，增加销量
        food = db.query(models.Food).filter(models.Food.id == item_data["food_id"]).first()
        food.stock -= item_data["quantity"]
        food.sales += item_data["quantity"]
    
    # 5. 清空购物车
    db.query(models.Cart).filter(models.Cart.user_id == current_user.id).delete()
    
    db.commit()
    db.refresh(db_order)
    
    return success_response({"order_id": db_order.id, "order_no": order_no})
```

---

## 7. 启动教程

### 7.1 环境要求

- Python 3.8+
- MySQL 5.7+ 或 8.0+
- 推荐使用虚拟环境

### 7.2 安装步骤

#### 步骤 1：克隆或下载项目

```bash
# 进入项目目录
cd e:\zhuomian\订餐系统
```

#### 步骤 2：创建虚拟环境（推荐）

```bash
# 创建虚拟环境
python -m venv venv

# 激活虚拟环境（Windows）
venv\Scripts\activate

# 激活虚拟环境（Linux/Mac）
source venv/bin/activate
```

#### 步骤 3：安装依赖包

```bash
pip install -r requirements.txt
```

#### 步骤 4：配置数据库

1. 创建 MySQL 数据库：

```sql
CREATE DATABASE order_system DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

2. 修改配置文件 `app/config.py`：

```python
DB_CONFIG = {
    'host': 'localhost',
    'port': 3306,
    'user': 'root',           # 修改为你的数据库用户名
    'password': 'root',       # 修改为你的数据库密码
    'database': 'order_system',
    'charset': 'utf8mb4'
}
```

#### 步骤 5：导入初始数据

```bash
# 方式一：使用 MySQL 命令行
mysql -u root -p order_system < sql/init.sql

# 方式二：使用 Navicat 等工具直接执行 sql/init.sql 文件
```

#### 步骤 6：启动项目

```bash
python main.py

# 或者使用 uvicorn 启动
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

#### 步骤 7：访问系统

启动成功后，在浏览器中访问：

| 页面 | 地址 |
|------|------|
| 前台首页 | http://localhost:8000 |
| 用户登录 | http://localhost:8000/login |
| 用户注册 | http://localhost:8000/register |
| 后台管理 | http://localhost:8000/admin/login |
| API 文档 | http://localhost:8000/api/docs |

### 7.3 测试账号

| 角色 | 用户名 | 密码 |
|------|--------|------|
| 普通用户 | user1 | 123456 |
| 普通用户 | user2 | 123456 |
| 管理员 | admin | admin123 |

---

## 8. 项目优化建议

### 8.1 安全性优化

1. **密码强度**：增加密码复杂度校验（长度、大小写、数字、特殊字符）
2. **防暴力破解**：登录失败次数限制，IP 封禁
3. **SQL 注入防护**：已使用 ORM，可额外添加输入过滤
4. **XSS 防护**：用户输入内容进行 HTML 转义
5. **CSRF 防护**：添加 CSRF Token 验证
6. **敏感信息加密**：手机号、地址等敏感信息存储加密
7. **HTTPS**：生产环境必须使用 HTTPS
8. **JWT 密钥**：使用环境变量存储密钥，定期更换

### 8.2 性能优化

1. **数据库索引优化**：
   - 为常用查询字段添加索引（user_id, food_id, status, created_at）
   - 联合索引优化复杂查询
   
2. **缓存优化**：
   - 使用 Redis 缓存热点数据（菜品列表、分类、统计数据）
   - 购物车数据可缓存到 Redis
   - 页面静态化缓存
   
3. **数据库优化**：
   - 读写分离
   - 分库分表（订单表可按日期分表）
   - 慢查询优化
   
4. **异步处理**：
   - 订单支付、通知等使用消息队列（RabbitMQ / Redis）
   - 图片上传后异步压缩处理
   - 数据统计任务异步执行

### 8.3 功能扩展

1. **支付集成**：
   - 微信支付、支付宝真实支付接口
   - 支付回调处理
   - 退款功能

2. **配送功能**：
   - 对接第三方配送平台
   - 实时配送轨迹
   - 配送员APP

3. **营销功能**：
   - 优惠券系统
   - 满减活动
   - 会员积分
   - 秒杀、拼团

4. **客户端扩展**：
   - 微信小程序
   - APP（React Native / Flutter）
   - 管理端 APP

5. **数据分析**：
   - 用户行为分析
   - 销售预测
   - 智能推荐菜品
   - 库存预警

### 8.4 代码质量优化

1. **日志系统**：
   - 统一日志格式
   - 错误日志告警
   - 操作审计日志

2. **单元测试**：
   - API 接口测试
   - 业务逻辑单元测试
   - 集成测试

3. **代码规范**：
   - 类型注解完善
   - 文档字符串补充
   - 代码 Review 流程

4. **监控告警**：
   - 系统性能监控（CPU、内存、磁盘）
   - 接口响应时间监控
   - 错误率监控告警

### 8.5 部署优化

1. **容器化部署**：
   - Docker 镜像构建
   - Docker Compose 编排
   - Kubernetes 集群部署

2. **反向代理**：
   - Nginx 静态文件加速
   - Gzip 压缩
   - 负载均衡

3. **CI/CD**：
   - 自动化测试
   - 自动化部署
   - 灰度发布

---

## 9. 常见问题

### 9.1 数据库连接失败

**问题**：启动时提示 `Can't connect to MySQL server`

**解决方案**：
1. 检查 MySQL 服务是否启动
2. 检查 `app/config.py` 中的数据库配置是否正确
3. 确认数据库用户权限
4. 检查防火墙设置

### 9.2 依赖安装失败

**问题**：`pip install -r requirements.txt` 报错

**解决方案**：
1. 升级 pip：`pip install --upgrade pip`
2. 使用国内镜像源：
   ```bash
   pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
   ```
3. 部分包需要编译环境，Windows 需安装 VC++ Build Tools

### 9.3 图片上传失败

**问题**：上传图片无反应或报错

**解决方案**：
1. 检查 `uploads` 目录是否存在，是否有写入权限
2. 检查图片大小是否超过限制（默认 5MB）
3. 检查图片格式是否支持（jpg/png/gif/webp）
4. 查看控制台具体错误信息

### 9.4 JWT 认证失败

**问题**：登录后访问需要认证的页面返回 401

**解决方案**：
1. 检查浏览器 Cookie 是否正常保存
2. 检查系统时间是否正确（JWT 有效期校验）
3. 清除浏览器缓存后重新登录
4. 确认 `config.py` 中 `secret_key` 未被修改

---

## 10. 技术支持

如有问题或建议，欢迎通过以下方式联系：

- 项目地址：本地项目目录 `e:\zhuomian\订餐系统`
- 技术栈：FastAPI + MySQL + Bootstrap 5

---

**祝您使用愉快！** 🎉

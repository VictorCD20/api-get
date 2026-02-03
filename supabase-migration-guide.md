# Migración POS Mediolike - Base de Datos Supabase

## Overview
Documento de referencia para migrar la aplicación Angular POS Mediolike a Supabase como backend.

## 📋 Estructura de la Base de Datos

### Tablas Principales

#### 1. Users (Usuarios)
```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  email_verified_at TIMESTAMP WITH TIME ZONE,
  password VARCHAR(255) NOT NULL,
  remember_token VARCHAR(100),
  role_id BIGINT REFERENCES roles(id),
  branch_id BIGINT REFERENCES branches(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 2. Roles
```sql
CREATE TABLE roles (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  name VARCHAR(50) UNIQUE NOT NULL,
  description TEXT,
  permissions JSONB, -- Almacenar permisos como JSON
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 3. Branches (Sucursales)
```sql
CREATE TABLE branches (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  name VARCHAR(255) NOT NULL,
  address TEXT,
  phone VARCHAR(20),
  email VARCHAR(255),
  manager_id BIGINT REFERENCES users(id),
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 4. Products (Productos)
```sql
CREATE TABLE products (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  price DECIMAL(10,2) NOT NULL,
  cost DECIMAL(10,2),
  sku VARCHAR(100) UNIQUE,
  barcode VARCHAR(100),
  stock_quantity INTEGER DEFAULT 0,
  min_stock_level INTEGER DEFAULT 0,
  category_id BIGINT REFERENCES categories(id),
  branch_id BIGINT REFERENCES branches(id),
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 5. Categories (Categorías)
```sql
CREATE TABLE categories (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  parent_id BIGINT REFERENCES categories(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 6. Sales (Ventas)
```sql
CREATE TABLE sales (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  sale_number VARCHAR(50) UNIQUE NOT NULL,
  user_id BIGINT REFERENCES users(id) NOT NULL,
  branch_id BIGINT REFERENCES branches(id) NOT NULL,
  customer_name VARCHAR(255),
  customer_email VARCHAR(255),
  subtotal DECIMAL(10,2) NOT NULL,
  tax_amount DECIMAL(10,2) DEFAULT 0,
  total_amount DECIMAL(10,2) NOT NULL,
  payment_method VARCHAR(50), -- 'cash', 'card', 'transfer'
  payment_status VARCHAR(50) DEFAULT 'pending', -- 'pending', 'paid', 'cancelled'
  notes TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 7. Sale_Items (Detalles de Venta)
```sql
CREATE TABLE sale_items (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  sale_id BIGINT REFERENCES sales(id) ON DELETE CASCADE,
  product_id BIGINT REFERENCES products(id),
  quantity INTEGER NOT NULL,
  unit_price DECIMAL(10,2) NOT NULL,
  total_price DECIMAL(10,2) NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 8. Stock_Movements (Movimientos de Inventario)
```sql
CREATE TABLE stock_movements (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  product_id BIGINT REFERENCES products(id) NOT NULL,
  branch_id BIGINT REFERENCES branches(id) NOT NULL,
  movement_type VARCHAR(50) NOT NULL, -- 'in', 'out', 'adjustment'
  quantity INTEGER NOT NULL,
  reason TEXT,
  reference_id BIGINT, -- Puede referirse a sale_id o purchase_id
  reference_type VARCHAR(50), -- 'sale', 'purchase', 'adjustment'
  user_id BIGINT REFERENCES users(id) NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

## 🛣️ Rutas y Endpoints API

### Autenticación
```
POST   /auth/login           - Iniciar sesión
POST   /auth/logout          - Cerrar sesión
POST   /auth/register        - Registrar usuario
GET    /auth/user            - Obtener usuario actual
```

### Usuarios
```
GET    /users               - Listar usuarios (paginado)
POST   /users               - Crear usuario
GET    /users/{id}          - Obtener usuario específico
PUT    /users/{id}          - Actualizar usuario
DELETE /users/{id}          - Eliminar usuario
```

### Roles
```
GET    /roles               - Listar roles
POST   /roles               - Crear rol
GET    /roles/{id}          - Obtener rol específico
PUT    /roles/{id}          - Actualizar rol
DELETE /roles/{id}          - Eliminar rol
```

### Sucursales
```
GET    /branches            - Listar sucursales
POST   /branches            - Crear sucursal
GET    /branches/{id}       - Obtener sucursal específica
PUT    /branches/{id}       - Actualizar sucursal
DELETE /branches/{id}       - Eliminar sucursal
```

### Productos
```
GET    /products            - Listar productos (paginado)
POST   /products            - Crear producto
GET    /products/{id}       - Obtener producto específico
PUT    /products/{id}       - Actualizar producto
DELETE /products/{id}       - Eliminar producto
POST   /products/{id}/stock - Añadir stock a producto
```

### Categorías
```
GET    /categories          - Listar categorías
POST   /categories          - Crear categoría
GET    /categories/{id}     - Obtener categoría específica
PUT    /categories/{id}     - Actualizar categoría
DELETE /categories/{id}     - Eliminar categoría
```

### Ventas
```
GET    /sales               - Listar ventas (paginado)
POST   /sales               - Crear venta
GET    /sales/{id}          - Obtener venta específica
PUT    /sales/{id}          - Actualizar venta
DELETE /sales/{id}          - Eliminar venta
```

### Reportes
```
GET    /reports/daily-sales     - Reporte de ventas diarias
GET    /reports/product-sales   - Reporte de productos más vendidos
GET    /reports/low-stock       - Reporte de stock bajo
GET    /reports/revenue         - Reporte de ingresos
```

## 🔗 Relaciones entre Tablas

```mermaid
erDiagram
    users ||--o{ sales : creates
    users ||--|| roles : has
    users ||--|| branches : belongs_to
    branches ||--o{ products : contains
    branches ||--o{ sales : generates
    
    categories ||--o{ products : categorizes
    products ||--o{ sale_items : included_in
    sales ||--o{ sale_items : contains
    products ||--o{ stock_movements : tracked_in
    branches ||--o{ stock_movements : occurs_at
    users ||--o{ stock_movements : performs
    
    categories {
        bigint id PK
        varchar name
        text description
        bigint parent_id FK
        timestamp created_at
        timestamp updated_at
    }
    
    users {
        bigint id PK
        varchar name
        varchar email UK
        varchar password
        bigint role_id FK
        bigint branch_id FK
        timestamp created_at
        timestamp updated_at
    }
    
    products {
        bigint id PK
        varchar name
        decimal price
        integer stock_quantity
        bigint category_id FK
        bigint branch_id FK
        timestamp created_at
        timestamp updated_at
    }
    
    sales {
        bigint id PK
        varchar sale_number UK
        bigint user_id FK
        bigint branch_id FK
        decimal total_amount
        varchar payment_status
        timestamp created_at
    }
```

## 🎯 Datos Iniciales (Seed Data)

### Roles por Defecto
```sql
INSERT INTO roles (name, description, permissions) VALUES
('admin', 'Administrador del sistema', '{"users": ["create", "read", "update", "delete"], "products": ["create", "read", "update", "delete"], "sales": ["create", "read", "update", "delete"], "reports": ["read"]}'),
('manager', 'Gerente de sucursal', '{"users": ["read", "update"], "products": ["create", "read", "update"], "sales": ["create", "read"], "reports": ["read"]}'),
('cashier', 'Cajero', '{"products": ["read"], "sales": ["create", "read"]}'),
('clerk', 'Empleado', '{"products": ["read"], "sales": ["read"]}');
```

### Categorías por Defecto
```sql
INSERT INTO categories (name, description) VALUES
('Electrónica', 'Productos electrónicos y gadgets'),
('Alimentos', 'Productos alimenticios y bebidas'),
('Ropa', 'Prendas de vestir y accesorios'),
('Hogar', 'Artículos para el hogar'),
('Oficina', 'Suministros de oficina');
```

## 🔐 Configuración de Seguridad (RLS - Row Level Security)

### Políticas de Acceso
```sql
-- Solo los usuarios autenticados pueden ver su propia información
CREATE POLICY "Users can view own profile" ON users
  FOR SELECT USING (auth.uid()::text = id::text);

-- Solo admins pueden ver todos los usuarios
CREATE POLICY "Admins can view all users" ON users
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM users u 
      JOIN roles r ON u.role_id = r.id 
      WHERE u.id = auth.uid()::bigint AND r.name = 'admin'
    )
  );

-- Los usuarios solo pueden ver productos de su sucursal
CREATE POLICY "Users can view branch products" ON products
  FOR SELECT USING (
    branch_id = (
      SELECT branch_id FROM users WHERE id = auth.uid()::bigint
    )
  );
```

## 📊 Índices Recomendados

```sql
-- Índices para mejorar rendimiento
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_products_branch_id ON products(branch_id);
CREATE INDEX idx_products_category_id ON products(category_id);
CREATE INDEX idx_sales_user_id ON sales(user_id);
CREATE INDEX idx_sales_branch_id ON sales(branch_id);
CREATE INDEX idx_sales_created_at ON sales(created_at);
CREATE INDEX idx_sale_items_sale_id ON sale_items(sale_id);
CREATE INDEX idx_sale_items_product_id ON sale_items(product_id);
CREATE INDEX idx_stock_movements_product_id ON stock_movements(product_id);
CREATE INDEX idx_stock_movements_branch_id ON stock_movements(branch_id);
```

## 🔧 Configuración de Supabase

### Variables de Entorno
```env
# Supabase Configuration
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
SUPABASE_DB_URL=postgresql://postgres:[password]@db.your-project.supabase.co:5432/postgres

# JWT Configuration
JWT_SECRET=your-jwt-secret
JWT_EXPIRATION=24h
```

### Configuración de Auth
```javascript
// Supabase Auth Configuration
const authConfig = {
  url: process.env.SUPABASE_URL,
  anonKey: process.env.SUPABASE_ANON_KEY,
  options: {
    auth: {
      autoRefreshToken: true,
      persistSession: true,
      detectSessionInUrl: true
    }
  }
}
```

## 📋 Checklist de Migración

- [ ] Crear cuenta en Supabase
- [ ] Crear nuevo proyecto
- [ ] Ejecutar SQL para crear tablas
- [ ] Configurar RLS policies
- [ ] Crear índices
- [ ] Insertar datos iniciales
- [ ] Configurar autenticación
- [ ] Adaptar frontend para usar Supabase client
- [ ] Migrar servicios API
- [ ] Probar integración completa
- [ ] Deploy y configuración de producción

## 🚀 Próximos Pasos

1. **Crear proyecto Supabase** y obtener credenciales
2. **Ejecutar scripts SQL** para crear estructura
3. **Migrar servicios Angular** para usar Supabase client
4. **Actualizar configuración** de environments
5. **Probar endpoints** y funcionalidad completa
6. **Implementar cache y optimización** donde sea necesario
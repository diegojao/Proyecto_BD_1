# Sistema de Tarjetas de Circulación

**Bases de Datos I — URL**
**Autor:** Diego José Alegría Orós · 1631524

---

## Tecnologías utilizadas

| Capa | Tecnología |
|------|-----------|
| Base de datos | MySQL 8.x |
| Backend | Python 3.10+ · FastAPI · mysql-connector-python |
| Frontend | HTML5 · React 18 (CDN) · JavaScript vanilla |
| Servidor ASGI | Uvicorn |

---

## Estructura del repositorio

```
├── Database/
│   ├── Schema.sql      ← Crea la BD y todas las tablas
│   └── Inserts.sql     ← Datos de prueba (catálogos + 10 registros por entidad)
├── Backend/
│   ├── main.py         ← API REST con FastAPI
│   ├── .env            ← Variables de conexión a MySQL
│   └── requirements.txt
├── Frontend/
│   └── index.html      ← Aplicación web (abre directo en el navegador)
├── Docs/
│   └── Modelos_ER_Relacional.html  ← Diagrama ER y Modelo Relacional
└── README.md
```

---

## Instrucciones de instalación

### 1. Base de datos MySQL

```bash
mysql -u root -p < Database/Schema.sql

mysql -u root -p proyecto_bd_1 < Database/Inserts.sql
```

### 2. Backend (Python / FastAPI)

```bash
cd Backend

python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux / Mac

pip install -r requirements.txt

uvicorn main:app --reload --port 8000
```

### 3. Frontend

Abrir `Frontend/index.html` directamente en el navegador (doble clic).
No requiere servidor web adicional.

---

## Credenciales de la base de datos

| Parámetro | Valor |
|-----------|-------|
| Host | localhost |
| Puerto | 3306 |
| Base de datos | **proyecto_bd_1** |
| Usuario | root |
| Contraseña | 123 |

> Las credenciales también están en `Backend/.env` y pueden modificarse sin tocar el código.

---

## Puerto del backend

| Servicio | Puerto |
|----------|--------|
| API FastAPI | **8000** |
| Docs interactivos | http://localhost:8000/docs |

---

## Endpoints principales de la API

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/health` | Verificar conexión con MySQL |
| GET | `/stats` | Estadísticas generales |
| GET | `/catalogos` | Marcas, líneas, colores, tipos, usos |
| GET | `/tarjetas` | Listar tarjetas (filtros: `?q=` `?activa=true/false`) |
| GET | `/tarjetas/{no}` | Detalle de una tarjeta |
| POST | `/tarjetas` | Registrar nueva tarjeta |
| PATCH | `/tarjetas/{no}/cambio-color` | Cambiar color del vehículo |
| PATCH | `/tarjetas/{no}/cambio-motor` | Cambiar datos del motor |
| PATCH | `/tarjetas/{no}/cambio-dueno` | Transferir propiedad |
| PATCH | `/tarjetas/{no}/desactivar` | Desactivar tarjeta (impago/vencimiento) |
| PATCH | `/tarjetas/{no}/activar` | Reactivar tarjeta |
| POST | `/admin/desactivar-vencidas` | Desactivar todas las vencidas |
| GET | `/propietarios` | Listar propietarios |
| GET | `/propietarios/{nit}/tarjetas` | Tarjetas de un propietario |
| POST | `/consultas` | Ejecutar SELECT libre (para demo SQL) |

---

## Consultas SQL para la demostración

```sql
SELECT * FROM Tarjeta_Circulacion;

SELECT t.no_tarjeta, v.placa, m.nombre AS marca, l.nombre AS linea,
       c.nombre AS color, p.nombres_apellidos AS propietario, t.activa
FROM Tarjeta_Circulacion t
INNER JOIN Vehiculo v       ON t.vin_chasis      = v.vin_chasis
INNER JOIN Linea l          ON v.id_linea         = l.id_linea
INNER JOIN Marca m          ON l.id_marca         = m.id_marca
INNER JOIN Color c          ON v.id_color         = c.id_color
INNER JOIN Propietario p    ON v.nit_propietario  = p.nit;

SELECT p.nombres_apellidos, v.placa, v.modelo_anio
FROM Propietario p
LEFT JOIN Vehiculo v ON p.nit = v.nit_propietario;

SELECT t.no_tarjeta, t.activa, v.placa, v.motor
FROM Vehiculo v
RIGHT JOIN Tarjeta_Circulacion t ON v.vin_chasis = t.vin_chasis;

SELECT no_tarjeta, valida_hasta, activa
FROM Tarjeta_Circulacion
WHERE valida_hasta < CURDATE()
ORDER BY valida_hasta;

UPDATE Vehiculo SET id_color = 2 WHERE vin_chasis = '1HGBH41JXMN109186';

INSERT INTO Propietario (nit, cui, nombres_apellidos)
VALUES ('9999999-9', '9999999999999', 'Demo, Usuario Prueba');
```

---

## Modelo de base de datos

Ver `Docs/Modelos_ER_Relacional.html` para el diagrama completo (ER y Relacional).

### Tablas

| Tabla | Tipo | PK |
|-------|------|----|
| Color | Catálogo | id_color |
| TipoDeVehiculo | Catálogo | id_tipo |
| UsoVehiculo | Catálogo | id_uso |
| Marca | Catálogo | id_marca |
| Linea | Intermedia | id_linea |
| Propietario | Principal | nit |
| Vehiculo | Principal | vin_chasis |
| Tarjeta_Circulacion | Principal | no_tarjeta |

---

## Funcionalidades implementadas

- Consultar información de tarjetas de circulación
- Registrar nuevas tarjetas (con propietario y vehículo)
- Modificar información de vehículos
- Cambio de dueño (transferencia de propiedad)
- Cambio de motor o color
- Desactivar tarjetas (por vencimiento o impago)
- Reactivar tarjetas
- Desactivación masiva de tarjetas vencidas
- Terminal SQL interactiva en el frontend (solo SELECT)

# Selenium Grid Demo

Proyecto de demostracion de Selenium Grid con Docker para ejecutar pruebas automatizadas de forma distribuida.

## Estructura del Proyecto

```
selenium-grid-demo/
├── config/
│   └── webdriver-simple-config.js   # Configuracion del WebDriver
├── tests/
│   └── reliable-chrome-test.js      # Test de login en SauceDemo
├── docker-compose.yml               # Configuracion de Selenium Grid
├── package.json                     # Dependencias y scripts
└── README.md                        # Documentacion
```

## Inicio Rapido

### 1. Instalar dependencias

```bash
npm install
```

### 2. Levantar Selenium Grid

```bash
# Iniciar los contenedores
npm run grid:up

# O directamente con docker-compose
docker-compose up -d
```

### 3. Verificar el Grid

Abrir en el navegador: http://localhost:4444

### 4. Ejecutar pruebas

```bash
# Ejecutar todas las pruebas
npm test

# Ejecutar solo el test de Chrome
npm run test:chrome
```

### 5. Detener el Grid

```bash
npm run grid:down
```

## Servicios Docker

| Servicio | Puerto | Descripcion |
|----------|--------|-------------|
| selenium-hub | 4444 | Hub central del Grid (UI) |
| selenium-chrome | 7900 | noVNC para ver el navegador |

## Test Case: Login Exitoso

El test reliable-chrome-test.js realiza:

1. Navega a https://www.saucedemo.com/
2. Ingresa usuario: standard_user
3. Ingresa contraseña: secret_sauce
4. Hace clic en Login
5. Verifica redireccion a pagina de productos

## URLs Utiles

- Selenium Grid UI: http://localhost:4444
- noVNC (ver navegador): http://localhost:7900
- SauceDemo: https://www.saucedemo.com/

## Autor

Ale - Senior Backend Engineer & Tech Lead

## Licencia

MIT

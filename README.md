# Software FJ — Sistema Integral de Gestión de Clientes, Servicios y Reservas

**Universidad Nacional Abierta y a Distancia – UNAD**<br>
Escuela de Ciencias Básicas, Tecnología e Ingeniería (ECBTI)<br>
Curso **Programación (213023)** · Grupo 157 · Fase 4 – Componente práctico – Prácticas simuladas

**Estudiante:** Johan Camilo Osorio Bernate<br>
**Tutor:** Johnny Alirio Blanquicett Cardona

---

## Descripción

Aplicación orientada a objetos en Python, **sin base de datos**, que gestiona clientes, servicios y reservas
para la empresa ficticia *Software FJ*, que ofrece tres tipos de servicio:

| Servicio | Clase | Unidad de cobro | Reglas propias |
|---|---|---|---|
| Reserva de salas | `ReservaSala` | hora | capacidad máxima, máx. 12 h, recargo 10 % para más de 20 personas |
| Alquiler de equipos | `AlquilerEquipo` | día | inventario disponible, máx. 30 días, seguro del 5 % |
| Asesorías especializadas | `AsesoriaEspecializada` | hora | nivel básico / avanzado / experto, máx. 8 h |

Toda la información vive en objetos y listas internas. El único archivo que escribe el programa es
`software_fj.log`, donde se registran los eventos y los errores.

## Conceptos aplicados

| Concepto | Dónde se aplica |
|---|---|
| **Abstracción** | `EntidadSistema` (ABC) y `Servicio` (ABC) con métodos `@abstractmethod` |
| **Herencia** | `Cliente`, `Servicio`, `Reserva` ← `EntidadSistema`; 3 servicios ← `Servicio` |
| **Polimorfismo** | `calcular_costo_base()`, `validar_parametros()` y `describir()` sobrescritos en cada servicio |
| **Encapsulación** | atributos privados (`__documento`, `__correo`…) con `@property` y setters que validan |
| **Sobrecarga** | `calcular_costo(duracion, impuesto=0, descuento=0)` por parámetros opcionales y `aplicar_descuento()` por tipo con `@singledispatchmethod` (`float`, `str`, `Cliente`) |
| **Excepciones personalizadas** | 10 clases que heredan de `SoftwareFJError`, cada una con código (`FJ-101`, `FJ-302`…) |
| **try/except/else** | `Reserva.confirmar()`, `Reserva.procesar()`, `SistemaSoftwareFJ.ejecutar()` |
| **try/except/finally** | `Reserva.procesar()`, `SistemaSoftwareFJ.ejecutar()`, simulación 13 |
| **Encadenamiento** | `raise ... from error` (p. ej. `ValueError` → `ParametroServicioError` → `ReservaInvalidaError`) |
| **Logs** | módulo `logging` → `software_fj.log` (INFO, ERROR, CRITICAL con traceback) |

### Jerarquía de excepciones

```
SoftwareFJError
├── ValidacionError
│   ├── ParametroFaltanteError
│   └── ClienteInvalidoError
├── ServicioError
│   ├── ServicioNoDisponibleError
│   └── ParametroServicioError
├── ReservaError
│   ├── ReservaInvalidaError
│   └── OperacionNoPermitidaError
└── CalculoInconsistenteError
```

## Simulación (20 operaciones)

| # | Operación | Resultado esperado |
|---|---|---|
| 1–2 | Registrar dos clientes válidos | ✓ |
| 3 | Cliente con correo inválido | `ClienteInvalidoError` |
| 4 | Cliente sin documento | `ParametroFaltanteError` |
| 5 | Documento repetido | `OperacionNoPermitidaError` |
| 6–8 | Crear sala, equipo y asesoría | ✓ |
| 9 | Tarifa "cien mil" | `ParametroServicioError` ← `ValueError` |
| 10 | Tipo de servicio inexistente | `ServicioError` ← `KeyError` |
| 11 | Reserva de sala: crear → confirmar → procesar | ✓ $212.058 |
| 12 | Sala para 40 personas (capacidad 25) | `ReservaInvalidaError` ← `ParametroServicioError` |
| 13 | Asesoría no disponible al confirmar | `ReservaError` ← `ServicioNoDisponibleError` |
| 14 | Procesar una reserva cancelada | `OperacionNoPermitidaError` |
| 15 | Descuento del 120 % | `ReservaError` ← `CalculoInconsistenteError` |
| 16 | Asesoría avanzada con código promocional | ✓ $428.400 → $364.140 |
| 17 | Cliente no registrado | `ValidacionError` |
| 18 | Duración "dos horas" | cadena de 3 excepciones |
| 19 | Método inexistente (error no previsto) | `AttributeError` controlado, log `CRITICAL` |
| 20 | Confirmar dos veces | `OperacionNoPermitidaError` |

Resultado: **7 operaciones exitosas y 13 errores controlados; la aplicación nunca se detiene.**

## Estructura del repositorio

```
├── Software_FJ_Fase4.ipynb   # Notebook con el código comentado línea a línea y ya ejecutado
├── software_fj.log           # Log generado por la última ejecución
└── README.md
```

## Cómo ejecutarlo

1. Python 3.8 o superior (solo biblioteca estándar, no requiere instalar paquetes).
2. Abrir `Software_FJ_Fase4.ipynb` en Jupyter, VS Code o Google Colab.
3. Ejecutar **Kernel → Restart & Run All**. Al terminar, revisar `software_fj.log`.

## Referencias

- Python Software Foundation. (2024). *Errores y excepciones*. En *El tutorial de Python* (3.12). https://docs.python.org/es/3.12/tutorial/errors.html
- Python Software Foundation. (2024). *logging — Logging facility for Python*. https://docs.python.org/3/library/logging.html
- Cuevas Álvarez, A. (2016). *Python 3: curso práctico*. RA-MA Editorial.

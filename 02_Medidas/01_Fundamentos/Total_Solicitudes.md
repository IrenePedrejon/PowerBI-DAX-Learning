# Total Solicitudes

## 📋 Información General

| Propiedad | Valor |
|-----------|-------|
| **Nombre** | Total Solicitudes |
| **Categoría** | Fundamentos |
| **Complejidad** | ⭐☆☆☆☆ |
| **Fecha Creación** | 2024-12-29 |
| **Última Modificación** | 2024-12-29 |
| **Autor** | Irene |

---

## 🎯 Propósito

**Pregunta de Negocio:**
¿Cuántas solicitudes de ausencia tenemos en total?

**Uso:**
- KPI principal del dashboard ejecutivo
- Denominador para calcular % de aprobación
- Comparar volumen entre equipos y turnos

**Decisiones que Impacta:**
- Planificación de recursos del equipo de planning
- Detección de picos de trabajo
- Identificación de patrones estacionales

---

## 🧠 Razonamiento

**Paso 1: ¿Qué necesito?**
Contar todas las solicitudes sin importar su estado

**Paso 2: ¿Qué tabla contiene los datos?**
f_AusenciasPeticion (cada fila = 1 solicitud)

**Paso 3: ¿Necesito filtros?**
NO - Quiero todas las solicitudes. Los usuarios filtrarán desde slicers.

**Paso 4: ¿Qué operación matemática?**
CONTAR filas (no sumar ningún campo)

---

## 💻 Fórmula DAX
```dax
Total Solicitudes = 
    COUNTROWS(f_AusenciasPeticion)
```

**Desglose:**
```
COUNTROWS      → Función que cuenta filas de una tabla
f_AusenciasPeticion → Tabla de hechos de solicitudes
```

---

## ✅ Validación

**Test 1: Sin Filtros**
- Resultado esperado: 1,245
- Resultado obtenido: 1,245
- Estado: ✅

**Test 2: Con Filtro [Estado = "Aprobado"]**
- Filtro aplicado: Solo solicitudes aprobadas
- Resultado esperado: <1,245
- Resultado obtenido: 890
- Estado: ✅

**Test 3: Caso Extremo [Equipo inexistente]**
- Escenario: Filtrar por equipo "XXXXX" (no existe)
- Resultado esperado: 0
- Resultado obtenido: 0
- Estado: ✅

---

## 📊 Visualización

**Visual Recomendado:**
- Tarjeta (Card) para mostrar el total global

**Ubicación en Dashboard:**
- Zona 1: KPIs principales (esquina superior izquierda)

**Formato:**
- Tipo de número: Número entero
- Decimales: 0
- Separador de miles: SÍ (1,245)

---

## 🔗 Medidas Relacionadas

- Solicitudes Aprobadas → Usado como numerador para % aprobación
- Solicitudes Pendientes → Complementario para análisis de estados
- % Aprobación → Usa esta medida como denominador

---

## 📝 Notas y Consideraciones

- Esta medida cuenta TODAS las solicitudes independientemente del estado
- Respeta automáticamente filtros de fecha, equipo, turno, idioma
- Es la medida base para muchos otros cálculos

---

## 🔄 Historial de Cambios

| Fecha | Versión | Cambio | Autor |
|-------|---------|--------|-------|
| 2024-12-29 | 1.0 | Creación inicial | Irene |
```

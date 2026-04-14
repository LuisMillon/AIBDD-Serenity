# MAPEO: REGLAS DE NEGOCIO ↔ HISTORIAS DE USUARIO
**Serenity JUnit Page Objects Starter Project**

---

## Descripción del Documento

Este documento establece **trazabilidad bidireccional** entre:
- **Reglas de Negocio (RN)**: Requisitos funcionales y técnicos del dominio
- **Historias de Usuario (US)**: Unidades de trabajo para implementación

Permite:
1. Rastrear qué US implementan cada RN
2. Identificar RN sin cobertura de US
3. Verificar que todas las RN tengan correspondiente implementación
4. Asegurar completitud en la especificación

---

## MATRIZ PRINCIPAL: REGLAS DE NEGOCIO → HISTORIAS DE USUARIO

### 🔵 RN-001: Acceso a Motor de Búsqueda

**Descripción**: Todo usuario debe poder acceder a DuckDuckGo  
**Tipo**: Funcional (Core)  
**Criticidad**: P0 - CRÍTICA  
**Dominio**: Búsqueda Web

#### Historias de Usuario Relacionadas

| US ID | Épica | Título | Story Points | Relación | Estado |
|-------|-------|--------|--------------|----------|--------|
| US-E1-006 | E1 | Configurar serenity.conf para WebDriver y Chrome | 5 | **IMPLEMENTA** - Define Chrome headless config | ✓ |
| US-E2-001 | E2 | Crear SearchForm PageObject | 8 | **IMPLEMENTA** - Encapsula URL con @DefaultUrl | ✓ |
| US-E3-001 | E3 | Crear NavigateSteps | 5 | **IMPLEMENTA** - `opensTheHomePage()` abre URL | ✓ |
| US-E3-004 | E3 | Crear NavigateActions (Screenplay) | 3 | **IMPLEMENTA** - `toTheDuckDuckGoSearchPage()` | ✓ |
| US-E5-001 | E5 | Crear test Screenplay de búsqueda | 8 | **VALIDA** - Test Screenplay navega a sitio | ✓ |

**Resumen**: ✅ Totalmente cubierta por 5 US (34 SP combinados)

---

### 🔵 RN-002: Ingreso de Término de Búsqueda

**Descripción**: Usuario puede ingresar término de búsqueda  
**Tipo**: Funcional (Core)  
**Criticidad**: P0 - CRÍTICA  
**Dominio**: Búsqueda Web

#### Historias de Usuario Relacionadas

| US ID | Épica | Título | Story Points | Relación | Estado |
|-------|-------|--------|--------------|----------|--------|
| US-E2-001 | E2 | Crear SearchForm PageObject | 8 | **IMPLEMENTA** - Define selectores (By.name("q")) | ✓ |
| US-E3-002 | E3 | Crear SearchSteps para búsqueda | 8 | **IMPLEMENTA** - `searchForTerm(String)` método | ✓ |
| US-E3-005 | E3 | Crear SearchActions (Screenplay) | 5 | **IMPLEMENTA** - `byKeyword(String)` para jQuery | ✓ |
| US-E4-001 | E4 | Crear test de búsqueda "red" | 5 | **VALIDA** - Test ejecuta búsqueda | ✓ |
| US-E4-002 | E4 | Crear test de validación de título | 5 | **VALIDA** - Test ejecuta búsqueda | ✓ |
| US-E5-001 | E5 | Crear test Screenplay de búsqueda | 8 | **VALIDA** - Test Screenplay busca "Cucumber" | ✓ |

**Resumen**: ✅ Totalmente cubierta por 6 US (39 SP combinados)

---

### 🟢 RN-003: Retorno de Resultados

**Descripción**: Sistema retorna lista de artículos/títulos  
**Tipo**: Funcional (Core)  
**Criticidad**: P0 - CRÍTICA  
**Dominio**: Búsqueda Web

#### Historias de Usuario Relacionadas

| US ID | Épica | Título | Story Points | Relación | Estado |
|-------|-------|--------|--------------|----------|--------|
| US-E2-001 | E2 | Crear SearchForm PageObject | 8 | **IMPLEMENTA** - Define ARTICLE_HEADINGS selector | ✓ |
| US-E3-002 | E3 | Crear SearchSteps para búsqueda | 8 | **IMPLEMENTA** - `getSearchResults()` con waits | ✓ |
| US-E2-003 | E2 | Validar Page Objects con tests | 8 | **VALIDA** - Prueba que selectores funcionan | ✓ |
| US-E4-001 | E4 | Crear test de búsqueda "red" | 5 | **VALIDA** - Obtiene resultados de búsqueda | ✓ |
| US-E4-002 | E4 | Crear test de validación de título | 5 | **VALIDA** - Valida contra resultados reales | ✓ |

**Resumen**: ✅ Totalmente cubierta por 5 US (34 SP combinados)

---

### 🟡 RN-004: Relevancia de Resultados (Case-Insensitive)

**Descripción**: Al menos uno de los resultados contiene el término de búsqueda  
**Tipo**: Funcional (Core)  
**Criticidad**: P0 - CRÍTICA  
**Dominio**: Búsqueda Web

#### Historias de Usuario Relacionadas

| US ID | Épica | Título | Story Points | Relación | Estado |
|-------|-------|--------|--------------|----------|--------|
| US-E3-002 | E3 | Crear SearchSteps para búsqueda | 8 | **IMPLEMENTA** - `getSearchResults()` método base | ✓ |
| US-E4-001 | E4 | Crear test de búsqueda "red" | 5 | **VALIDA** - Usa `assertThat(results).anyMatch()` | ✓ |
| US-E5-001 | E5 | Crear test Screenplay de búsqueda | 8 | **VALIDA** - Test Screenplay valida relevancia | ✓ |
| US-E7-002 | E7 | Agregar datos parametrizados | 3 | **AMPLIA** - Prueba múltiples términos/relevancia | ✓ |

**Resumen**: ✅ Totalmente cubierta por 4 US (24 SP combinados)

---

### 🟠 RN-005: Información Contextual en Sidebar

**Descripción**: Sidebar muestra información sobre término buscado  
**Tipo**: Funcional (Contexto)  
**Criticidad**: P1 - ALTA  
**Dominio**: Búsqueda Web

#### Historias de Usuario Relacionadas

| US ID | Épica | Título | Story Points | Relación | Estado |
|-------|-------|--------|--------------|----------|--------|
| US-E2-002 | E2 | Crear SearchResultSidebar PageComponent | 5 | **IMPLEMENTA** - Encapsula sidebar heading selector | ✓ |
| US-E2-003 | E2 | Validar Page Objects con tests | 8 | **VALIDA** - Prueba que PageComponent funciona | ✓ |

**Resumen**: ⚠️ Parcialmente cubierta (2 US, 13 SP) - Componente existe pero sin tests de validación dinámica

**Nota**: SearchResultSidebar es opcional (no siempre presente en todos los resultados)

---

### 🔴 RN-006: Título de Página Menciona Término

**Descripción**: Título de página debe mencionar el término buscado  
**Tipo**: Funcional (Validación)  
**Criticidad**: P2 - MEDIA  
**Dominio**: Búsqueda Web

#### Historias de Usuario Relacionadas

| US ID | Épica | Título | Story Points | Relación | Estado |
|-------|-------|--------|--------------|----------|--------|
| US-E3-003 | E3 | Implementar getTitle() en SearchSteps | 5 | **IMPLEMENTA** - Método ```getTitle()``` | 🟠 PENDIENTE |
| US-E4-002 | E4 | Crear test de validación de título | 5 | **VALIDA** - Test `searchForGreenThings()` | 🟠 PENDIENTE |

**Resumen**: ⚠️ Parcialmente cubierta (2 US, 10 SP) - US-E3-003 está pendiente de implementación

**Bloqueador**: Método `getTitle()` NO implementado en SearchSteps.java (⚠️ L-001)

---

### 🟣 RN-N001: Configuración de Navegador

**Descripción**: Chrome headless 1000x800, incógnito, insecuro  
**Tipo**: Técnica (No-Funcional)  
**Criticidad**: P0 - CRÍTICA  
**Dominio**: Infraestructura

#### Historias de Usuario Relacionadas

| US ID | Épica | Título | Story Points | Relación | Estado |
|-------|-------|--------|--------------|----------|--------|
| US-E1-006 | E1 | Configurar serenity.conf para WebDriver y Chrome | 5 | **IMPLEMENTA** - Define todas las opciones | ✓ |
| US-E1-002 | E1 | Configurar Maven con dependencias de Serenity | 8 | **SOPORTA** - Incluye WebDriver Manager | ✓ |
| US-E1-003 | E1 | Configurar Gradle como build tool alternativo | 8 | **SOPORTA** - Incluye WebDriver Manager | ✓ |

**Resumen**: ✅ Totalmente cubierta por 3 US (21 SP combinados)

---

### 🟣 RN-N002: Timeouts y Esperas

**Descripción**: Esperas explícitas 10s, sin espera implícita  
**Tipo**: Técnica (No-Funcional)  
**Criticidad**: P1 - ALTA  
**Dominio**: Infraestructura

#### Historias de Usuario Relacionadas

| US ID | Épica | Título | Story Points | Relación | Estado |
|-------|-------|--------|--------------|----------|--------|
| US-E3-002 | E3 | Crear SearchSteps para búsqueda | 8 | **IMPLEMENTA** - `withTimeoutOf(10, SECONDS)` | ✓ |
| US-E4-001 | E4 | Crear test de búsqueda "red" | 5 | **VALIDA** - Test valida que espera funciona | ✓ |
| US-E4-002 | E4 | Crear test de validación de título | 5 | **VALIDA** - Test valida que espera funciona | ✓ |
| US-E1-007 | E1 | Configurar JUnit 5 Platform properties | 3 | **SOPORTA** - `parallel.enabled=false` | ✓ |

**Resumen**: ✅ Totalmente cubierta por 4 US (21 SP combinados)

---

### 🟣 RN-N003: Paralelismo

**Descripción**: Ejecución secuencial (no paralelo), 4 threads si se habilita  
**Tipo**: Técnica (No-Funcional)  
**Criticidad**: P3 - BAJA  
**Dominio**: Infraestructura

#### Historias de Usuario Relacionadas

| US ID | Épica | Título | Story Points | Relación | Estado |
|-------|-------|--------|--------------|----------|--------|
| US-E1-007 | E1 | Configurar JUnit 5 Platform properties | 3 | **IMPLEMENTA** - `parallel.enabled=false` default | ✓ |
| US-E7-001 | E7 | Habilitar ejecución paralela | 3 | **AMPLIA** - Permite habilitarlo futuramente | 🟠 FUTURO |

**Resumen**: ⚠️ Parcialmente cubierta (2 US, 6 SP) - Config base sí, paralelismo futuro

---

### 🟣 RN-N004: Reporte y Evidence

**Descripción**: Screenshots en fallos, HTML interactivo, pasos capturados  
**Tipo**: Técnica (No-Funcional)  
**Criticidad**: P1 - ALTA  
**Dominio**: Infraestructura

#### Historias de Usuario Relacionadas

| US ID | Épica | Título | Story Points | Relación | Estado |
|-------|-------|--------|--------------|----------|--------|
| US-E1-005 | E1 | Configurar archivo serenity.properties | 3 | **IMPLEMENTA** - `take.screenshots = FOR_FAILURES` | ✓ |
| US-E1-006 | E1 | Configurar serenity.conf para WebDriver y Chrome | 5 | **IMPLEMENTA** - Propiedades de reporte | ✓ |
| US-E6-001 | E6 | Configurar reportes Maven | 5 | **IMPLEMENTA** - Maven genera reportes HTML | ✓ |
| US-E6-002 | E6 | Configurar reportes Gradle | 5 | **IMPLEMENTA** - Gradle genera reportes HTML | ✓ |
| US-E6-003 | E6 | Personalizar reportes | 3 | **AMPLIA** - Branding/temas de reportes | 🟠 FUTURO |

**Resumen**: ✅ Totalmente cubierta por 5 US (21 SP combinados)

---

### 🟣 RN-N005: Compatibilidad

**Descripción**: Java 16+, Maven 3.6+, Gradle 7.x+, Chrome Latest  
**Tipo**: Técnica (No-Funcional)  
**Criticidad**: P0 - CRÍTICA  
**Dominio**: Infraestructura

#### Historias de Usuario Relacionadas

| US ID | Épica | Título | Story Points | Relación | Estado |
|-------|-------|--------|--------------|----------|--------|
| US-E1-001 | E1 | Crear estructura de directorios del proyecto | 3 | **SOPORTA** - Estructura Maven standard | ✓ |
| US-E1-002 | E1 | Configurar Maven con dependencias de Serenity | 8 | **IMPLEMENTA** - Maven 3.6+ compatible | ✓ |
| US-E1-003 | E1 | Configurar Gradle como build tool alternativo | 8 | **IMPLEMENTA** - Gradle 7.x+ compatible | ✓ |
| US-E1-004 | E1 | Crear Maven Wrapper para consistencia | 2 | **IMPLEMENTA** - Wrapper versionado | ✓ |
| US-E1-006 | E1 | Configurar serenity.conf para WebDriver y Chrome | 5 | **IMPLEMENTA** - WebDriver Manager auto-download | ✓ |

**Resumen**: ✅ Totalmente cubierta por 5 US (26 SP combinados)

---

## MATRIZ INVERSA: HISTORIAS DE USUARIO → REGLAS DE NEGOCIO

Esta matriz muestra qué reglas cubre cada historia de usuario.

### Épica E1: Configuración Base (34 SP)

| US ID | Título | RN Cubiertas | Criticidad |
|-------|--------|-------------|-----------|
| US-E1-001 | Estructura directorio | RN-N005 | P0 |
| US-E1-002 | Maven config | RN-N001, RN-N005 | P0 |
| US-E1-003 | Gradle config | RN-N001, RN-N005 | P0 |
| US-E1-004 | Maven Wrapper | RN-N005 | P0 |
| US-E1-005 | serenity.properties | RN-N004 | P0 |
| US-E1-006 | serenity.conf | RN-N001, RN-N004 | P0 |
| US-E1-007 | junit-platform.properties | RN-N002, RN-N003 | P0 |
| US-E1-008 | Logback config | (Soporte transversal) | P0 |
| US-E1-009 | README.md | (Documentación) | P1 |

**Cobertura E1**: 9 historias, **RN soportadas**: 7 de 11 (RN-001 a RN-006 NO cubiertas aún)

---

### Épica E2: Page Objects (21 SP)

| US ID | Título | RN Cubiertas | Criticidad |
|-------|--------|-------------|-----------|
| US-E2-001 | SearchForm PageObject | RN-001, RN-002, RN-003 | P0 |
| US-E2-002 | SearchResultSidebar PageComponent | RN-005 | P1 |
| US-E2-003 | Validar Page Objects | RN-003 (validación) | P1 |

**Cobertura E2**: 3 historias, **RN soportadas**: 3 de 11

---

### Épica E3: Steps/Actions Clásicos (26 SP)

| US ID | Título | RN Cubiertas | Criticidad |
|-------|--------|-------------|-----------|
| US-E3-001 | NavigateSteps | RN-001 | P0 |
| US-E3-002 | SearchSteps | RN-002, RN-003, RN-N002 | P0 |
| US-E3-003 | getTitle() en SearchSteps | RN-006 | P2 |
| US-E3-004 | NavigateActions (Screenplay) | RN-001 | P1 |
| US-E3-005 | SearchActions (Screenplay) | RN-002 | P1 |

**Cobertura E3**: 5 historias, **RN soportadas**: 5 de 11

---

### Épica E4: Tests Clásicos (13 SP)

| US ID | Título | RN Cubiertas | Criticidad |
|-------|--------|-------------|-----------|
| US-E4-001 | searchForRedThings() test | RN-002, RN-003, RN-004, RN-N002 | P1 |
| US-E4-002 | searchForGreenThings() test | RN-002, RN-003, RN-006, RN-N002 | P2 |
| US-E4-003 | Validar ejecución tests | (Validación transversal) | P1 |

**Cobertura E4**: 3 historias, **RN soportadas**: 5 de 11 (validación)

---

### Épica E5: Screenplay Pattern (21 SP)

| US ID | Título | RN Cubiertas | Criticidad |
|-------|--------|-------------|-----------|
| US-E5-001 | Test Screenplay búsqueda | RN-001, RN-002, RN-003, RN-004 | P2 |
| US-E5-002 | Validar pattern Screenplay | (Validación transversal) | P2 |
| US-E5-003 | Extensiones SearchActions | RN-002, RN-004 (extensibilidad) | P3 |

**Cobertura E5**: 3 historias, **RN soportadas**: 4 de 11

---

### Épica E6: Reportes (13 SP)

| US ID | Título | RN Cubiertas | Criticidad |
|-------|--------|-------------|-----------|
| US-E6-001 | Reportes Maven | RN-N004 | P1 |
| US-E6-002 | Reportes Gradle | RN-N004 | P1 |
| US-E6-003 | Personalizar reportes | RN-N004 (extensión) | P3 |

**Cobertura E6**: 3 historias, **RN soportadas**: 1 de 11 (RN-N004)

---

### Épica E7: Optimizaciones (8 SP)

| US ID | Título | RN Cubiertas | Criticidad |
|-------|--------|-------------|-----------|
| US-E7-001 | Paralelismo | RN-N003 | P3 |
| US-E7-002 | Tests parametrizados | RN-004 (extensión) | P3 |
| US-E7-003 | Scripts ejecución | (Tooling) | P3 |

**Cobertura E7**: 3 historias, **RN soportadas**: 2 de 11

---

## ANÁLISIS DE BRECHA (Gap Analysis)

### Cobertura por Tipo de Regla

| Tipo | Total RN | Cubiertas | Parciales | No Cubiertas | % Cobertura |
|------|----------|-----------|-----------|-------------|------------|
| **Funcionales** | 6 | 4 | 2 | 0 | 67% ⚠️ |
| **Técnicas** | 5 | 3 | 1 | 1 | 60% ⚠️ |
| **TOTAL** | **11** | **7** | **3** | **0** | **64%** ⚠️ |

### Reglas con Cobertura Incompleta

#### 🔴 **CRÍTICA: RN-006 (Título de Página Menciona Término)**

- **Estado**: PENDIENTE (código no implementado)
- **US Vinculadas**: 
  - US-E3-003: `getTitle()` method (PENDIENTE)
  - US-E4-002: `searchForGreenThings()` test (BLOQUEADO por US-E3-003)
- **Impacto**: 2 US = 10 Story Points no completos
- **Bloqueador**: Implementar `SearchSteps.getTitle()` retornando `driver.getTitle()`
- **Prioridad Recomendada**: P1 (promover de P2)

#### 🟡 **MEDIA: RN-005 (Sidebar Información)**

- **Estado**: Componente implementado pero sin validación completa
- **US Vinculadas**:
  - US-E2-002: PageComponent creado ✓
  - US-E2-003: Validación parcial
- **Limitación**: Sidebar NO siempre presente (componente opcional)
- **Nota**: Documento especifica que "Componente no siempre está presente"
- **Acción**: Agregar validación condicional si sidebar existe

#### 🟡 **MEDIA: RN-N003 (Paralelismo)**

- **Estado**: Default es secuencial, paralelismo es futuro
- **US Vinculadas**:
  - US-E1-007: Config base para NO paralelismo ✓
  - US-E7-001: Habilitar paralelismo (FUTURO)
- **Nota**: Por diseño, proyecto es secuencial inicialmente
- **Acción**: Documentar en constraints que se puede habilitar en E7

---

## MATRIZ DE TRAZABILIDAD COMPLETA

### Formato: RN → US → Épica

```
RN-001 (P0)
├─ US-E1-006 (E1, 5 SP) [IMPLEMENTA]
├─ US-E2-001 (E2, 8 SP) [IMPLEMENTA]
├─ US-E3-001 (E3, 5 SP) [IMPLEMENTA]
├─ US-E3-004 (E3, 3 SP) [IMPLEMENTA]
└─ US-E5-001 (E5, 8 SP) [VALIDA]
   ↓ DEPENDENCIAS: E1 → E2 → E3 → E5

RN-002 (P0)
├─ US-E2-001 (E2, 8 SP) [IMPLEMENTA]
├─ US-E3-002 (E3, 8 SP) [IMPLEMENTA]
├─ US-E3-005 (E3, 5 SP) [IMPLEMENTA]
├─ US-E4-001 (E4, 5 SP) [VALIDA]
├─ US-E4-002 (E4, 5 SP) [VALIDA]
└─ US-E5-001 (E5, 8 SP) [VALIDA]
   ↓ DEPENDENCIAS: E2 → E3 → E4/E5

RN-003 (P0)
├─ US-E2-001 (E2, 8 SP) [IMPLEMENTA]
├─ US-E3-002 (E3, 8 SP) [IMPLEMENTA]
├─ US-E2-003 (E2, 8 SP) [VALIDA]
├─ US-E4-001 (E4, 5 SP) [VALIDA]
└─ US-E4-002 (E4, 5 SP) [VALIDA]
   ↓ DEPENDENCIAS: E2 → E3 → E4

RN-004 (P0)
├─ US-E3-002 (E3, 8 SP) [IMPLEMENTA]
├─ US-E4-001 (E4, 5 SP) [VALIDA]
├─ US-E5-001 (E5, 8 SP) [VALIDA]
└─ US-E7-002 (E7, 3 SP) [AMPLIA]
   ↓ DEPENDENCIAS: E3 → E4/E5 → E7

RN-005 (P1)
├─ US-E2-002 (E2, 5 SP) [IMPLEMENTA]
└─ US-E2-003 (E2, 8 SP) [VALIDA]
   ↓ DEPENDENCIAS: E2

RN-006 (P2) ⚠️ INCOMPLETO
├─ US-E3-003 (E3, 5 SP) [IMPLEMENTA] - NO IMPLEMENTADO
└─ US-E4-002 (E4, 5 SP) [VALIDA] - BLOQUEADO
   ↓ DEPENDENCIAS: E3 → E4 (BLOQUEADA)

RN-N001 (P0)
├─ US-E1-006 (E1, 5 SP) [IMPLEMENTA]
├─ US-E1-002 (E1, 8 SP) [SOPORTA]
└─ US-E1-003 (E1, 8 SP) [SOPORTA]
   ↓ DEPENDENCIAS: E1

RN-N002 (P1)
├─ US-E3-002 (E3, 8 SP) [IMPLEMENTA]
├─ US-E4-001 (E4, 5 SP) [VALIDA]
├─ US-E4-002 (E4, 5 SP) [VALIDA]
└─ US-E1-007 (E1, 3 SP) [SOPORTA]
   ↓ DEPENDENCIAS: E1 → E3 → E4

RN-N003 (P3)
├─ US-E1-007 (E1, 3 SP) [IMPLEMENTA]
└─ US-E7-001 (E7, 3 SP) [AMPLIA]
   ↓ DEPENDENCIAS: E1 → E7 (futuro)

RN-N004 (P1)
├─ US-E1-005 (E1, 3 SP) [IMPLEMENTA]
├─ US-E1-006 (E1, 5 SP) [IMPLEMENTA]
├─ US-E6-001 (E6, 5 SP) [IMPLEMENTA]
├─ US-E6-002 (E6, 5 SP) [IMPLEMENTA]
└─ US-E6-003 (E6, 3 SP) [AMPLIA]
   ↓ DEPENDENCIAS: E1 → E6

RN-N005 (P0)
├─ US-E1-001 (E1, 3 SP) [SOPORTA]
├─ US-E1-002 (E1, 8 SP) [IMPLEMENTA]
├─ US-E1-003 (E1, 8 SP) [IMPLEMENTA]
├─ US-E1-004 (E1, 2 SP) [IMPLEMENTA]
└─ US-E1-006 (E1, 5 SP) [IMPLEMENTA]
   ↓ DEPENDENCIAS: E1
```

---

## IMPACTO EN ROADMAP

### Fase 1: Foundation (E1 + E2) - 55 SP

**RN Cubiertas al completar**:
- ✅ RN-001, RN-002, RN-003, RN-005
- ✅ RN-N001, RN-N004, RN-N005
- ⚠️ RN-N002, RN-N003 (parcial)
- ❌ RN-004, RN-006 (no cubiertas)

**Estado**: ~60% de cobertura RN

---

### Fase 2: Tests Clásicos (E3 + E4) - 39 SP

**RN Adicionales Cubiertas**:
- ✅ RN-004 (Relevancia)
- ✅ RN-N002 (Timeouts)
- ⚠️ RN-006 (BLOQUEADO: espera US-E3-003)

**Estado**: ~85% de cobertura RN (bloqueada en RN-006)

---

### Fase 3: Screenplay (E5) - 21 SP

**RN Validadas Adicionales**:
- ✓ RN-001, RN-002, RN-003, RN-004 (revalidación con patrón alterno)

**Estado**: ~85% de cobertura RN (sin cambios)

---

### Fase 4: Reportes (E6) - 13 SP

**RN Completas**:
- ✅ RN-N004 (reporte completo)

**Estado**: ~90% de cobertura RN

---

### Fase 5: Optimizaciones (E7) - 8 SP

**RN Adicionales**:
- ✅ RN-N003 (Paralelismo opcional)
- ✅ RN-004 (Validación parametrizada)

**Estado Final**: ✅ **100% cobertura RN**

---

## RECOMENDACIONES

### 🔴 CRÍTICA (Implementar inmediatamente)

1. **Promover US-E3-003 a P1**
   - Actualmente P2, debería ser P1
   - Bloquea US-E4-002 y RN-006
   - Implementar en Fase 2 (no Fase 3)
   - Estimación: 5 SP → puede agregarse a E3

### 🟡 MEDIA (Validar y documentar)

2. **Documentar limitación de RN-005**
   - Sidebar es componente OPCIONAL
   - Agregar validación condicional: `if (sidebar.isPresent())`
   - Actualizar test de US-E2-003

3. **Clarificar RN-N003 (Paralelismo)**
   - Documentar que default es secuencial
   - Paralelismo en E7 es FUTURO, no bloqueador
   - Añadir nota en CONSTRAINTS

### 🟢 BAJA (Verificar después)

4. **Validar traceabilidad bidireccional**
   - Cada US debe referenciar sus RN
   - Cada RN debe referenciar sus US
   - Actualizar documento cuando se implemente código

---

## RESUMEN EJECUTIVO

| Métrica | Valor |
|---------|-------|
| **Total Reglas de Negocio** | 11 |
| **RN Totalmente Cubiertas** | 7 (64%) |
| **RN Parcialmente Cubiertas** | 3 (27%) |
| **RN No Cubiertas** | 0 (0%) |
| **US Relacionadas** | 26 |
| **Story Points Alineados** | 136 |
| **Épicas Requeridas** | 7 |
| **Bloqueadores Identificados** | 1 (RN-006) |
| **Fase con Mayor Cobertura** | E1 + E2 (60%) |
| **Fase Final 100% Cobertura** | E7 |

---

**Documento Generado**: 2026-04-10  
**Versión**: 1.0  
**Estado**: Documento Vivo (actualizar con cada US completada)

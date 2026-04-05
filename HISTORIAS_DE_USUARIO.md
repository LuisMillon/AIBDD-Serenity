# HISTORIAS DE USUARIO Y ÉPICAS
**Serenity JUnit Page Objects Starter Project**

---

## Resumen Ejecutivo de Épicas

| Épica | Descripción | Story Points | Prioridad | Estado |
|-------|-----------|---|---|---|
| E1 | **Configuración Base del Proyecto** | 34 | P0 - Crítica | Not Started |
| E2 | **Implementación Page Objects** | 21 | P0 - Crítica | Not Started |
| E3 | **Acciones y Steps (Pattern Clásico)** | 26 | P1 - Alta | Not Started |
| E4 | **Tests de Búsqueda (Pattern Clásico)** | 13 | P1 - Alta | Not Started |
| E5 | **Actions y Tests (Pattern Screenplay)** | 21 | P2 - Media | Not Started |
| E6 | **Reportes y Configuración Avanzada** | 13 | P2 - Media | Not Started |
| E7 | **Optimizaciones y Extensibilidad** | 8 | P3 - Baja | Not Started |
| **TOTAL** | | **136** | | |

---

## ÉPICA E1: Configuración Base del Proyecto (34 SP)

**Objetivo**: Establecer la estructura base del proyecto con Maven, Gradle y configuración de dependencias

### US-E1-001: Crear estructura de directorios del proyecto
- **Prioridad**: P0 - Crítica
- **Story Points**: 3
- **Complejidad**: Baja

**Descripción**:  
Como desarrollador, quiero tener una estructura de directorios estándar de Java/Maven para que el proyecto sea fácil de organizar.

**Criterios de Aceptación**:
- ✓ Directorio `src/main/java/starter/` existe
- ✓ Directorio `src/test/java/starter/` existe
- ✓ Directorio `src/test/resources/` existe
- ✓ Subdirectorios: `pageobjects/`, `actions/`, `acceptancetests/`, `duckduckgo/` creados
- ✓ Archivo `.gitignore` incluye `target/`, `build/`, `.gradle/`, IDE files

---

### US-E1-002: Configurar Maven con dependencias de Serenity
- **Prioridad**: P0 - Crítica
- **Story Points**: 8
- **Complejidad**: Media

**Descripción**:  
Como ingeniero de automatización, quiero configurar Maven con todas las dependencias de Serenity BDD, JUnit 5 y herramientas relacionadas.

**Criterios de Aceptación**:
- ✓ `pom.xml` creado con estructura válida
- ✓ GroupId: `net.serenity-bdd.starter`, ArtifactId: `serenity-junit-starter`, Version: `1.0.0-SNAPSHOT`
- ✓ Serenity Core 4.0.15, JUnit 5.10.0 y AssertJ 3.22.0 declarados
- ✓ Setup plugins: Maven Surefire, Maven Failsafe
- ✓ `mvn clean verify` retorna BUILD SUCCESS

---

### US-E1-003: Configurar Gradle como build tool alternativo
- **Prioridad**: P0 - Crítica
- **Story Points**: 8
- **Complejidad**: Media

**Descripción**:  
Como usuario que prefiere Gradle, quiero `build.gradle` completamente configurado con las mismas dependencias que Maven.

**Criterios de Aceptación**:
- ✓ `build.gradle` creado con estructura válida
- ✓ Plugin `net.serenity-bdd.serenity-gradle-plugin:4.0.15` definido
- ✓ Todas las librerías versionadas en `ext {}` block
- ✓ `./gradlew clean build` retorna BUILD SUCCESSFUL

---

### US-E1-004: Crear Maven Wrapper para consistencia
- **Prioridad**: P0 - Crítica
- **Story Points**: 2
- **Complejidad**: Baja

**Descripción**:  
Como miembro del equipo, quiero usar Maven Wrapper para asegurar que todos usamos la misma versión de Maven.

**Criterios de Aceptación**:
- ✓ Scripts `mvnw` (Unix) y `mvnw.cmd` (Windows) presentes
- ✓ `./mvnw clean verify` funciona sin Maven instalado

---

### US-E1-005: Configurar archivo serenity.properties
- **Prioridad**: P0 - Crítica
- **Story Points**: 3
- **Complejidad**: Baja

**Descripción**:  
Como ingeniero de tests, quiero archivo `serenity.properties` para configuración global de Serenity.

**Criterios de Aceptación**:
- ✓ `serenity.properties` existe en raíz del proyecto
- ✓ Propiedades pueden ser sobrescritas por línea de comandos

---

### US-E1-006: Configurar serenity.conf para WebDriver y Chrome
- **Prioridad**: P0 - Crítica
- **Story Points**: 5
- **Complejidad**: Media

**Descripción**:  
Como ingeniero de tests, quiero `serenity.conf` con Chrome headless y opciones necesarias.

**Criterios de Aceptación**:
- ✓ Archivo `src/test/resources/serenity.conf` existe
- ✓ `driver = chrome`, `headless.mode = true` configurado
- ✓ Chrome options: `no-sandbox`, `disable-gpu`, `--window-size=1000,800`
- ✓ `take.screenshots = FOR_FAILURES` configurado

---

### US-E1-007: Configurar JUnit 5 Platform properties
- **Prioridad**: P0 - Crítica
- **Story Points**: 3
- **Complejidad**: Baja

**Descripción**:  
Como equipo de QA, quiero `junit-platform.properties` para configuración de ejecución.

**Criterios de Aceptación**:
- ✓ Archivo `src/test/resources/junit-platform.properties` existe
- ✓ `junit.jupiter.execution.parallel.enabled=false` establecido

---

### US-E1-008: Configurar Logging con Logback
- **Prioridad**: P0 - Crítica
- **Story Points**: 4
- **Complejidad**: Media

**Descripción**:  
Como desarrollador, quiero Logback en `logback-test.xml` para información de depuración.

**Criterios de Aceptación**:
- ✓ Archivo `src/test/resources/logback-test.xml` existe
- ✓ Appender CONSOLE configurado con patrón correcto
- ✓ Loggers Serenity con nivel INFO

---

### US-E1-009: Crear README.md principal
- **Prioridad**: P1 - Alta
- **Story Points**: 2
- **Complejidad**: Baja

**Descripción**:  
Como usuario nuevo, quiero README que explique qué es, cómo ejecutar y dónde encontrar reportes.

**Criterios de Aceptación**:
- ✓ `README.md` en raíz con instrucciones
- ✓ Comandos: `./mvnw clean verify` y `./gradlew test`
- ✓ Ubicación de reportes especificada

---

## ÉPICA E2: Implementación Page Objects (21 SP)

### US-E2-001: Crear SearchForm PageObject
- **Prioridad**: P0 - Crítica
- **Story Points**: 8
- **Complejidad**: Media

**Descripción**:  
Como ingeniero de automatización, quiero `SearchForm` PageObject que encapsule selectores de DuckDuckGo.

**Criterios de Aceptación**:
- ✓ Clase `SearchForm extends PageObject` en `src/test/java/starter/pageobjects/`
- ✓ `@DefaultUrl("https://duckduckgo.com/")` presente
- ✓ Selectores: `SEARCH_FIELD = By.name("q")`, `SEARCH_BUTTON`, `ARTICLE_HEADINGS`
- ✓ Compila sin errores

---

### US-E2-002: Crear SearchResultSidebar PageComponent
- **Prioridad**: P1 - Alta
- **Story Points**: 5
- **Complejidad**: Baja

**Descripción**:  
Como ingeniero, quiero `SearchResultSidebar` PageComponent que encapsule el sidebar.

**Criterios de Aceptación**:
- ✓ Clase `SearchResultSidebar extends PageComponent` en `src/test/java/starter/duckduckgo/`
- ✓ Método `public String heading()` retorna texto del heading
- ✓ Selector CSS `[data-testid=about] h2` usado

---

### US-E2-003: Validar Page Objects con tests
- **Prioridad**: P1 - Alta
- **Story Points**: 8
- **Complejidad**: Media

**Descripción**:  
Como QA, quiero verificar que Page Objects inicializan correctamente contra DuckDuckGo real.

**Criterios de Aceptación**:
- ✓ SearchForm localiza elementos correctamente
- ✓ Selector de botón funciona
- ✓ Inyección de WebDriver funciona

---

## ÉPICA E3: Acciones y Steps (Pattern Clásico) (26 SP)

### US-E3-001: Crear NavigateSteps
- **Prioridad**: P0 - Crítica
- **Story Points**: 5
- **Complejidad**: Baja

**Descripción**:  
Como ingeniero de tests, quiero `NavigateSteps` para abrir DuckDuckGo con reporta automático.

**Criterios de Aceptación**:
- ✓ Clase `NavigateSteps extends UIInteractionSteps`
- ✓ `@Step("User opens the home page") void opensTheHomePage()`
- ✓ Llama `searchForm.open()`

---

### US-E3-002: Crear SearchSteps para búsqueda
- **Prioridad**: P0 - Crítica
- **Story Points**: 8
- **Complejidad**: Media

**Descripción**:  
Como ingeniero, quiero `SearchSteps` con métodos para búsqueda, espera y obtención de resultados.

**Criterios de Aceptación**:
- ✓ Método `searchForTerm(String)` ingresa término y espera 10 segundos
- ✓ Método `getSearchResults()` retorna `List<String>`
- ✓ Usa espera explícita con `withTimeoutOf()`

---

### US-E3-003: Implementar getTitle() en SearchSteps
- **Prioridad**: P2 - Media
- **Story Points**: 5
- **Complejidad**: Media

**Descripción**:  
Como ingeniero, quiero implementar `getTitle()` que retorna el título de página.

**Criterios de Aceptación**:
- ✓ Método `@Step("Get page title") String getTitle()` implementado
- ✓ Retorna `getDriver().getTitle()`
- ✓ Usado en test `searchForGreenThings()`

---

### US-E3-004: Crear NavigateActions (Screenplay)
- **Prioridad**: P1 - Alta
- **Story Points**: 3
- **Complejidad**: Baja

**Descripción**:  
Como arquitecto, quiero `NavigateActions` para Screenplay pattern que abra URL directamente.

**Criterios de Aceptación**:
- ✓ Clase `NavigateActions extends UIInteractions` en `duckduckgo/`
- ✓ Método `toTheDuckDuckGoSearchPage()` llama `openUrl()`

---

### US-E3-005: Crear SearchActions (Screenplay)
- **Prioridad**: P1 - Alta
- **Story Points**: 5
- **Complejidad**: Media

**Descripción**:  
Como arquitecto, quiero `SearchActions` para Screenplay usando selectores directos.

**Criterios de Aceptación**:
- ✓ Clase `SearchActions extends UIInteractions`
- ✓ Método `byKeyword(String)` usa `$("#searchbox_input")`
- ✓ Envía keyword + `Keys.ENTER`

---

## ÉPICA E4: Tests de Búsqueda (Pattern Clásico) (13 SP)

### US-E4-001: Crear test de búsqueda "red"
- **Prioridad**: P1 - Alta
- **Story Points**: 5
- **Complejidad**: Media

**Descripción**:  
Como ingeniero, quiero test `searchForRedThings()` que valide búsqueda por "red".

**Criterios de Aceptación**:
- ✓ Test en `WhenSearchingForTerms` en `acceptancetests/`
- ✓ `@ExtendWith(SerenityJUnit5Extension.class)` presente
- ✓ Busca "red" y valida que al menos un resultado lo contiene
- ✓ Test pasa contra DuckDuckGo real

---

### US-E4-002: Crear test de validación de título
- **Prioridad**: P2 - Media
- **Story Points**: 5
- **Complejidad**: Media

**Descripción**:  
Como ingeniero, quiero test `searchForGreenThings()` que valide que página menciona término.

**Criterios de Aceptación**:
- ✓ Test método `searchForGreenThings()`
- ✓ Busca "green" y valida que título contiene "green"
- ✓ Usa `getTitle().containsIgnoringCase()`

---

### US-E4-003: Validar ejecución de tests clásicos
- **Prioridad**: P1 - Alta
- **Story Points**: 3
- **Complejidad**: Baja

**Descripción**:  
Como operador, quiero ejecutar tests y confirmar que pasan contra DuckDuckGo real.

**Criterios de Aceptación**:
- ✓ `./mvnw clean verify` ejecuta 2 tests
- ✓ Al menos 1 test retorna PASSED
- ✓ Reportes de Serenity generados

---

## ÉPICA E5: Actions y Tests (Pattern Screenplay) (21 SP)

### US-E5-001: Crear test Screenplay de búsqueda
- **Prioridad**: P2 - Media
- **Story Points**: 8
- **Complejidad**: Media

**Descripción**:  
Como arquitecto, quiero `WhenSearchingByKeyword` con Screenplay pattern buscando "Cucumber".

**Criterios de Aceptación**:
- ✓ Clase en `src/test/java/starter/duckduckgo/`
- ✓ WebDriver inyectado con `@Managed(driver = "chrome")`
- ✓ Test ejecuta y muestra pasos BDD

---

### US-E5-002: Validar pattern Screenplay
- **Prioridad**: P2 - Media
- **Story Points**: 5
- **Complejidad**: Media

**Descripción**:  
Como QA, quiero ejecutar test Screenplay y ver reportes con lenguaje natural.

**Criterios de Aceptación**:
- ✓ Test ejecuta sin excepciones
- ✓ Reportes muestran pasos con lenguaje natural
- ✓ Screenshots capturados en caso de fallo

---

### US-E5-003: Crear extensiones de SearchActions
- **Prioridad**: P3 - Baja
- **Story Points**: 8
- **Complejidad**: Baja

**Descripción**:  
Como arquitecto, quiero que `SearchActions` sea extensible para más búsquedas.

**Criterios de Aceptación**:
- ✓ Estructura permite agregar métodos fácilmente
- ✓ Patrón @Step consistente

---

## ÉPICA E6: Reportes y Configuración Avanzada (13 SP)

### US-E6-001: Configurar reportes Maven
- **Prioridad**: P1 - Alta
- **Story Points**: 5
- **Complejidad**: Media

**Descripción**:  
Como operador, quiero que `mvn clean verify` genere reportes en `target/site/serenity/`.

**Criterios de Aceptación**:
- ✓ Plugin Serenity Maven configurado
- ✓ Reportes generados con `index.html`
- ✓ Pasos individuales documentados

---

### US-E6-002: Configurar reportes Gradle
- **Prioridad**: P1 - Alta
- **Story Points**: 5
- **Complejidad**: Media

**Descripción**:  
Como usuario Gradle, quiero que `gradlew test` genere reportes en `build/reports/serenity/`.

**Criterios de Aceptación**:
- ✓ Plugin Serenity Gradle configurado
- ✓ Task `aggregate` ejecuta automáticamente
- ✓ Reportes generados en ubicación correcta

---

### US-E6-003: Personalizar reportes
- **Prioridad**: P3 - Baja
- **Story Points**: 3
- **Complejidad**: Baja

**Descripción**:  
Como manager, quiero personalizar reportes con tema o branding.

**Criterios de Aceptación**:
- ✓ Reportes con título/versión del proyecto
- ✓ (Opcional) Colores/temas aplicados

---

## ÉPICA E7: Optimizaciones y Extensibilidad (8 SP)

### US-E7-001: Habilitar ejecución paralela
- **Prioridad**: P3 - Baja
- **Story Points**: 3
- **Complejidad**: Media

**Descripción**:  
Como operador, quiero habilitar ejecución paralela para reducir tiempo de suite.

**Criterios de Aceptación**:
- ✓ `junit-platform.properties`: `parallel.enabled=true`
- ✓ Tests ejecutan en 4 threads paralelos
- ✓ Todos pasan en paralelo

---

### US-E7-002: Agregar datos parametrizados
- **Prioridad**: P3 - Baja
- **Story Points**: 3
- **Complejidad**: Media

**Descripción**:  
Como ingeniero, quiero tests parametrizados para múltiples términos sin duplicar código.

**Criterios de Aceptación**:
- ✓ Test usa `@ParameterizedTest`
- ✓ Prueba con múltiples términos
- ✓ Reportes muestran múltiples ejecuciones

---

### US-E7-003: Crear script de ejecución rápida
- **Prioridad**: P3 - Baja
- **Story Points**: 2
- **Complejidad**: Baja

**Descripción**:  
Como developer, quiero script para ejecutar tests y abrir reportes automáticamente.

**Criterios de Aceptación**:
- ✓ Script `run-tests.sh` (Unix) y `run-tests.bat` (Windows)
- ✓ Abre reporte en navegador después de ejecutar

---

## Roadmap Resumen

### Fase 1: Foundation (Semanas 1-2) - 55 SP
- E1: Configuración Base (34 SP)
- E2: Page Objects (21 SP)

### Fase 2: Tests Clásicos (Semanas 3-4) - 39 SP
- E3: Steps Clásicos (26 SP)
- E4: Tests Clásicos (13 SP)

### Fase 3: Pattern Moderno (Semana 5) - 21 SP
- E5: Screenplay Pattern (21 SP)

### Fase 4: Reportes (Semana 6) - 13 SP
- E6: Reportes (13 SP)

### Fase 5: Optimización (Semana 7+) - 8 SP
- E7: Extensibilidad (8 SP)

**Duración Total**: 6-7 semanas (1 developer dedicado)

---

**Resumen Ejecutivo**:
- **Total Historias de Usuario**: 26 US
- **Total Story Points**: 136 SP
- **Velocidad Estimada**: 30-35 SP/semana
- **Equipo Recomendado**: 1 Ingeniero QA dedicado

**Documento Generado**: 05 de Abril de 2026  
**Versión del Proyecto**: 1.0.0-SNAPSHOT  
**Stack**: Serenity BDD 4.0.15 + JUnit 5 5.10.0 + Java 16

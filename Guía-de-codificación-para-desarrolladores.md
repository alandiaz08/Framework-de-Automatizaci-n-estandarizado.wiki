## Introducción

Este documento cubre las pautas y convenciones del marco de trabajo. Sirve como guía completa sobre cómo este marco puede estandarizarse con algunas reglas básicas y fundamentales. 

1. [Convenciones de Nombres](#Convenciones-de-Nombres)
2. [Utilización de Informes de Pruebas y Registros](#Utilización-de-Informes-de-Pruebas-y-Registros)
3. [Soporte Multilingüe y Limitaciones en las Afirmaciones](#Soporte-Multilingüe-y-Limitaciones-en-las-Afirmaciones)
4. [Uso de Enumeraciones](#Uso-de-Enumeraciones)
5. [Definición Explícita de Funciones de Encendido y Apagado](#Definición-Explícita-de-Funciones-de-Encendido-y-Apagado)
6. [isLoaded vs Esperas Explícitas](#isLoaded-vs-Esperas-Explícitas)
7. [FluentInterface](#FluentInterface)
8. [Excepciones](#Excepciones)

<p align="center">
<img src="images/guidelineCards.png" width="500px" height="500px"  border="5"/>
</p>

## Convenciones de Nombres

### Getters

Los getters deben usarse cuando hay un valor que obtener de la aplicación, por ejemplo, cuando se necesita extraer el nombre del restaurante de la página del restaurante, use,

>  **get +(Nombre del valor)**  
getRestaurantName() 

### Métodos que realizan una acción específica 

Cuando un método realiza una tarea específica, asegúrese de colocar el verbo como prefijo. Por ejemplo, cuando hay una acción para ingresar un valor en el cuadro de texto, use, 

>  **verbo de acción +(sujeto sobre el cual se realiza la acción)**  
enterUserName(userName) 

Algunas de las acciones comúnmente realizadas y sus verbos asociados en nuestro marco son ,

| Acción a realizar                         | Verbos          |
| ------------------------------------------| --------------- | 
| Checkbox                                  | check/uncheck   |
| Radio                                     | select          | 
| DropDown                                  | select          |
| TextBox                                   | enter           |
| Abrir un enlace/menú/página/sección       | open            |
| Continuar la acción a la siguiente página | continue        |

### Métodos booleanos 

Use is/has cuando tenga que devolver un valor booleano. 

>  is/has+(Nombre del valor)  
hasCuisine(), hasOffer(), isSnackBarClosed() , isStatusUpdated()

### Casos de Prueba

* Construya un caso de prueba comenzando con el nombre del grupo al que pertenece.
Ejemplo: Asegúrese de que todas las pruebas de reserva comiencen con "booking", las pruebas de clientes con "customer".

* Después del nombre del grupo, use un verbo (verificar, modificar, cancelar, iniciar sesión, etc.) y continúe el resto con algunos detalles especiales (mientras ya está registrado, usando cuenta de Facebook, etc.)

**Excepciones**:  Si el propósito principal de un escenario de prueba no está relacionado con el grupo al que pertenece,
Por ejemplo, en el grupo de reservas, optinVerificationBookingModalNewUser no prueba una reserva, sino que verifica la función de optin/optout en el bookingModal, siéntase libre de cambiar la regla y resaltar el propósito principal de la prueba como prefijo. 


**Puntos a Notar:**

* Siempre asegúrese de nombrar un método basado en la acción que realiza para una mejor comprensión.
* Cuando esté reutilizando un método en un componente en una página, es obligatorio tener nombres similares para garantizar la uniformidad.
* Asegúrese de construir un nombre de caso de prueba de tal manera que explique lo que hace la prueba.

## Utilización de Informes de Pruebas y Logs

Para entender el flujo del código y/o depurar un problema, hacemos uso de informes de pruebas y logs para registrar cada paso a medida que se ejecuta. Hay algunos casos específicos donde un informe de pruebas es útil y algunos casos donde se utiliza un log.

![LogVsTestReport](images/LogVsTestReport.png)

### ¿Dónde y cuándo usar Informes de Pruebas y Logs? 

* El inicio de cada acción debe describirse en un nivel alto y debe realizarse mediante TestReport.addInfoToReport(msg, parámetro). En nuestro marco, la mayoría de los métodos comienzan a ejecutarse en la clase Página. Por lo tanto, cada método de clase de página debe informarse en su extensión.
Cada afirmación en un caso de prueba debe registrarse en un TestReporter..

* Logger resulta útil para describir cada paso de un método. La mayoría de los componentes de nuestro marco tienen una implementación de método completa que debe registrarse en un registro. Utilice el registrador para registrar y depurar pasos detallados.

Ejemplo: considere la acción de ingresar el nombre del restaurante en el campo "qué" de la página de inicio.

La reportera de la prueba debe tener la **información de alto nivel** que se está ingresando un valor en el campo.    

```
  public HomePage enterWhat(String what) {
    TestReporter.addInfoToReport("Enter what: " + what);
    searchComponent.enterWhat(what);
    return this;
  }
```
La maderera debe tener toda los **detalles de bajo nivel** como **antes de la acción, acción actual y después de la acción.** 

```
 public void enterWhat(String what) {
    logger.debug("Enter what: {}", what);
    WebElement whatInput = container.findElement(whatInputBy);

    String whatInputContent = whatInput.getAttribute(VALUE_ATTRIBUTE);
    if (!Strings.isNullOrEmpty(whatInputContent)) {
      logger.debug("The what field contains the text: {}", whatInputContent);
      clearWhat();
    }

    whatInput.sendKeys(what);
    logger.debug("Entered '{}' in what field", what);
    container.findElement(labelWhatBy).click();
  }
```

```
  public SideMenu openSideMenu() {
    TestReporter.addInfoToReport("Open Side Menu");
    logger.debug("Click side menu button");
    container.findElement(sideMenuButtonBy).click();
    logger.debug("Wait until side menu is visible");
    WebDriverWait wait = new WebDriverWait(DriverBase.getDriver(), PANEL_MENU_TIMEOUT);
    WebElement sideMenuContainer =
        wait.until(ExpectedConditions.visibilityOfElementLocated(sideMenuContainerBy));
    logger.debug("Side menu is visible");
    SideMenu sideMenu = new SideMenu(sideMenuContainer);
    sideMenu.get();
    return sideMenu;
  }

```

**Excepciones**: Los métodos get no deben informarse mediante el informe de prueba porque se informan en la sección de aserción de la clase de prueba. 

**Puntos a tener en cuenta:**
* Al crear una nueva prueba, lea el informe de la prueba y debe estar bien escrito en inglés, conciso y sin ambigüedades.

## Uso de enumeraciones

Una `enum` es una clase especial que contiene un grupo de constantes. Una enumeración se puede usar cuando es necesario restringir un valor de entrada a un conjunto específico de valores.

Ejemplo: UserRole puede ser solo uno de los tres valores (Admin, camarero y gerente). Entonces, en lugar de proporcionar una entrada codificada para la acción o tener funciones separadas para cada valor, podemos definir una enumeración y una única función.

**Puntos a tener en cuenta:**
* Los nombres de las enumeraciones siempre deben estar en inglés.
* En nuestro marco, la mayoría de las enumeraciones se utilizan para proporcionar entradas para un menú desplegable y para elementos con diferentes estados.

## Definición explícita de funciones de encendido y apagado.

Algunos escenarios implican habilitar/deshabilitar un elemento que opera en casillas de verificación, botones de opción y elementos de alternancia. En lugar de definir una única función, es necesario definir explícitamente 2 funciones para ambas operaciones (encendido/apagado) por separado para mejorar la legibilidad del código.

Ejemplo-
* enableOnlineReservations(),disableOnlineReservations()
* checkReconfirmByEmail() , uncheckReconfirmByEmail()

## Esperas explícitas

ExplicitWaits: la espera explícita es un grupo de esperas especiales definidas en Selenium para garantizar que la carga de una página esté sincronizada con la carga de un elemento. Al utilizar la carga de elementos, se pueden definir condiciones esperadas específicas como `visibilityofElementLocated()`,`elementToBeClickable()` y mucho más. El controlador espera un período predefinido antes de lanzar una excepción.

## Interfaz fluida

En este framework, los casos de prueba se construyen utilizando una metodología de implementación llamada **FluentInterface** donde cada método se encadena al anterior para crear un flujo. El objetivo de esto es mejorar la legibilidad del código.
Example -

```
    BookingCustomerInfoModal bookingCustomerInfoModal = restaurantPage.book()
        .selectPax(pax)
        .selectFirstAvailableDate()
        .selectFirstAvailableService()
        .selectFirstAvailableHour()
        .selectNoSpecialOffer()
        .continueBookingNotLoggedIn()
        .enterEmail(account.email())
        .continueToBookingCustomerInfo();

```

Para saber más, visite los siguientes enlaces., 

* [FluentInterface-Ref-1](https://en.wikipedia.org/wiki/Fluent_interface)
* [FluentInterface-Ref-2](https://martinfowler.com/bliki/FluentInterface.html)

**Puntos a tener en cuenta**
* Asegúrese siempre de que el valor de retorno del método anterior sea referencial al método actual y que los métodos estén encadenados según el flujo del escenario.

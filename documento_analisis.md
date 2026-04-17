# Documento de Análisis Técnico: Inventario de Productos

**Asignatura:** Desarrollo de Aplicaciones Móviles
**Unidad Temática:** III. Programación de aplicaciones móviles
**Autor:** Raúl Iván Herrera González (y Equipo)
**Modalidad:** Proyecto en equipos - Evaluación sumativa de unidad

---

## 1. Descripción general del funcionamiento

La aplicación "Inventario de Productos" permite gestionar un catálogo en tiempo real a través de las operaciones fundamentales de datos (Crear, Leer, Actualizar y Eliminar). En la pantalla principal, el sistema despliega el stock actual organizado a través de tarjetas con la información detallada (nombre, precio, cantidad en inventario y categoría). Adicionalmente, cuenta con un motor de búsqueda que filtra dinámicamente la lista por coincidencias de texto.

El sistema también permite registrar ingresos a través de la opción "Agregar", que despliega un formulario. Este formulario valida reglas de negocio básicas: asegura que no existan atributos vacíos ni se ingresen cantidades incongruentes, como precios negativos, permitiendo de manera opcional vincular una imagen. Del mismo modo, el usuario puede manipular los datos directamente desde las opciones rápidas de edición y borrado localizadas en la vista de tarjetas.

---

## 2. Diagrama de navegación entre pantallas

La estructura visual se levantó utilizando `React Navigation` bajo el patrón de "Stack" (Pila), la cual enruta las vistas superponiéndolas de manera intuitiva para que el usuario siempre pueda retroceder en su flujo.

A continuación, se muestra el esquema gráfico de la navegación entre nuestras dos pantallas principales:

```text
┌────────────────────────────────────────────────────────┐
│               App.js (Navigation Container)            │
└───────────────────────────┬────────────────────────────┘
                            ▼
               ┌────────────────────────┐
               │    Stack.Navigator     │
               └────────────┬───────────┘
                            │
            (Ruta Base)     ▼     
               ┌────────────────────────┐
   ┌───────────┤ HomeScreen (Catálogo)  ├───────────┐
   │           └────────────┬───────────┘           │
   │                        │                       │
   │ Botón Flotante         │   Botón de 'Editar'   │
   │        '+'             │       en la Tarjeta   │
   │                        ▼                       │
   │           ┌────────────────────────┐           │
   └──────────►│      FormScreen        │◄──────────┘
               │(Formulario de Producto)│
               └────────────┬───────────┘
                            │
                            ▼
          (Botón 'Guardar' / navigation.goBack)
             Regresa a HomeScreen con Estado Nuevo
```

---

## 3. Explicación de las decisiones técnicas

### Componente Reutilizable Requerido
En lugar de cargar toda la programación visual en la vista principal, se cumplió la consigna de modularizar la interfaz mediante la creación del componente reutilizable explícito **`<ProductoCard />`**. Este componente se encarga exclusivamente de renderizar los detalles estéticos de cada producto y sus respectivos botones de borrar/editar. Al hacerlo reutilizable, la lista del inventario solo debe invocar `<ProductoCard />` múltiples veces pasándole el objeto, garantizando que todo el entorno gráfico mantenga una estandarización y permitiendo escalabilidad a futuro.

### Manejo del estado principal (`useState`)
El estado de la aplicación (los datos de los productos) reside en el componente de mayor jerarquía visual: `HomeScreen.js`. 

Seleccionamos emplear el hook de React **`useState`** centralizado aquí como nuestra "Base de datos temporal", debido a que, a diferencia de simples variables locales, `useState` informa a React de que hay datos cambiantes, forzando un repintado automático de la pantalla cada que hacemos un Cambio.

**Ejemplo de nuestra variable de estado principal:**
```javascript
// Memoria que almacena el flujo del catálogo
const [productos, setProductos] = useState([
  { id: '1', nombre: 'Laptop', precio: '15500', cantidad: '12', categoria: 'Electrónica' }
]);
```
Se escogió este enfoque para evitar usar administradores complejos (como Redux) que la app todavía no requiere. Para que la `FormScreen` pueda guardar cosas nuevas, se le comparte el `setProductos` a través de los atributos de la navegación (`route.params.onGuardar`).

### Estructura de las funciones CRUD
*   **Crear (Create) y Actualizar (Update):** Ambas operaciones se encapsulan en la función `guardarProducto()`. El código revisa: si los datos que llegaron del formulario ya tienen un `id`, hace un mapeo (`.map`) y reemplaza ese producto predeterminado; si no tienen `id`, se trata de uno nuevo, y lo fusiona al final de la lista haciendo un *"Spread Operator"* (`...prev`) y asignándole un identificador con `Date.now()`.
*   **Leer (Read):** Funciona a través de la constante `productosFiltrados`, que analiza nuestro `useState` con un método `.filter()` buscando coincidencias de nuestras letras. Todo el código resultante termina leyéndose sin error directamente en el objeto `<FlatList>` nativo.
*   **Eliminar (Delete):** Mediante la escucha de una alerta de comprobación (`Alert.alert`), el código rescata la función `.filter()` reescribiendo la variable maestra de `productos` ignorando al `id` seleccionado para eliminar, lo que quita la tarjeta al instante del mapa celular sin necesidad de métodos forzosos.

---

## 4. Principales dificultades encontradas y cómo se resolvieron

1. **Gestión de Cadenas Numéricas y Espacios Vacíos:**  
   * **Dificultad:** Evitar que el sistema colapsara mediante la adición de productos con "precios texto", "cantidades negativas" o espacios en blanco por accidente.
   * **Resolución:** Antes de guardar dentro del formulario, se aplicaron combinaciones del método limpiador `.trim()` y sentencias verificadoras `isNaN()`. Si el dato provisto no es numérico entero o está fuera de rango general, una función estricta congela el paso de vista regresando Alertas de seguridad, evitando datos corruptos al arreglo.

2. **Permisos de Archivos Asíncronos (Aparición de Errores):**  
   * **Dificultad:** El acceso a la biblioteca para elegir imágenes detonaba cierres en el emulador por carencia intrínseca de permisos del usuario.
   * **Resolución:** Implementamos uso del paquete explícito `expo-image-picker`. Detenemos el código asíncronamente implementando un `await requestMediaLibraryPermissionsAsync()` para preguntar al celular primero, asegurando una vía pacífica a los controles iOS/Android.

---

## 5. Entregables

A continuación se encuentran los vínculos oficiales para la revisión técnica de este proyecto por el equipo revisor/docente:

* **Repositorio de GitHub (Código Fuente):**  
  [https://github.com/Cindy-Reyes/evaluacion_final](https://github.com/Cindy-Reyes/evaluacion_final)

* **Archivo `.ZIP` del Proyecto completo (Google Drive):**  
  [ __INSERTA AQUÍ TU LINK DE DRIVE__ ]

* **Video de Exposición del Equipo:**  
  [ __INSERTA AQUÍ TU LINK DEL VIDEO__ ]

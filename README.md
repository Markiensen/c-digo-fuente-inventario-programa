#include <stdio.h>
#include <string.h>

#define MAX_PRODUCTOS 100
#define LONG_NOMBRE 50
#define LONG_CATEGORIA 30

typedef struct {
    int id;
    char nombre[LONG_NOMBRE];
    char categoria[LONG_CATEGORIA];
    int cantidad;
    float precio;
} Producto;

// Variables globales
Producto inventario[MAX_PRODUCTOS];
int totalProductos = 0;

// Prototipos
void mostrarMenu(void);
void agregarProducto(void);
void eliminarProducto(void);
void buscarProducto(void);
void listarProductos(void);
void actualizarStock(void);
int buscarIndicePorID(int id);
void limpiarBuffer(void);

int main(void) {
    int opcion;

    do {
        mostrarMenu();
        printf("Seleccione una opcion: ");
        scanf("%d", &opcion);
        limpiarBuffer();

        switch (opcion) {
            case 1:
                agregarProducto();
                break;
            case 2:
                eliminarProducto();
                break;
            case 3:
                buscarProducto();
                break;
            case 4:
                listarProductos();
                break;
            case 5:
                actualizarStock();
                break;
            case 6:
                printf("\nSaliendo del sistema...\n");
                break;
            default:
                printf("\nOpcion no valida.\n");
        }

    } while (opcion != 6);

    return 0;
}

void mostrarMenu(void) {
    printf("\n=========================================\n");
    printf(" SISTEMA DE GESTION DE INVENTARIOS\n");
    printf("=========================================\n");
    printf("1. Agregar producto\n");
    printf("2. Eliminar producto\n");
    printf("3. Buscar producto\n");
    printf("4. Listar productos\n");
    printf("5. Actualizar stock\n");
    printf("6. Salir\n");
    printf("=========================================\n");
}

void agregarProducto(void) {
    Producto nuevo;

    if (totalProductos >= MAX_PRODUCTOS) {
        printf("\nNo se pueden agregar mas productos.\n");
        return;
    }

    printf("\n--- AGREGAR PRODUCTO ---\n");

    printf("ID del producto: ");
    scanf("%d", &nuevo.id);
    limpiarBuffer();

    if (buscarIndicePorID(nuevo.id) != -1) {
        printf("Error: ya existe un producto con ese ID.\n");
        return;
    }

    printf("Nombre del producto: ");
    fgets(nuevo.nombre, LONG_NOMBRE, stdin);
    nuevo.nombre[strcspn(nuevo.nombre, "\n")] = '\0';

    printf("Categoria: ");
    fgets(nuevo.categoria, LONG_CATEGORIA, stdin);
    nuevo.categoria[strcspn(nuevo.categoria, "\n")] = '\0';

    printf("Cantidad: ");
    scanf("%d", &nuevo.cantidad);

    printf("Precio: ");
    scanf("%f", &nuevo.precio);
    limpiarBuffer();

    inventario[totalProductos] = nuevo;
    totalProductos++;

    printf("\nProducto agregado correctamente.\n");
}

void eliminarProducto(void) {
    int id, indice, i;

    if (totalProductos == 0) {
        printf("\nNo hay productos registrados.\n");
        return;
    }

    printf("\nIngrese el ID del producto a eliminar: ");
    scanf("%d", &id);
    limpiarBuffer();

    indice = buscarIndicePorID(id);

    if (indice == -1) {
        printf("Producto no encontrado.\n");
        return;
    }

    for (i = indice; i < totalProductos - 1; i++) {
        inventario[i] = inventario[i + 1];
    }

    totalProductos--;
    printf("Producto eliminado correctamente.\n");
}

void buscarProducto(void) {
    int id, indice;

    if (totalProductos == 0) {
        printf("\nNo hay productos registrados.\n");
        return;
    }

    printf("\nIngrese el ID del producto a buscar: ");
    scanf("%d", &id);
    limpiarBuffer();

    indice = buscarIndicePorID(id);

    if (indice == -1) {
        printf("Producto no encontrado.\n");
        return;
    }

    printf("\n--- PRODUCTO ENCONTRADO ---\n");
    printf("ID: %d\n", inventario[indice].id);
    printf("Nombre: %s\n", inventario[indice].nombre);
    printf("Categoria: %s\n", inventario[indice].categoria);
    printf("Cantidad: %d\n", inventario[indice].cantidad);
    printf("Precio: %.2f\n", inventario[indice].precio);
}

void listarProductos(void) {
    int i;

    if (totalProductos == 0) {
        printf("\nNo hay productos registrados.\n");
        return;
    }

    printf("\n--- LISTADO DE PRODUCTOS ---\n");

    for (i = 0; i < totalProductos; i++) {
        printf("\nProducto #%d\n", i + 1);
        printf("ID: %d\n", inventario[i].id);
        printf("Nombre: %s\n", inventario[i].nombre);
        printf("Categoria: %s\n", inventario[i].categoria);
        printf("Cantidad: %d\n", inventario[i].cantidad);
        printf("Precio: %.2f\n", inventario[i].precio);
        printf("-----------------------------------\n");
    }
}

void actualizarStock(void) {
    int id, indice, nuevaCantidad;

    if (totalProductos == 0) {
        printf("\nNo hay productos registrados.\n");
        return;
    }

    printf("\nIngrese el ID del producto: ");
    scanf("%d", &id);
    limpiarBuffer();

    indice = buscarIndicePorID(id);

    if (indice == -1) {
        printf("Producto no encontrado.\n");
        return;
    }

    printf("Nueva cantidad en stock: ");
    scanf("%d", &nuevaCantidad);
    limpiarBuffer();

    inventario[indice].cantidad = nuevaCantidad;
    printf("Stock actualizado correctamente.\n");
}

int buscarIndicePorID(int id) {
    int i;

    for (i = 0; i < totalProductos; i++) {
        if (inventario[i].id == id) {
            return i;
        }
    }

    return -1;
}

void limpiarBuffer(void) {
    int c;
    while ((c = getchar()) != '\n' && c != EOF) {
    }
}

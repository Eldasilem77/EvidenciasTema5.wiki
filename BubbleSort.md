def bubble_sort(lista):
    n = len(lista)

    for i in range(n):
        for j in range(0, n-i-1):
            if lista[j] > lista[j+1]:
                lista[j], lista[j+1] = lista[j+1], lista[j]

# Datos de prueba
datos = [64, 34, 25, 12, 22, 11, 90]

# Imprimir los datos originales
print("Datos originales:")
for dato in datos:
    print(dato, end=" ")

# Ordenar los datos usando bubble sort
bubble_sort(datos)

# Imprimir los datos ordenados
print("\nDatos ordenados:")
for dato in datos:
    print(dato, end=" ")
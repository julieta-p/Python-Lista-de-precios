# Python-Lista-de-precios
# Lista en pesos
precios_pesos = [10000, 25000, 50000, 80000, 120000]

# Dolar
dolar = 1450

# Convertir a dólares
precios_dolares = list(map(lambda precio: precio/ dolar, precios_pesos))

# Filtrar más de 50 USD
mayores_50 = list(filter(lambda precio: precio > 50, precios_dolares))

print("Precios en dólares:", precios_dolares)
print("Mayores a 50 USD:", mayores_50)

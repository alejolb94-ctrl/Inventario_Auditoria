# Matriz de inventario con 5 artículos
inventario = [
    [101, "Ladrillos", 120, 150],
    [102, "Cemento", 80, 60],
    [103, "Varilla 12m", 40, 50],
    [104, "Arena", 200, 180],
    [105, "Grava", 75, 100]
]

# Función para calcular la cantidad a pedir
def calcular_pedido(stock_actual, stock_minimo):
    if stock_actual < stock_minimo:
        return stock_minimo - stock_actual
    else:
        return 0

# Generar lista de pedidos
print("📋 Lista de pedidos de reabastecimiento:")
for articulo in inventario:
    codigo, nombre, stock_actual, stock_minimo = articulo
    cantidad_pedir = calcular_pedido(stock_actual, stock_minimo)
    print(f"- {nombre}: {cantidad_pedir} unidades")
    # Inventario_Auditoria
"Solución al Problema 3: Auditoría de inventario con matriz y función en Python"

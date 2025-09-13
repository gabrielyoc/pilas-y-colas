# pilas-y-colas
historial = []

while True:
    pagina = input("Ingrese una página web o escriba 'ATRAS' o 'SALIR': ").strip()

    if pagina.upper() == "SALIR":
        print("Fin del programa")
        break

    elif pagina.upper() == "ATRAS":
        if len(historial) > 0:
            ultima = historial.pop()  # elimina la última página visitada
            print(f"Se quitó: {ultima}")
        else:
            print("No hay páginas en el historial.")
    else:
        historial.append(pagina)  # agregar página visitada
        print(f"Página visitada: {pagina}")

    # Mostrar historial actualizado
    print("Historial:", historial)
    print("-" * 20)


https://docs.google.com/document/d/1e2IklPBDPhlepJ1jTL9g9R8q6sZVkVPsn5TSQcf6wZE/edit?usp=sharing

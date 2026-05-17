#es una etiqueta para poder rellenar mas adelamte 
guion = "="

#este dato conquiene la informacion he instrucciones que necesitare mas adelante 
guia1 = "Dime el codigo de etiqueta en su correcta forma"
guia2 = "Ejemplo: 2024-TECNOLOGIA-ES"

#creo una lidea de igaules para darle estetica
print(guion.center(47, "="))

#centro el dato y relleno con iguales, ya tiene la informacio que deseo dar
print(guia1.center(47, "="))
print(guia2.center(47, "="))

#creo una lidea de igaules para darle estetica 
print(guion.center(47, "="))

#pido un dato
codigoR = input("Ingrese la etiqueta: ")
#le digo que quiero que el dato recivido se convierta en mayusculas y me remplace los espacios por -
codigoRa = codigoR.upper().replace(" ", "-")


#aqui digo si codigora no tiene nada me diga etiqueta invalidad y tambien le agrege estetica
if codigoRa == "" or codigoRa == None:
    print(guion.center(40, "="))
    print("Etiqueta inválida")
    print(guion.center(40, "="))

#aqui le digo que de no ser cierto lo anterior que haga lo siguiente
else:
#que divida en dato dado para poder agregarle esto "-"
    division = codigoRa.split("-")

#que si al contar la divicion no es igual a 3 diga que es error
    if len(division) != 3:
        print(guion.center(40, "="))
        print("Formato incorrecto")
        print(guion.center(40, "="))

#aqui le pido que solo lea la segunda parte de la divicion y me diga cual es 
    else:
        seccion = division[1]
        print(guion.center(40, "="))
        print("Tu categoría es:", seccion)


#aqui le menciono que si se cumple una condicion que es que en lo ultimo del dato dega SV diga que es Ruta local y no es diga Ruta internacional
        mensaje = (
            "Ruta local"
            if codigoRa.endswith(
                "SV",
            )
            else "Ruta internacional"
        )
        print(mensaje)
        print(guion.center(40, "="))
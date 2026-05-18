#es un relleno para estetica
guion = "="

#aqui le aplico el relleno
print(guion.center(54, "="))

#guardo informacion en este dato para para centralo y agregarle iguales 
inf = "Ingrese el precio del producto o 0 para salir"
print(inf.center(54, "="))
print(guion.center(54, "="))

#aqui le pido una herramienta espefifica y su rama, que es decimal
from decimal import Decimal

#este dato es muy importante ponerlo a 0 por que si no da muchos errores
total = 0

#aqui le digo estraras en bucle hasta que sea verdad
while True:

#try indica que aunque la persona escriba un error no se cerrara pero para que funcione tiene que tener un except 
    try:

#pido un dato 
        precio = float(input("Precio del producto: "))
#le digo que ese dato lo convierta a decimal
        monto = Decimal(precio)
#y que cuando regrese haga una suma con el dato que antes dije que tenia que ser 0 osea el total, para que cuando regrese ese total se convierta en el resultado y asi se siga sumando
        total += monto

#menciono que si el dato que medan es igual a 0 entonces termine todo y otra cosita que mas adelante esta
        if precio == 0:
            break

#si en vez de numero recibo una letra diga que no se puede
    except ValueError:
        print("Entrada no valida. Debe ingresar un numero.")

#aqui tiene agregado estetica y tambien menciono que una vez termine el conteo y se haya sumado de ese resultado pero como permite poner una etiqueta en print entonces se le agrega una F para que se pueda 
print(guion.center(54, "="))
print(f"Total acumulado: ${total}")
print(guion.center(54, "="))
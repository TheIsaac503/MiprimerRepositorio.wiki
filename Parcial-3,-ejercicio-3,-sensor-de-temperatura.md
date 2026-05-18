#un relleno para mas estetica y un dato que no pedia pero para identificarde que iba lo agrege
guion = "="
print(guion.center(30, "="))
leer = "Se leeran 5 temperaturas"
print(leer.center(30, "="))
print(guion.center(30, "="))

#creo una lista vacia llamada temperatura 
temperaturas = []

#digo para cada i en un rango de 5 hacer lo siguiente 
for i in range(5):

#si es i es la primera vuelta pedir un dato y guardarlo
    if i is 0:
        dato = int(input("Primera lectura: "))
        temperaturas.append(dato)

#pero si es i la segunda vuelta pedir un segundo dato y guardalo 
    elif i is 1:
        dato = int(input("Segunda lectura: "))
        temperaturas.append(dato)

#pero si es i la tercera vuelta pedir un tercer dato y guardalo
    elif i is 2:
        dato = int(input("Tercera lectura: "))
        temperaturas.append(dato)

#pero si es i la cuarta vuelta pedir un cuarto dato y guardalo
    elif i is 3:
        dato = int(input("Cuarta lectura: "))
        temperaturas.append(dato)

#pero si es i la quinta vuelta pedir un quinto dato y guardalo
    elif i is 4:
        dato = int(input("Quinta lectura: "))
        temperaturas.append(dato)

#un poco de relleno
print(guion.center(30, "="))
print(guion.center(30, "="))

#si en alguna de las vueltas hay
for temp in temperaturas:
    match temp:

#un 0 decir Alerta: Punto de Congelacion
        case 0:
            print("Alerta: Punto de Congelacion")

#si tambien hay un 100 decir Alerta: Punto de Ebullicion
        case 100:
            print("Alerta: Punto de Ebullicion")

#pero si anda entre 10 a 30 decir Estado: Estable pero si es mayor a 30 decir Estado: Critico
        case _:
            estado = "Estado: Estable" if 10 <= temp <= 30 else "Estado: Critico"
            print(estado)
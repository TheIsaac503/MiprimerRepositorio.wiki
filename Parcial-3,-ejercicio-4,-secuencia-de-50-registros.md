#ya paresco naruto con tanto relleno osea es relleno con un información 
relle = "="
canti = "Registro de id maxima capacidad 50"

#mas relleno 
print(relle.center(36, "="))
print(canti.center(36, "="))

#aqui digo para numero en rango del 1 al 50 hacer
for numero in range(1, 51):

#si el dumero es dibisible por tres que no se muestre y siga adelante como ella sin mi 
    if numero % 3 == 0:
        continue

#si se llega al numero 42 diga brecha de seguridad detectada
    elif numero == 43:
        bre = "Brecha de seguridad detectada"
        pro = "Proceso detenido"
        print(bre.center(36, "="))
        print(pro.center(36, "="))

#aqui digo si el numero es 42 detenga todo si no que siga contando
    if numero == 43:
        break

#aqui menciono que si no hay ningun problema en el conteo vaya diciendo Procesando registro ID
    print(f"Procesando registro ID: {numero}")
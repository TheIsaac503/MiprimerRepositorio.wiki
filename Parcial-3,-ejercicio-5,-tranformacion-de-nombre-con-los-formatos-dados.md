#mas relleno y un br de html que lo hice solo para probar si funcionaba y si funciono
relle = "="
relle1 = " "

#pido el nombre completo hago que todas las palabras tengan la primera letra mayusculas con un centrado muy bonito
print(relle.center(65, "="))
print(relle.center(65, "="))
nombre = input("Ingrese su nombre completo: ")
print(relle.center(65, "="))
datos = nombre.title().split()

#llamo a una de las tecnicas prohibidas 
print("Tecnica del programador, cuarta postura. Dato Invetido")

#aqui le digo del dato que me dieron quiero que tomes los primeros dos datos y los clasifiques como nombre, los dos ultimos los agarres y los clasifiques como apellidos, despues de eso quiero que los ordenes en este orden apellidos y nombres.
print(relle.center(65, "="))
nombres = datos[:2]
apellidos = datos[2:]
resultado = apellidos + nombres

#el anterior los ordenaba pero no los unia en una sola fila asi que le digo quiero que texto los una con espacio en una sola fila 
texto = " ".join(resultado)

#una vez unidos en una fila le digo quiero que separes cada letra con un punto pero al lado derecho de la letra.
for letra in texto:
    print(letra, end=".")

#aqui habia agregado algo pero tal parese que no se aguardo cuando lo subi "f"
print()

#mas relleno
print(relle.center(65, "="))
print(relle.center(65, "="))
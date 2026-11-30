def mostrar_info():
    print("\n🌼 === DIENTE DE LEÓN ===")
    print("Nombre científico: Taraxacum officinale")
    print("Familia: Asteraceae")
    print("Origen: Europa y Asia, ahora crece en todo el mundo")
    print("\nPARTES DE LA PLANTA:")
    print(" - Raíz: Larga y profunda, guarda nutrientes")
    print(" - Tallo: Hueco, con savia blanca lechosa")
    print(" - Hojas: Dentadas como dientes de león, de ahí su nombre")
    print(" - Flor: Amarilla, en realidad son muchas florecitas juntas")
    print(" - Semillas: Tienen un paracaídas blanco (vilano) que vuela con el viento")
    print("\nUSOS:")
    print(" - Medicinal: Ayuda a la digestión y limpia el hígado")
    print(" - Comestible: Hojas en ensalada, raíz como té")
    print(" - Ecológico: Atrae abejas y polinizadores")

def simular_crecimiento():
    print("\n🌱 SIMULACIÓN DE CRECIMIENTO")
    dias = int(input("¿Cuántos días quieres simular? (ej. 10): "))
    altura = 0
    for dia in range(1, dias + 1):
        altura += 2  # crece 2 cm por día
        if dia <= 3:
            etapa = "Semilla germinando"
        elif dia <= 7:
            etapa = "Hojas creciendo"
        elif dia <= 10:
            etapa = "Flor amarilla abriéndose"
        else:
            etapa = "Flor blanca lista para volar"
        print(f"Día {dia}: {etapa} - Altura: {altura} cm")
    print("¡El diente de león ya está listo para soltar sus semillas al viento!")

def quiz():
    print("\n❓ QUIZ DEL DIENTE DE LEÓN")
    puntos = 0

    r1 = input("1. ¿De qué color es la flor del diente de león? ").lower()
    if "amarill" in r1:
        print("¡Correcto! 🌼")
        puntos += 1
    else:
        print("No, es amarilla.")

    r2 = input("2. ¿Cómo viajan sus semillas? a) Por agua b) Por viento c) Por animales: ").lower()
    if r2 == "b":
        print("¡Correcto! Vuelan con su paracaídas blanco.")
        puntos += 1
    else:
        print("No, viajan por el viento.")

    r3 = input("3. ¿Por qué se llama diente de león? ").lower()
    if "diente" in r3 or "hoja" in r3:
        print("¡Correcto! Por sus hojas dentadas.")
        puntos += 1
    else:
        print("Por sus hojas que parecen dientes de león.")

    print(f"\nTu calificación: {puntos}/3")
    if puntos == 3:
        print("¡Eres experta en diente de león! 🏆")
    else:
        print("Sigue aprendiendo, ¡tú puedes!")

# MENÚ PRINCIPAL
while True:
    print("\n===== MENÚ DIENTE DE LEÓN =====")
    print("1. Ver información de la planta")
    print("2. Simular crecimiento")
    print("3. Jugar quiz")
    print("4. Salir")
    opcion = input("Elige una opción (1-4): ")

    if opcion == "1":
        mostrar_info()
    elif opcion == "2":
        simular_crecimiento()
    elif opcion == "3":
        quiz()
    elif opcion == "4":
        print("¡Gracias por aprender del diente de león! 🌼💨")
        break

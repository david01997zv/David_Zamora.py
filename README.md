# David_Zamora.py
Consola retro arcade
"""
retro_arcade.py
---------------
Sistema de Retro Arcade con 4 juegos: Adivina el Número, Ahorcado, Código y Revoltijo de Palabra.

Autor: [David_Zamora].
Curso: Taller de Programación
Instituto Tecnológico de Costa Rica - Campus San Carlos
Fecha: Abril 2026
"""
import random  # Importa el módulo para generación de valores aleatorios
# ─────────────────────────────────────────────────────────────
#  CONSTANTES GLOBALES
# ─────────────────────────────────────────────────────────────
# Lista de palabras disponibles para los juegos Ahorcado y Revoltijo
PALABRAS = [
    "python", "computadora", "programacion", "algoritmo", "variable",
    "funcion", "bucle", "clase", "objeto", "herencia", "modulo",
    "interfaz", "teclado", "monitor", "internet", "codigo", "datos",
    "red", "sistema", "archivo", "proceso", "memoria", "compilador"
]
# Lista de 7 cadenas que representan los estados del dibujo del ahorcado.
# El índice 0 es el horcón vacío; el índice 6 es el cuerpo completo (game over).
AHORCADO_DIBUJO = [
   """
  +---+
  |   |
      |
      |
      |
      |
=========""",   # Estado 0: sin errores, solo la horca vacía
    """
  +---+
  |   |
  O   |
      |
      |
      |
=========""",   # Estado 1: aparece la cabeza
    """
  +---+
  |   |
  O   |
  |   |
      |
      |
=========""",   # Estado 2: aparece el cuerpo (torso)
    """
  +---+
  |   |
  O   |
 /|   |
      |
      |
=========""",   # Estado 3: aparece el brazo izquierdo
    """
  +---+
  |   |
  O   |
 /|\\  |
      |
      |
=========""",   # Estado 4: aparece el brazo derecho
    """
  +---+
  |   |
  O   |
 /|\\  |
 /    |
      |
=========""",   # Estado 5: aparece la pierna izquierda
    """
  +---+
  |   |
  O   |
 /|\\  |
 / \\  |
      |
========="""    # Estado 6: aparece la pierna derecha — cuerpo completo, jugador pierde
]

# ─────────────────────────────────────────────────────────────
#  UTILIDADES
# ─────────────────────────────────────────────────────────────

def limpiar_pantalla():
    """
    Imprime saltos de línea para simular el efecto de limpiar la consola.

    Entradas  : Ninguna.
    Salidas   : Imprime 3 líneas en blanco en la consola.
    Restricciones: No recibe parámetros ni retorna valores.
    """
    print("\n" * 3)  # Imprime 3 líneas vacías para dar sensación de pantalla limpia

def mostrar_separador():
    """
    Imprime una línea de signos '=' como separador visual.

    Entradas  : Ninguna.
    Salidas   : Imprime 50 caracteres '=' en una sola línea.
    Restricciones: No recibe parámetros ni retorna valores.
    """
    print("=" * 50)  # Genera y muestra una línea de 50 signos iguales

def presionar_enter():
    """
    Pausa la ejecución del programa hasta que el usuario presione la tecla Enter.

    Entradas  : Tecla Enter presionada por el usuario.
    Salidas   : Ninguna (solo detiene el flujo hasta recibir la tecla).
    Restricciones: No retorna ningún valor; ignora cualquier texto que el usuario escriba antes de Enter.
    """
    input("\nPresione Enter para continuar...")  # Detiene el programa esperando que el usuario presione Enter

# ─────────────────────────────────────────────────────────────
#  JUEGO 1 – ADIVINA EL NÚMERO
# ─────────────────────────────────────────────────────────────

def obtener_numero_valido():
    """
    Solicita repetidamente al usuario un número hasta recibir uno válido entre 1 y 100.

    Entradas  : Texto ingresado por el usuario desde el teclado.
    Salidas   : Retorna un entero (int) entre 1 y 100 inclusive.
    Restricciones:
        - La entrada debe ser un número entero positivo.
        - El valor debe estar en el rango [1, 100]; fuera de ese rango se rechaza.
        - No acepta letras, símbolos ni valores vacíos.
        - El bucle no termina hasta recibir una entrada válida.
    """
    while True:                                              # Repite hasta recibir entrada válida
        entrada = input("Ingrese un número entre 1 y 100: ").strip()  # Lee y elimina espacios al inicio/fin
        if entrada.isdigit():                                # Verifica que todos los caracteres sean dígitos
            numero = int(entrada)                            # Convierte la cadena al entero correspondiente
            if 1 <= numero <= 100:                           # Comprueba que el número esté en rango válido
                return numero                                # Retorna el número si es válido
        print("Entrada inválida. Debe ser un número entero entre 1 y 100.")  # Informa al usuario del error

def jugar_adivina_numero():
    """
    Controla el flujo completo del juego 'Adivina el Número'.

    Entradas  : Números enteros ingresados por el usuario (a través de obtener_numero_valido).
    Salidas   : Mensajes en consola indicando si el número es mayor, menor o correcto.
                Al finalizar muestra si el jugador ganó o perdió, y revela el número secreto en caso de derrota.
    Restricciones:
        - El número secreto siempre está entre 1 y 100.
        - El jugador dispone de exactamente 6 intentos.
        - Si acierta antes del sexto intento, el juego termina inmediatamente.
        - Si agota los 6 intentos sin acertar, el juego se da por perdido.
    """
    limpiar_pantalla()                                       # Limpia la pantalla antes de mostrar el juego
    mostrar_separador()                                      # Imprime línea separadora superior
    print("        ADIVINA EL NÚMERO")                      # Título del juego centrado visualmente
    mostrar_separador()                                      # Imprime línea separadora inferior al título
    print("Tengo un número entre 1 y 100.")                 # Explica las reglas al jugador
    print("Tienes 6 intentos para adivinarlo.\n")           # Informa el número máximo de intentos

    numero_secreto = random.randint(1, 100)                  # Genera un número aleatorio entre 1 y 100
    max_intentos = 6                                         # Define el límite de intentos permitidos

    for intento in range(1, max_intentos + 1):              # Itera del intento 1 hasta el 6 inclusive
        print(f"Intento {intento}/{max_intentos}")           # Muestra el número de intento actual
        suposicion = obtener_numero_valido()                 # Obtiene y valida el número del usuario

        if suposicion == numero_secreto:                     # Compara la suposición con el número secreto
            print(f"\n¡Ganaste! Acertaste el número en {intento} intento(s). 🎉")  # Mensaje de victoria
            presionar_enter()                                # Espera que el usuario presione Enter
            return                                           # Sale de la función (termina el juego)
        elif suposicion < numero_secreto:                    # Si la suposición es menor que el secreto
            print("El número secreto es MAYOR.\n")          # Indica que el secreto está por encima
        else:                                                # Si la suposición es mayor que el secreto
            print("El número secreto es MENOR.\n")          # Indica que el secreto está por debajo

    print(f"\n¡Perdiste! El número secreto era: {numero_secreto}.")  # Revela el número al perder
    presionar_enter()                                        # Espera que el usuario presione Enter

# ─────────────────────────────────────────────────────────────
#  JUEGO 2 – AHORCADO
# ─────────────────────────────────────────────────────────────

def mostrar_estado_ahorcado(dibujo, palabra_oculta, letras_usadas):
    """
    Muestra en consola el dibujo del ahorcado, la palabra parcialmente revelada
    y las letras ya utilizadas.

    Entradas  :
        dibujo        (str)  : Cadena de texto con el dibujo ASCII del estado actual.
        palabra_oculta (list): Lista de caracteres; letras adivinadas o '_' en posiciones no descubiertas.
        letras_usadas  (list): Lista de letras que el jugador ya intentó.
    Salidas   : Imprime el dibujo, la palabra y las letras usadas en la consola.
    Restricciones:
        - dibujo debe ser uno de los 7 elementos de AHORCADO_DIBUJO (índice 0–6).
        - palabra_oculta debe contener caracteres alfabéticos en minúscula o '_'.
        - Si letras_usadas está vacía, no se imprime esa línea.
        - No retorna ningún valor.
    """
    print(dibujo)                                            # Muestra el dibujo ASCII del ahorcado
    print("\nPalabra: ", " ".join(palabra_oculta))          # Muestra las letras reveladas separadas por espacios
    if letras_usadas:                                        # Solo imprime letras usadas si la lista no está vacía
        print("Letras usadas: ", ", ".join(sorted(letras_usadas)))  # Muestra las letras en orden alfabético
    print()                                                  # Línea en blanco para separar visualmente

def obtener_letra():
    """
    Solicita al usuario una letra del alfabeto y la valida.

    Entradas  : Texto ingresado por el usuario desde el teclado.
    Salidas   : Retorna una cadena (str) de exactamente un carácter alfabético en minúscula.
    Restricciones:
        - Solo se acepta un carácter por entrada.
        - El carácter debe ser una letra (a–z); no se aceptan números ni símbolos.
        - Mayúsculas se convierten automáticamente a minúsculas.
        - El bucle no termina hasta recibir una entrada válida.
    """
    while True:                                              # Repite hasta recibir una letra válida
        letra = input("Ingrese una letra (a-z): ").strip().lower()  # Lee, elimina espacios y convierte a minúscula
        if len(letra) == 1 and letra.isalpha():             # Verifica que sea exactamente un carácter alfabético
            return letra                                     # Retorna la letra validada
        print("Entrada inválida. Ingrese una sola letra.")  # Informa al usuario del error

def jugar_ahorcado():
    """
    Controla el flujo completo del juego 'Ahorcado'.

    Entradas  : Letras ingresadas por el usuario (a través de obtener_letra).
    Salidas   : Mensajes en consola con el estado del dibujo, la palabra oculta
                y retroalimentación por cada letra ingresada.
                Al finalizar indica si el jugador ganó o perdió y revela la palabra.
    Restricciones:
        - La palabra se selecciona aleatoriamente de la lista PALABRAS.
        - El jugador dispone de máximo 6 errores antes de perder.
        - Las letras repetidas no cuentan como error; el juego las rechaza sin penalizar.
        - El juego termina cuando se adivina la palabra completa o se agotan los errores.
        - No distingue entre mayúsculas y minúsculas (todo se maneja en minúscula).
    """
    limpiar_pantalla()                                       # Limpia la pantalla antes de iniciar
    mostrar_separador()                                      # Imprime separador superior
    print("              AHORCADO")                         # Título del juego
    mostrar_separador()                                      # Imprime separador inferior al título

    palabra = random.choice(PALABRAS)                        # Elige una palabra aleatoria de la lista global
    palabra_oculta = ["_"] * len(palabra)                   # Crea lista de guiones bajos con la longitud de la palabra
    letras_usadas = []                                       # Inicializa la lista de letras ya intentadas
    errores = 0                                              # Contador de errores, comienza en cero
    max_errores = 6                                          # Máximo de errores permitidos antes de perder

    while errores < max_errores and "_" in palabra_oculta:  # Continúa si no se agotaron errores ni se adivinó todo
        mostrar_estado_ahorcado(AHORCADO_DIBUJO[errores], palabra_oculta, letras_usadas)  # Muestra estado actual

        letra = obtener_letra()                              # Solicita y valida una letra al usuario

        if letra in letras_usadas:                          # Verifica si la letra ya fue intentada antes
            print("Ya usaste esa letra. Intenta con otra.\n")  # Avisa al jugador sin penalizarlo
            continue                                         # Vuelve al inicio del bucle sin consumir turno

        letras_usadas.append(letra)                         # Registra la letra como usada

        if letra in palabra:                                 # Comprueba si la letra existe en la palabra secreta
            for i, c in enumerate(palabra):                 # Recorre cada carácter de la palabra con su índice
                if c == letra:                               # Si el carácter coincide con la letra adivinada
                    palabra_oculta[i] = letra               # Reemplaza el guión bajo por la letra en esa posición
            print("¡Letra correcta! ✅\n")                  # Informa al jugador que acertó
        else:                                                # Si la letra no está en la palabra
            errores += 1                                     # Incrementa el contador de errores
            print(f"Letra incorrecta. ❌  Errores: {errores}/{max_errores}\n")  # Muestra los errores acumulados

    mostrar_estado_ahorcado(AHORCADO_DIBUJO[errores], palabra_oculta, letras_usadas)  # Muestra el estado final

    if "_" not in palabra_oculta:                           # Si no quedan guiones bajos, el jugador ganó
        print(f"¡Ganaste! La palabra era: {palabra.upper()} 🎉")  # Mensaje de victoria con la palabra en mayúscula
    else:                                                    # Si aún quedan guiones, el jugador perdió
        print(f"¡Perdiste! La palabra era: {palabra.upper()}")    # Revela la palabra al perder

    presionar_enter()                                        # Espera que el usuario presione Enter

# ─────────────────────────────────────────────────────────────
#  JUEGO 3 – CÓDIGO
# ─────────────────────────────────────────────────────────────

def generar_codigo():
    """
    Genera y retorna un código secreto de 4 dígitos aleatorios.

    Entradas  : Ninguna.
    Salidas   : Retorna una lista (list) de 4 enteros, cada uno entre 0 y 9 inclusive.
    Restricciones:
        - Cada dígito se genera de forma independiente, por lo que pueden repetirse.
        - Los valores posibles por posición son 0, 1, 2, ..., 9.
        - La lista siempre tendrá exactamente 4 elementos.
    """
    return [random.randint(0, 9) for _ in range(4)]         # Genera lista de 4 dígitos aleatorios con comprensión de lista

def obtener_codigo_usuario():
    """
    Solicita al usuario un código de 4 dígitos y lo valida antes de retornarlo.

    Entradas  : Texto ingresado por el usuario desde el teclado.
    Salidas   : Retorna una lista (list) de 4 enteros correspondientes a los dígitos ingresados.
    Restricciones:
        - La entrada debe tener exactamente 4 caracteres.
        - Todos los caracteres deben ser dígitos numéricos (0–9).
        - No se aceptan letras, espacios ni símbolos.
        - El bucle no termina hasta recibir una entrada válida.
    """
    while True:                                              # Repite hasta obtener una entrada válida
        entrada = input("Ingrese un código de 4 dígitos (ej: 1234): ").strip()  # Lee y elimina espacios
        if len(entrada) == 4 and entrada.isdigit():         # Verifica longitud exacta de 4 y que sean solo dígitos
            return [int(d) for d in entrada]                # Convierte cada carácter a entero y retorna la lista
        print("Entrada inválida. Ingrese exactamente 4 dígitos numéricos.")  # Informa el error al usuario

def mostrar_estado_codigo(codigo_oculto):
    """
    Muestra en consola el estado actual del código con dígitos revelados y guiones bajos.

    Entradas  :
        codigo_oculto (list): Lista de 4 elementos; cada uno es un dígito (str) revelado o '_'.
    Salidas   : Imprime la línea 'Código: X X X X' donde X es dígito o '_'.
    Restricciones:
        - La lista debe tener exactamente 4 elementos.
        - Los elementos pueden ser enteros, cadenas numéricas o '_'.
        - No retorna ningún valor.
    """
    print("Código: ", " ".join(str(d) for d in codigo_oculto))  # Convierte cada elemento a str y los une con espacios

def jugar_codigo():
    """
    Controla el flujo completo del juego 'Código'.

    Entradas  : Códigos de 4 dígitos ingresados por el usuario (a través de obtener_codigo_usuario).
    Salidas   : Mensajes en consola con el código parcialmente revelado, la cantidad de
                aciertos por intento, y al finalizar el resultado (victoria o derrota).
    Restricciones:
        - El código secreto tiene exactamente 4 dígitos, cada uno entre 0 y 9.
        - El jugador dispone de exactamente 7 intentos.
        - Solo se revelan los dígitos en la posición exacta correcta (no posición incorrecta).
        - Los dígitos correctos se acumulan entre intentos; no se pierden al siguiente turno.
        - Si acierta los 4 dígitos antes del séptimo intento, el juego termina inmediatamente.
    """
    limpiar_pantalla()                                       # Limpia la pantalla antes de iniciar
    mostrar_separador()                                      # Imprime separador superior
    print("              CÓDIGO")                           # Título del juego
    mostrar_separador()                                      # Imprime separador inferior al título
    print("Adivina el código secreto de 4 dígitos (0–9).")  # Explica el objetivo del juego
    print("Tienes 7 intentos.\n")                           # Informa el número máximo de intentos

    codigo_secreto = generar_codigo()                        # Genera el código secreto de 4 dígitos
    codigo_oculto = ["_", "_", "_", "_"]                    # Inicializa el tablero con 4 guiones bajos
    max_intentos = 7                                         # Define el límite de intentos permitidos

    for intento in range(1, max_intentos + 1):              # Itera del intento 1 hasta el 7 inclusive
        mostrar_estado_codigo(codigo_oculto)                 # Muestra los dígitos revelados hasta el momento
        print(f"\nIntento {intento}/{max_intentos}")         # Muestra el número de intento actual
        suposicion = obtener_codigo_usuario()                # Obtiene y valida el código ingresado por el usuario

        aciertos = 0                                         # Reinicia el contador de aciertos para este intento
        for i in range(4):                                   # Recorre las 4 posiciones del código
            if suposicion[i] == codigo_secreto[i]:          # Compara cada dígito en la misma posición
                codigo_oculto[i] = str(codigo_secreto[i])  # Revela el dígito correcto en su posición
                aciertos += 1                                # Incrementa el contador de aciertos

        if aciertos == 4:                                    # Si los 4 dígitos son correctos, el jugador gana
            mostrar_estado_codigo(codigo_oculto)             # Muestra el código completamente revelado
            print(f"\n¡Ganaste! Adivinaste el código en {intento} intento(s). 🎉")  # Mensaje de victoria
            presionar_enter()                                # Espera que el usuario presione Enter
            return                                           # Sale de la función terminando el juego

        print(f"Dígitos en posición correcta: {aciertos}/4\n")  # Informa cuántos dígitos están bien ubicados

    mostrar_estado_codigo(codigo_oculto)                     # Muestra el estado final del tablero al perder
    print(f"\n¡Perdiste! El código era: {''.join(str(d) for d in codigo_secreto)}")  # Revela el código secreto
    presionar_enter()                                        # Espera que el usuario presione Enter

# ─────────────────────────────────────────────────────────────
#  JUEGO 4 – REVOLTIJO DE PALABRA
# ─────────────────────────────────────────────────────────────

def revolver_palabra(palabra):
    """
    Genera una versión con las letras de la palabra en orden aleatorio,
    garantizando que el resultado sea diferente a la palabra original.

    Entradas  :
        palabra (str): Palabra original en minúscula que se desea revolver.
    Salidas   : Retorna una cadena (str) con las mismas letras en orden diferente al original.
    Restricciones:
        - La palabra de entrada debe tener al menos 2 caracteres para que sea posible un orden diferente.
        - Si tras 100 intentos no se logra un orden diferente (palabras con letras iguales),
          se retorna la versión más reciente aunque coincida con el original.
        - No modifica la variable 'palabra' original.
        - Solo funciona correctamente con cadenas de texto (str).
    """
    letras = list(palabra)                                   # Convierte la palabra en una lista de caracteres individuales
    revuelta = letras[:]                                     # Crea una copia independiente para no modificar la lista original
    intentos_revolver = 0                                    # Contador de intentos para evitar bucle infinito
    while "".join(revuelta) == palabra and intentos_revolver < 100:  # Repite si la versión revuelta es igual al original
        random.shuffle(revuelta)                             # Mezcla aleatoriamente los caracteres de la lista copia
        intentos_revolver += 1                               # Incrementa el contador de intentos
    return "".join(revuelta)                                 # Une los caracteres mezclados y retorna la palabra revuelta


def jugar_revoltijo():
    """
    Controla el flujo completo del juego 'Revoltijo de Palabra'.

    Entradas  : Texto ingresado por el usuario desde el teclado como respuesta.
    Salidas   : Muestra la palabra revuelta y retroalimentación por cada intento.
                Al finalizar indica si ganó o perdió y revela la palabra correcta.
    Restricciones:
        - La palabra se selecciona aleatoriamente de la lista PALABRAS.
        - El jugador dispone de exactamente 3 intentos.
        - La comparación no distingue mayúsculas de minúsculas (todo se convierte a minúscula).
        - Si acierta antes del tercer intento, el juego termina inmediatamente.
        - Si agota los 3 intentos sin acertar, se da por perdido.
    """
    limpiar_pantalla()                                       # Limpia la pantalla antes de iniciar
    mostrar_separador()                                      # Imprime separador superior
    print("        REVOLTIJO DE PALABRA")                   # Título del juego
    mostrar_separador()                                      # Imprime separador inferior al título
    print("Adivina la palabra con las letras desordenadas.")# Explica el objetivo del juego
    print("Tienes 3 intentos.\n")                           # Informa el número máximo de intentos

    palabra = random.choice(PALABRAS)                        # Elige una palabra aleatoria de la lista global
    palabra_revuelta = revolver_palabra(palabra)             # Genera la versión desordenada de la palabra
    max_intentos = 3                                         # Define el límite de intentos permitidos

    print(f"Palabra revuelta: {palabra_revuelta.upper()}\n") # Muestra la palabra revuelta en mayúsculas al jugador

    for intento in range(1, max_intentos + 1):              # Itera del intento 1 hasta el 3 inclusive
        respuesta = input(f"Intento {intento}/{max_intentos} – Su respuesta: ").strip().lower()  # Lee y normaliza la entrada

        if respuesta == palabra:                             # Compara la respuesta del usuario con la palabra original
            print(f"\n¡Felicidades! Adivinaste la palabra: {palabra.upper()} 🎉")  # Mensaje de victoria
            presionar_enter()                                # Espera que el usuario presione Enter
            return                                           # Sale de la función terminando el juego

        if intento < max_intentos:                          # Solo muestra "intenta de nuevo" si aún quedan intentos
            print("Incorrecto. Intenta de nuevo.\n")        # Informa que la respuesta fue incorrecta

    print(f"\n¡Perdiste! La palabra era: {palabra.upper()}")# Revela la palabra correcta al perder
    presionar_enter()                                        # Espera que el usuario presione Enter

# ─────────────────────────────────────────────────────────────
#  MENÚ PRINCIPAL
# ─────────────────────────────────────────────────────────────

def mostrar_menu():
    """
    Muestra en consola el menú principal del sistema Retro Arcade con sus opciones.

    Entradas  : Ninguna.
    Salidas   : Imprime el título y las 5 opciones del menú en la consola.
    Restricciones:
        - No recibe parámetros ni retorna valores.
        - Las opciones son fijas: 4 juegos numerados del 1 al 4 y la opción 5 para salir.
    """
    limpiar_pantalla()                                       # Limpia la pantalla antes de mostrar el menú
    mostrar_separador()                                      # Imprime separador superior decorativo
    print("        🕹️  RETRO ARCADE  🕹️")                   # Título principal del sistema
    mostrar_separador()                                      # Imprime separador inferior al título
    print("  1. Adivina el Número")                         # Opción 1: juego de adivinar número
    print("  2. Ahorcado")                                  # Opción 2: juego del ahorcado
    print("  3. Código")                                    # Opción 3: juego de adivinar código
    print("  4. Revoltijo de Palabra")                      # Opción 4: juego de palabra revuelta
    print("  5. Salir")                                     # Opción 5: terminar el programa
    mostrar_separador()                                      # Imprime separador final del menú

def obtener_opcion_menu():
    """
    Solicita al usuario que elija una opción del menú y valida que sea correcta.

    Entradas  : Texto ingresado por el usuario desde el teclado.
    Salidas   : Retorna un entero (int) entre 1 y 5 correspondiente a la opción seleccionada.
    Restricciones:
        - Solo se aceptan los valores '1', '2', '3', '4' o '5'.
        - No se aceptan letras, símbolos, números fuera de rango ni entradas vacías.
        - El bucle no termina hasta recibir una entrada válida.
    """
    while True:                                              # Repite hasta recibir una opción válida
        opcion = input("Seleccione una opción (1-5): ").strip()  # Lee la entrada y elimina espacios
        if opcion in ("1", "2", "3", "4", "5"):            # Verifica que la opción esté dentro de las permitidas
            return int(opcion)                               # Convierte a entero y retorna la opción elegida
        print("Opción inválida. Ingrese un número entre 1 y 5.")  # Informa al usuario del error

def main():
    """
    Función principal que controla el ciclo de vida del sistema Retro Arcade.

    Entradas  : Opciones ingresadas por el usuario en el menú (a través de obtener_opcion_menu).
    Salidas   : Muestra el menú y lanza el juego seleccionado; al elegir salir muestra mensaje de despedida.
    Restricciones:
        - El bucle principal continúa indefinidamente hasta que el usuario elija la opción 5.
        - Cada juego se ejecuta de forma completa antes de volver al menú.
        - No retorna ningún valor.
    """
    juegos = {                                               # Diccionario que mapea cada opción al juego correspondiente
        1: jugar_adivina_numero,                            # Opción 1 → función del juego Adivina el Número
        2: jugar_ahorcado,                                  # Opción 2 → función del juego Ahorcado
        3: jugar_codigo,                                    # Opción 3 → función del juego Código
        4: jugar_revoltijo                                  # Opción 4 → función del juego Revoltijo de Palabra
    }

    while True:                                              # Bucle infinito que mantiene el menú activo
        mostrar_menu()                                       # Muestra las opciones del menú al usuario
        opcion = obtener_opcion_menu()                       # Obtiene y valida la opción elegida

        if opcion == 5:                                      # Si el usuario eligió la opción 5 (salir)
            print("\n¡Hasta luego! Gracias por jugar. 👋")  # Muestra mensaje de despedida
            break                                            # Rompe el bucle terminando el programa

        juegos[opcion]()                                     # Llama dinámicamente al juego correspondiente a la opción

# ─────────────────────────────────────────────────────────────
#  PUNTO DE ENTRADA
# ─────────────────────────────────────────────────────────────

if __name__ == "__main__":   # Verifica que el script se ejecute directamente (no importado como módulo)
    main()                   # Llama a la función principal para iniciar el sistema

# PROTOTIPO DE TRADUCCIÓN LÓGICA PARA APRENDICES SORDOS
def tutor_ia_sena(instruccion_docente):
    # Diccionario que simula nuestra Base de Datos (Data Warehouse)
    biblioteca_visual = {
        "herencia": "ICONO: Árbol genealógico (Clase Padre transmite a Clase Hija)",
        "bucle": "ICONO: Flecha en círculo (Repetición de pasos)",
        "variable": "ICONO: Caja con etiqueta (Guarda un valor)"
    }
    
    # El sistema "entiende" la palabra clave (Simplificación NLP)
    instruccion = instruccion_docente.lower()
    
    for concepto in biblioteca_visual:
        if concepto in instruccion:
            return f"Concepto detectado: {concepto.upper()}\nApoyo Visual: {biblioteca_visual[concepto]}"
    
    return "Concepto complejo detectado. Generando simplificación de texto..."

# Ejemplo de uso:
print(tutor_ia_sena("Hoy explicaremos la herencia en objetos"))
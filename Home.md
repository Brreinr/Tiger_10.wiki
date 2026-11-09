# 🐯 Tiger 10

**Tiger 10** es un lenguaje de programación bilingüe (español e inglés) y un metalenguaje que permite combinar Tiger con otros lenguajes, como Python, JavaScript y C. Sus programas usan la extensión `.tg`.

## Características

- **Sintaxis bilingüe:** puedes escribir palabras clave en español o en inglés.
- **Intérprete y REPL:** ejecuta programas `.tg` o prueba instrucciones de forma interactiva.
- **Interoperabilidad:** permite incluir bloques de código de otros lenguajes.
- **Herramientas adicionales:** el proyecto incluye ejemplos, pruebas y una extensión para Visual Studio Code.

## Empezar

Consulta las instrucciones de instalación y compilación en el [README en español](https://github.com/Brreinr/Tiger_10/blob/main/README.md).

En Windows, el repositorio documenta estos comandos:

```powershell
.\compilar_c.bat
tiger setup
tiger ejemplo.tg
```

Para abrir el entorno interactivo, ejecuta `tiger` sin indicar un archivo.

## Ejemplo

```tiger
ENT VAR vida = 100.

SI vida > 0 {
    IMPRIMIR "¡Hola desde Tiger!".
} SINO {
    IMPRIMIR "El programa terminó.".
}.
```

También puedes escribir el ejemplo con palabras clave en inglés:

```tiger
INT VAR health = 100.

IF health > 0 {
    PRINT "Hello from Tiger!".
} ELSE {
    PRINT "The program has ended.".
}.
```

## Documentación y recursos

- [README en español](https://github.com/Brreinr/Tiger_10/blob/main/README.md)
- [README en inglés](https://github.com/Brreinr/Tiger_10/blob/main/README_EN.md)
- [Documentación técnica](https://github.com/Brreinr/Tiger_10/tree/main/docs)
- [Ejemplos](https://github.com/Brreinr/Tiger_10/tree/main/examples)
- [Extensión para Visual Studio Code](https://github.com/Brreinr/Tiger_10/tree/main/vscode-tiger)
- [Código fuente](https://github.com/Brreinr/Tiger_10)

## Contribuir

Explora el repositorio y sus pruebas para conocer el estado actual del proyecto. Antes de usar una función, consulta la documentación correspondiente y verifica su disponibilidad en tu versión de Tiger.

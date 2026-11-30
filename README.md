# Procesador de 8 bits en CircuitVerse

Proyecto final de **Organización de Computadores** (USFQ).
Integrantes: Jhonnatan Alcivar · Alexis Camargo.

- **Presentación interactiva:** `index.html`, publicada con GitHub Pages. Incluye un simulador del procesador paso a paso.
- **Circuito:** `procesador 8 bits.cv`. Se abre en [CircuitVerse](https://circuitverse.org/simulator) desde *Project → Import File*.

## Diseño

- Instrucciones de 8 bits: 3 bits de opcode y 5 bits de operando.
- Memoria Von Neumann de 32 × 8 bits (EEPROM).
- Ciclo FETCH → DECODE → EXECUTE.
- El circuito está dividido en **7 subcircuitos**: ALU, ProgramCounter, Registro de instrucciones, ACC (con la bandera Z), memoria, ControlUnit y DestinoSalto. El **MAIN** los conecta mediante túneles con nombre.

| Opcode | Instrucción | Modo |
|--|--|--|
| 000 | LOADI k | Inmediato |
| 001 | LOAD d | Directo |
| 010 | STORE d | Directo |
| 011 | ADD d | Directo |
| 100 | SUB d | Directo |
| 101 | JMP d | Directo |
| 110 | JZ off | Relativo (a la dirección del propio JZ) |
| 111 | HALT | Implícito |

## Programa de demostración

El programa calcula 1 + 2 + … + N, con N guardado en la dirección 29 (viene con N = 5). Al terminar quedan **ACC = 0Fh**, PC = 0Ch y HALTED = 1.

## Modo PROGRAMAR (insertar instrucciones)

1. Pon **PROGRAMAR** = 1. El procesador queda en pausa.
2. Elige la dirección y el dato con los interruptores **DIR a programar** y **DATO a programar**.
3. Mantén presionado **ESCRIBIR**.
4. Vuelve a poner PROGRAMAR = 0 y mantén presionado **RESET**.

## Consola de ensamblador

En la presentación hay una consola para escribir programas propios (`LOADI 7`, `ADD 20`, etiquetas, `DATO dir valor`). La consola los traduce a binario y hexadecimal, listos para cargarlos con el modo PROGRAMAR, y también los puede ejecutar en el simulador.

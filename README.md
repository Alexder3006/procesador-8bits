# Procesador de 8 bits en CircuitVerse

Proyecto final de **Organización de Computadores** (USFQ).
Integrantes: Jhonnatan Alcivar · Alexis Camargo.

- **Presentación interactiva:** `index.html`, publicada con GitHub Pages. Incluye un simulador del procesador paso a paso.
- **Circuito:** `Procesador8bits.cv`. Se abre en [CircuitVerse](https://circuitverse.org/simulator) desde *Project → Import File*.

## Resumen del diseño

- Instrucciones de 8 bits: 3 bits de opcode y 5 bits de operando.
- Memoria Von Neumann de 32 × 8 bits.
- Registros PC, IR y ACC, más la bandera Z.
- Unidad de control con 3 estados: FETCH, DECODE y EXECUTE.

| Opcode | Instrucción | Modo |
|--|--|--|
| 000 | LOADI k | Inmediato |
| 001 | LOAD d | Directo |
| 010 | STORE d | Directo |
| 011 | ADD d | Directo |
| 100 | SUB d | Directo |
| 101 | JMP d | Directo |
| 110 | JZ off | Relativo |
| 111 | HALT | Implícito |

## Programa de demostración

La memoria ya viene cargada con un programa que suma 5+4+3+2+1. Al terminar quedan **ACC = 0Fh**, M[30] = 0Fh, M[29] = 00h y PC = 0Eh, con el reloj detenido.

## Cómo usar el circuito

1. Importa `Procesador8bits.cv` en CircuitVerse.
2. El reloj arranca solo. Puedes cambiar la velocidad en *Clock Time (ms)*, en el panel de propiedades.
3. Mira las salidas a la derecha: PC, IR, ACC, Z, STATE y HALTED.
4. Para repetir la ejecución, mantén presionado el botón **RESET** (primera columna) un segundo. Esto pone en 0 el PC, el IR, el ACC, el estado y HALTED, y el programa vuelve a empezar.

El circuito está ordenado en 6 columnas: reloj y estados · PC · memoria, IR y decodificador · ALU · ACC y Z · pantallas. Las señales se conectan con túneles que llevan el mismo nombre.

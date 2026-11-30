# Resultados de las pruebas en CircuitVerse

**Fecha:** 30/11/2026
**Archivo probado:** `procesador 8 bits.cv` (el mismo que va en el zip; se verificó con hash SHA-256).
**Simulador:** circuitverse.org/simulator, con Clock Time = 50 ms (en la Prueba 5 el reloj se puso lento).

| # | Prueba | Esperado | Obtenido | Captura |
|--|--|--|--|--|
| 1 | Abrir el archivo | MAIN y 7 subcircuitos, sin errores | ✅ igual a lo esperado | `prueba1_circuito_abierto.png` |
| 2 | Programa completo, N = 5 | ACC = 0F, PC = 0C, Z = 0, HALTED = 1 | ✅ ACC = 0F, PC = 0C, Z = 0, HALTED = 1 | `prueba2_N5_resultado_0F.png` |
| 3 | Modo PROGRAMAR: N = 10 en la dir. 29, luego RESET | ACC = 37h (55) | ✅ ACC = 37h, HALTED = 1 | `prueba3a_…`, `prueba3b_…` |
| 4 | RESET a mitad de la ejecución | PC = 0, ACC = 0, HALTED = 0 | ✅ igual a lo esperado | `prueba4a_…`, `prueba4b_…` |
| 5 | Los 3 estados (reloj lento) | FETCH → DECODE → EXECUTE | ✅ en DECODE, el IR tiene JZ +8 (C8) | `prueba5_estado_*.png` |
| 5b | Pausa con PROGRAMAR = 1 | El PC y el estado no cambian | ✅ sin cambios durante 7 s | `prueba5_pausa_PROGRAMAR.png` |
| 6 | Desbordamiento, N = 23 | 276 no cabe en 8 bits → 276 − 256 = 20 = 14h | ✅ ACC = 14h | `prueba6_desbordamiento_N23.png` |
| 7 | Programa propio 7 + 8 (de la consola de ensamblador) | ACC = 0F, PC = 03, HALTED = 1 | ✅ igual a lo esperado | `prueba7a_…`, `prueba7b_…` |

**Nota:** después de la Prueba 4, el programa se detuvo con un resultado distinto, porque N quedó a medio descontar en la memoria. Es el comportamiento esperado, ya explicado en la guía: para repetir la cuenta hay que volver a escribir N con el modo PROGRAMAR.

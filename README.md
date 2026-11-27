# Taller 2 — Procesador RV32I monociclo

Arquitectura de Computadores · UTP · Juan Pablo Loaiza Bedoya, Javier Parra Gonzales y Estiven Muñoz Montoya

Procesador RISC-V de 32 bits (RV32I) monociclo en SystemVerilog, con las 14 instancias
del datapath del curso.

## Archivos escritos

`rtl/adder.sv`, `rtl/mux2.sv`, `rtl/mux4.sv`, `rtl/imm_gen.sv`, `rtl/data_memory.sv`,
`rtl/control_unit.sv` (fase 1) y `rtl/riscv_monociclo.sv` (fase 2). El resto de `rtl/`, los
testbenches y los programas son los del material del curso, sin cambios.

## Cómo correrlo

```
make            # los cinco testbenches, en orden
make cpu        # solo el procesador completo
make wave TB=tb_cpu
```

Requiere Icarus Verilog (`iverilog -g2012`) y Python 3 (para ensamblar `prog/*.s`).

## Resultado

| Testbench | Pruebas | Errores |
|---|---|---|
| tb_basicos | 12 | 0 |
| tb_imm_gen | 10 | 0 |
| tb_data_memory | 16 | 0 |
| tb_control_unit | 18 | 0 |
| tb_cpu | 30 | 0 |

## Informe

`docs/taller2.pdf` (y su fuente `docs/taller2.tex`): explicacion paso a paso del taller.

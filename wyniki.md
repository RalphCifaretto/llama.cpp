# Optymalny konfig dla llama.cpp

## 1. Parametry Systemu
### CPU
- **Model name:** Intel(R) Xeon(R) Processor @ 2.30GHz
- **CPU(s):** 4
- **Thread(s) per core:** 1
- **Core(s) per socket:** 4
- **Ważniejsze obsługiwane instrukcje wektorowe:** `avx`, `avx2`, `f16c`, `fma`

### RAM (Wolna i dostępna pamięć)
- **Total:** ~8GB (7959 MB)
- **Available:** ~7.5GB (7584 MB)

## 2. Parametry Kompilacji
W przypadku procesorów Intel z zestawem instrukcji wektorowych AVX/AVX2 optymalne jest standardowe polecenie `cmake`, które automatycznie wykryje i obsłuży dostępne opcje w backendzie procesora (`ggml-cpu`), używając do kompilacji odpowiednich flag procesora (`-march=native`).

Polecenie użyte do kompilacji (Release build dla optymalizacji + włączenie testów):
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DLLAMA_BUILD_TESTS=ON
cmake --build build --config Release -j 4 --target llama-bench
```
Podczas kompilacji cmake sam wykrył system i użył:
`-- Adding CPU backend variant ggml-cpu: -march=native`

## 3. Wyniki llama-bench
Przetestowano model: **Qwen3.5-0.8B-Q8_0.gguf** używając różnej liczby wątków (od 1 do 4).

### Wyniki:
| model | size | params | backend | threads | test | t/s |
| --- | ---: | ---: | --- | ---: | ---: | ---: |
| qwen35 0.8B Q8_0 | 763.78 MiB | 752.39 M | CPU | 1 | pp512 | 33.84 ± 0.92 |
| qwen35 0.8B Q8_0 | 763.78 MiB | 752.39 M | CPU | 1 | tg128 | 8.31 ± 0.04 |
| qwen35 0.8B Q8_0 | 763.78 MiB | 752.39 M | CPU | 2 | pp512 | 59.12 ± 6.68 |
| qwen35 0.8B Q8_0 | 763.78 MiB | 752.39 M | CPU | 2 | tg128 | 14.16 ± 0.11 |
| qwen35 0.8B Q8_0 | 763.78 MiB | 752.39 M | CPU | 3 | pp512 | 85.42 ± 1.34 |
| qwen35 0.8B Q8_0 | 763.78 MiB | 752.39 M | CPU | 3 | tg128 | 20.11 ± 0.05 |
| qwen35 0.8B Q8_0 | 763.78 MiB | 752.39 M | CPU | 4 | pp512 | 108.92 ± 1.05 |
| qwen35 0.8B Q8_0 | 763.78 MiB | 752.39 M | CPU | 4 | tg128 | 25.61 ± 0.22 |

## 4. Wnioski / Optymalny Konfig
Maszyna nie posiada dodatkowych akceleratorów w postaci dedykowanych kart graficznych (CUDA/ROCm itp.). Wykorzystuje instrukcje AVX2, na których `llama.cpp` w znaczący sposób opiera backend procesora by uzyskać poprawę wydajności.

Z powyższego benchmarku wynika wprost, że:
**Optymalny konfig dla Llama.cpp uruchomionego na CPU tej maszyny, wymaga pełnego zrównoleglenia zadań (parametr `-t 4` / `-t 4`), dzięki czemu szybkość działania rośnie do ponad `108 tok/s` na prompcie i do ponad `25 tok/s` przy generowaniu, co trzykrotnie przewyższa wydajność na jednym wątku i oferuje najwyższy możliwy wynik.**
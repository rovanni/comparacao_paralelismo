<a name="inicio"></a>
<a name="english"></a>
**[English Version](#english)** | **[Versão em Português](#português)**


# Prime Number Search Performance Comparison in C++ / Comparativo de Desempenho: Busca de Números Primos em C++

> [!IMPORTANT]
> **AI training notice:** the author does not consent to the use of this project to train AI models, by Anthropic or by anyone else. Full statement: [AI_TRAINING_NOTICE.md](AI_TRAINING_NOTICE.md).
>
> **Aviso sobre treino de IA:** o autor não consente com o uso deste projeto para treinar modelos de IA, pela Anthropic ou por qualquer outra empresa. Declaração completa: [AI_TRAINING_NOTICE.md](AI_TRAINING_NOTICE.md#português).

---

## 🇺🇸 English Version

This project demonstrates, in a didactic way, how different parallelism techniques in C++ affect the performance of searching for prime numbers up to a limit N. The following approaches are compared:
- **Sequential**
- **std::thread** (manual parallelism)
- **OpenMP** (directive-based parallelism)
- **Intel TBB** (task-based parallelism)

### 🚀 Features
- All versions implemented in the same code
- Automatic measurement of execution time for each approach
- Calculation and display of speedup for each version
- Clear comparison table at the end of execution
- Correctness check (all versions must find the same number of primes)

### 📋 Prerequisites Checklist
1. **C++17 Compatible Compiler** (MSVC 2019/2022/2026, GCC 9+, or Clang 10+)
2. **Git** (for repository cloning and vcpkg package management)
3. **OpenMP Support** (included natively in MSVC with `/openmp`, or `libomp-dev` / `-fopenmp` on Linux/MinGW)
4. **vcpkg Package Manager** (for managing C++ dependencies on Windows)
5. **Intel TBB (oneTBB) Library** (`tbb:x64-windows` installed via vcpkg or `libtbb-dev` on Linux)
6. **Visual Studio or C++ Command Line Toolchain** (MSVC, MinGW-w64, or GCC)

### 🖥️ Option 1: How to Run on Windows (Using Visual Studio GUI)

1. **Install vcpkg (if not already installed):**
```sh
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg
./bootstrap-vcpkg.bat
```
2. **Install the TBB library:**
```sh
./vcpkg install tbb:x64-windows
```
3. **Integrate vcpkg with Visual Studio:**
```sh
./vcpkg integrate install
```
4. **Open the `.sln` project in Visual Studio**
   - Make sure the Platform Toolset matches your installation (e.g., v143, v145, v142).
   - Build (Ctrl+Shift+B) and run.

### 💻 Option 2: How to Run on Windows (Without Visual Studio GUI / Command Line)

#### A) Using MinGW-w64 (GCC on Windows):
1. Install MinGW-w64 (e.g., via MSYS2: `pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-tbb`).
2. Open terminal inside `comparacao_paralelismo/` directory and compile:
```sh
g++ -std=c++17 -O3 comparacao_paralelismo.cpp -o comparacao_paralelismo.exe -fopenmp -ltbb -pthread
```
3. Run the executable:
```sh
.\comparacao_paralelismo.exe
```

#### B) Using Developer Command Prompt (MSVC Command Line):
1. Activate the MSVC build environment (adjust the path to your VS version):
```cmd
"C:\Program Files\Microsoft Visual Studio\18\Community\VC\Auxiliary\Build\vcvarsall.bat" x64
```
2. Compile, pointing to the vcpkg TBB headers/libs:
```cmd
cl /nologo /EHsc /std:c++17 /O2 /openmp /I "C:\vcpkg\installed\x64-windows\include" comparacao_paralelismo.cpp /Fe:comparacao_paralelismo.exe /link /LIBPATH:"C:\vcpkg\installed\x64-windows\lib" tbb12.lib
```
3. Run it (the vcpkg `bin` folder must be on `PATH` so Windows can find `tbb12.dll` at runtime):
```powershell
$env:PATH = "C:\vcpkg\installed\x64-windows\bin;" + $env:PATH
.\comparacao_paralelismo.exe
```

### 🐧 Option 3: How to Run on Linux (g++/make)

1. **Install dependencies:**
```sh
sudo apt-get update
sudo apt-get install build-essential libtbb-dev libomp-dev
```
2. **Compile:**
```sh
g++ -std=c++17 -O3 comparacao_paralelismo.cpp -o prime_benchmark -fopenmp -ltbb -pthread
```
3. **Run:**
```sh
./prime_benchmark
```

### 📊 Example Output
```
=== Performance Comparison: Prime Number Search up to 10000000 ===
System: 16 logical cores available.

[1] Sequential: 4.5123 seconds
[2] std::thread (16 threads): 0.5891 seconds
[3] OpenMP: 0.5723 seconds
[4] TBB: 0.5518 seconds

--- [OK] Correctness Check (all should be equal) ---
Total primes (sequential): 664579
Total primes (std::thread): 664579
Total primes (OpenMP): 664579
Total primes (TBB): 664579

================================================================================
TIME AND SPEEDUP COMPARISON TABLE
================================================================================
Version             Time (s)       Speedup        
--------------------------------------------------------------------------------
Sequential          4.5123         1.00x          
std::thread (16)    0.5891         7.66x          
OpenMP              0.5723         7.89x          
TBB                 0.5518         8.18x          
--------------------------------------------------------------------------------

[WINNER] FASTEST VERSION: TBB (0.5518 seconds)
FASTEST: Speedup of 8.18x compared to sequential version!
================================================================================

--- [SEARCH] First 20 primes found (example) ---
2 3 5 7 11 13 17 19 23 29 31 37 41 43 47 53 59 61 67 71 

[OK] Comparison completed successfully!
```

### ℹ️ Tips
- If you get a toolset error in Visual Studio, adjust to the installed toolset (right-click project > Properties > General > Platform Toolset).
- If you get a TBB include error, check if vcpkg is integrated and tbb:x64-windows is installed. Note that `vcpkg integrate install` only wires up Visual Studio/MSBuild builds — plain `cl.exe` command-line builds (Option 2B) still need explicit `/I` and `/link` flags, as shown above.
- If the program compiles but fails to start with a missing DLL error, `tbb12.dll` isn't on your `PATH` — add `C:\vcpkg\installed\x64-windows\bin` to it before running.
- To test with other N values, change the `N` constant at the beginning of `main`.

---
---
## 👨‍🏫 Educational Purpose
This project was developed to facilitate the teaching of parallelism in C++ and to demonstrate, in practice, the impact of different techniques on computational performance.
---
<a name="português"></a>
## 🇧🇷 Versão em Português

Este projeto demonstra, de forma didática, como diferentes técnicas de paralelismo em C++ afetam o desempenho na busca de números primos até um limite N. São comparadas as abordagens:
- **Sequencial**
- **std::thread** (paralelismo manual)
- **OpenMP** (paralelismo por diretivas)
- **Intel TBB** (paralelismo por tarefas)

### 🚀 Funcionalidades
- Implementação de todas as versões no mesmo código
- Medição automática do tempo de execução de cada abordagem
- Cálculo e exibição do speedup (aceleração) de cada versão
- Tabela comparativa clara ao final da execução
- Verificação de corretude (todas as versões devem encontrar a mesma quantidade de primos)

### 📋 Checklist de Requisitos (Enumerado)
1. **Compilador compatível com C++17** (MSVC 2019/2022/2026, GCC 9+, ou Clang 10+)
2. **Git instalado** (para clonar o repositório e gerenciar pacotes via vcpkg)
3. **Suporte a OpenMP** (incluído nativamente no MSVC com a flag `/openmp`, ou via `libomp-dev` / `-fopenmp` no Linux/MinGW)
4. **Gerenciador de Pacotes vcpkg** (para instalação de dependências C++ no Windows)
5. **Biblioteca Intel TBB (oneTBB)** (pacote `tbb:x64-windows` via vcpkg no Windows ou `libtbb-dev` no Linux)
6. **Visual Studio ou Ferramentas de Linha de Comando C++** (MSVC, MinGW-w64 ou GCC)

### 🖥️ Opção 1: Como Executar no Windows (Usando a Interface do Visual Studio)

1. **Instale o vcpkg (se ainda não tiver):**
```sh
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg
./bootstrap-vcpkg.bat
```
2. **Instale a biblioteca TBB:**
```sh
./vcpkg install tbb:x64-windows
```
3. **Integre o vcpkg ao Visual Studio:**
```sh
./vcpkg integrate install
```
4. **Abra o projeto `.sln` no Visual Studio**
   - Certifique-se de que o Platform Toolset do projeto está compatível (ex: v143, v145, v142).
   - Compile (Ctrl+Shift+B) e execute.

### 💻 Opção 2: Como Executar no Windows (Sem o Visual Studio / Linha de Comando)

#### A) Usando GCC / MinGW-w64 (No Windows):
1. Instale o MinGW-w64 (exemplo via MSYS2: `pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-tbb`).
2. Abra o terminal na pasta `comparacao_paralelismo/` e compile:
```sh
g++ -std=c++17 -O3 comparacao_paralelismo.cpp -o comparacao_paralelismo.exe -fopenmp -ltbb -pthread
```
3. Execute o programa:
```sh
.\comparacao_paralelismo.exe
```

#### B) Usando o MSVC via Prompt de Comando (Sem abrir a interface do VS):
1. Abra o CMD ou PowerShell e ative o ambiente de compilação (ajuste o caminho para a sua versão do VS):
```cmd
"C:\Program Files\Microsoft Visual Studio\18\Community\VC\Auxiliary\Build\vcvarsall.bat" x64
```
2. Compile, apontando para os headers/libs do TBB instalados via vcpkg:
```cmd
cl /nologo /EHsc /std:c++17 /O2 /openmp /I "C:\vcpkg\installed\x64-windows\include" comparacao_paralelismo.cpp /Fe:comparacao_paralelismo.exe /link /LIBPATH:"C:\vcpkg\installed\x64-windows\lib" tbb12.lib
```
3. Execute (a pasta `bin` do vcpkg precisa estar no `PATH` para o Windows achar a `tbb12.dll` em tempo de execução):
```powershell
$env:PATH = "C:\vcpkg\installed\x64-windows\bin;" + $env:PATH
.\comparacao_paralelismo.exe
```

### 🐧 Opção 3: Como Executar no Linux (g++/make)

1. **Instale as dependências:**
```sh
sudo apt-get update
sudo apt-get install build-essential libtbb-dev libomp-dev
```
2. **Compile:**
```sh
g++ -std=c++17 -O3 comparacao_paralelismo.cpp -o prime_benchmark -fopenmp -ltbb -pthread
```
3. **Execute:**
```sh
./prime_benchmark
```

### 📊 Exemplo de Saída
```
=== Comparacao de Desempenho: Busca de Numeros Primos ate 10000000 ===
Sistema: 16 nucleos logicos disponiveis.

[1] Sequencial: 4.5123 segundos
[2] std::thread (16 threads): 0.5891 segundos
[3] OpenMP: 0.5723 segundos
[4] TBB: 0.5518 segundos

--- [OK] Verificacao de Corretude (todos devem ser iguais) ---
Total de primos (sequencial): 664579
Total de primos (std::thread): 664579
Total de primos (OpenMP): 664579
Total de primos (TBB): 664579

================================================================================
TABELA DE COMPARACAO DE TEMPO E SPEEDUP
================================================================================
Versao              Tempo (s)      Speedup        
--------------------------------------------------------------------------------
Sequencial          4.5123         1.00x          
std::thread (16)    0.5891         7.66x          
OpenMP              0.5723         7.89x          
TBB                 0.5518         8.18x          
--------------------------------------------------------------------------------

[VENCEDOR] VERSAO MAIS RAPIDA: TBB (0.5518 segundos)
MAIS [RAPIDO!]: Speedup de 8.18x em relacao a versao sequencial!
================================================================================

--- [BUSCA] Primeiros 20 primos encontrados (exemplo) ---
2 3 5 7 11 13 17 19 23 29 31 37 41 43 47 53 59 61 67 71 

[OK] Comparacao concluida com sucesso!
```

### ℹ️ Dicas
- Se der erro de toolset no Visual Studio, ajuste para o toolset instalado (clique com o direito no projeto > Propriedades > General > Platform Toolset).
- Se der erro de include do TBB, confira se o vcpkg está integrado e o pacote tbb:x64-windows está instalado. Note que `vcpkg integrate install` só configura builds via Visual Studio/MSBuild — compilar direto com `cl.exe` (Opção 2B) ainda exige as flags `/I` e `/link` explícitas, como mostrado acima.
- Se o programa compilar mas falhar ao iniciar com erro de DLL faltando, é porque a `tbb12.dll` não está no `PATH` — adicione `C:\vcpkg\installed\x64-windows\bin` antes de executar.
- Para testar com outros valores de N, altere a constante `N` no início do `main`.

---

## 👨‍🏫 Objetivo Didático
Este projeto foi desenvolvido para facilitar o ensino de paralelismo em C++ e para demonstrar, na prática, o impacto de diferentes técnicas no desempenho computacional.

---

[⬆️ Back to top / Voltar ao topo](#prime-number-search-performance-comparison-in-c-comparativo-de-desempenho-busca-de-números-primos-em-c)

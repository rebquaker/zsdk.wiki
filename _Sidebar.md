**[🏠 Início](Home)**

### Primeiros Passos

<details>
<summary><a href="01_build_e_empacotamento">Build & .mod/.mif</a></summary>

- [Build para Zeebo](01_build_e_empacotamento#1-build-para-zeebo-arm-none-eabi-g--elf2mod--cifc)
- [Build para Windows](01_build_e_empacotamento#2-build-para-windows-msvc-2022-x64)
- [Criando um Novo Jogo](01_build_e_empacotamento#3-criando-um-novo-jogo-c-c99-lua-ou-rust)
- [Flags de Compilação Importantes](01_build_e_empacotamento#4-flags-de-compilação-importantes-confighpp)
- [Opções CMake e exemplos](01_build_e_empacotamento#opções-cmake-e-exemplos)

</details>

### Engine

<details>
<summary><a href="02_core_e_async">Core & Assíncrono</a></summary>

- [Ciclo de Vida da Aplicação](02_core_e_async#1-ciclo-de-vida-da-aplicação-application--iappdelegate)
- [Tempo e Timers](02_core_e_async#2-tempo-e-timers-clock--frametimer)
- [Matemática em Ponto Fixo](02_core_e_async#3-matemática-em-ponto-fixo-fixed16)
- [Threads, Sinais e Callbacks Assíncronos](02_core_e_async#4-threads-sinais-e-callbacks-assíncronos)
- [Informações do Sistema](02_core_e_async#5-informações-do-sistema-systeminfo)
- [Detecção de gamepad](02_core_e_async#detecção-de-gamepad-obrigatória-no-zeebo)

</details>
<details>
<summary><a href="03_debug_e_profiler">Debug & Profiler</a></summary>

- [Debug Overlay In-Game](03_debug_e_profiler#1-debug-overlay-in-game-debugoverlay)
- [Alocadores Rastreados](03_debug_e_profiler#2-alocadores-rastreados-memorytracker)
- [Sistema de Logs](03_debug_e_profiler#3-sistema-de-logs-logger)
- [Sinks de log e FileLogSink](03_debug_e_profiler#sinks-de-log-e-filelogsink)

</details>
<details>
<summary><a href="04_input_controles">Input & Controles</a></summary>

- [Mapeamento Oficial de Botões](04_input_controles#1-mapeamento-oficial-de-botões-11-com-aeehidbuttonsh)
- [Consultando Estados por Frame](04_input_controles#2-consultando-estados-por-frame-zero-alocação)
- [Analógicos, Deadzones, Movimento e Rumble](04_input_controles#3-analógicos-deadzones-movimento-boomerang-e-rumble)
- [Teclado e Mouse HID](04_input_controles#4-teclado-e-mouse-hid-keyboardmousemanager)
- [Home, Start e AVK_CLR](04_input_controles#home-start-e-avk_clr)
- [Teclado Virtual em Tela](04_input_controles#5-teclado-virtual-em-tela-virtualkeyboard)

</details>
<details>
<summary><a href="05_graficos_3d_e_2d">Gráficos 3D & 2D</a></summary>

- [Contexto EGL / WGL](05_graficos_3d_e_2d#1-contexto-egl--wgl-glcontext)
- [Pipeline Renderer Completo](05_graficos_3d_e_2d#2-pipeline-renderer-completo-opengl-es-11)
- [Texturas e Buffers com Tracking de VRAM](05_graficos_3d_e_2d#3-texturas-texture-e-buffers-meshbuffer-com-tracking-de-vram)
- [HUD 2D, Decodificação de Imagens e Sprites Nativos](05_graficos_3d_e_2d#4-hud-2d-decodificação-de-imagens-e-sprites-nativos)
- [graphics::Frame](05_graficos_3d_e_2d#graphicsframe-zsdkgraphicsframehpp)
- [Robustez de GL](05_graficos_3d_e_2d#robustez-de-gl)
- [ATITC](05_graficos_3d_e_2d#atitc-texturecreatefromatitc)

</details>
<details>
<summary><a href="06_filesystem_e_savegame">Filesystem & Save</a></summary>

- [Filesystem & Proteção contra Escrita na NAND](06_filesystem_e_savegame#1-filesystem--proteção-contra-escrita-na-nand-zsdk_nand_write_guard)
- [Sistema udata & SaveGame](06_filesystem_e_savegame#2-sistema-udata--savegame-savegamemanager)
- [Descompressão, Cache e Banco de Dados](06_filesystem_e_savegame#3-descompressão-cache-e-banco-de-dados)
- [Vfs — prefixos de montagem](06_filesystem_e_savegame#vfs--prefixos-de-montagem-zsdkfsvfshpp)
- [Save assíncrono](06_filesystem_e_savegame#save-assíncrono-savegamemanagerbeginsaveslot--pumpasync)
- [Atomicidade e espaço livre](06_filesystem_e_savegame#atomicidade-e-espaço-livre)

</details>
<details>
<summary><a href="07_audio_rede_seguranca">Áudio, Rede & Crypto</a></summary>

- [Áudio & Streaming](07_audio_rede_seguranca#1-áudio--streaming-mediastream-soundeffect-audioengine)
- [Rede, HTTP e Bluetooth](07_audio_rede_seguranca#2-rede-http-e-bluetooth)
- [Segurança, Criptografia e Licença](07_audio_rede_seguranca#3-segurança-criptografia-e-licença)

</details>

### Linguagens

<details>
<summary><a href="08_scripting_lua">Scripting Lua</a></summary>

- [Sandbox](08_scripting_lua#sandbox)
- [Contrato do script](08_scripting_lua#contrato-do-script-tudo-opcional)
- [API](08_scripting_lua#api)
- [Uso em C++](08_scripting_lua#uso-em-c)
- [Scripts em arquivo, require e print](08_scripting_lua#scripts-em-arquivo-require-e-print)
- [Relação com os bindings bindings/lua](08_scripting_lua#relação-com-os-bindings-bindingslua)

</details>
<details>
<summary><a href="Bindings">C ABI & Bindings</a></summary>

- [Arquitetura em Camadas](Bindings#arquitetura-em-camadas)
- [Estrutura de Pastas](Bindings#estrutura-de-pastas)
- [Uso Rápido](Bindings#uso-rápido)
- [Rust](Bindings#rust-no_std)

</details>

### Links

- [Repositório](https://github.com/rebquaker/zsdk)
- [Exemplos](https://github.com/rebquaker/zsdk/tree/main/examples)
- [Issues](https://github.com/rebquaker/zsdk/issues)

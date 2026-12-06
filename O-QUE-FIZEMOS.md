# Dust3D: o que fizemos (27/10/2026)

Fork: [Gustavo-lu/dust3d](https://github.com/Gustavo-lu/dust3d), branch `fix/startup-oom`
Local: `~/Área de trabalho/projects/Games-Projects/dust`

## O problema

As versões oficiais 1.0.3 e 1.1.6 do Dust3D usavam toda a RAM do PC (64 GB) poucos segundos depois de abrir. Com limite de 16 GB, o sistema matava o processo. Testes:

- limite de 16 GB: estourou em cerca de 8 s
- limite de 4 GB: estourou em cerca de 2 s

É a issue upstream [#184](https://github.com/huxingyi/dust3d/issues/184), que continua aberta. A única versão que funcionava era a rc.9 (2023), que não tem rig, animações nem stitching.

## A causa

O problema é a combinação **Wayland + driver NVIDIA (595.99.02, RTX 3060) + Qt6**:

1. O `main.cc` pedia OpenGL 3.3 core, mas não dizia o tipo de API.
2. No Wayland, o EGL entende o pedido como **OpenGL ES 3.3**, uma versão que não existe.
3. A criação do contexto falha com `EGL_BAD_MATCH` (3009).
4. O `QOpenGLWidget` tenta de novo a cada repaint, e cada tentativa vaza cerca de 1,6 MB no driver. Isso dá **~95 MB/s**.

Por que demorou para achar:

- O Dust3D desvia os avisos do Qt para `application.log` na pasta atual, então nada aparecia no terminal.
- Antes disso testei texturas sendo reenviadas e frames de animação como causa, e as duas hipóteses se mostraram erradas.

## Fase 1: correção (commit `414247c9`)

Uma linha em `application/sources/main.cc`:

```cpp
format.setRenderableType(QSurfaceFormat::OpenGL);
```

| | Memória após 60 s |
|---|---|
| Antes | 5,6 GB e subindo |
| Depois | ~1,3 GB, estável, 0 falhas de contexto |

O commit está separado dos outros, então dá para mandar como PR upstream se quiser. Isso ainda não foi feito.

## Fase 2: toolkit Python restaurado (commit `de80bd54`)

O autor removeu `tools/agent_modeling` no commit `02a0fc74`. Restaurei a pasta sem mudanças a partir do commit pai `3fbcaa7a`.

- O toolkit transforma uma spec JSON em `.ds3`, exporta para `.glb` usando `dust3d -o` (modo batch, sem interface) e gera um relatório e renders em PNG.
- Comandos: `build`, `lint`, `inspect`, `decompile`, `seams`, `rigs`.
- Testes: 68 passaram, 1 pulado.

## Fase 3: servidor MCP (commit `0fdb139b`)

Arquivo novo: `tools/agent_modeling/mcp_server.py`, que usa o `MCPServer` do SDK `mcp` 2.x. Ferramentas:

| Ferramenta | O que faz |
|---|---|
| `get_guide` | Devolve o `AGENT_GUIDE.md`, que explica como escrever uma spec |
| `build_model` | Recebe uma spec e gera `.ds3` + `.glb` + relatório + imagem do turnaround |
| `lint_spec` | Valida a spec sem construir nada |
| `decompile` | Converte um `.ds3` existente em spec JSON |
| `list_rigs` | Lista os rigs disponíveis |

- O nome do modelo é validado (`[A-Za-z0-9_-]`) para impedir escrita fora da pasta de modelos.
- Os modelos gerados vão para `dust/models/`, que fica fora do git.
- Está registrado no Claude Code como `dust3d` (escopo user) e aparece como ✔ Connected.
- Testes: `tests/test_mcp_server.py`, 2 passaram.

## Fase 4: instalação

- **Binário release:** `build-release/dust3d`
- **Atalhos:** `~/.local/share/applications/dust3d.desktop` e o da Área de trabalho. Os dois rodam o binário com limite de 8 GB via `systemd-run`, como segurança.
- **Comando no terminal:** `dust3d`, um symlink em `~/.local/bin`.
- **Plano B:** a rc.9 continua em `~/Applications/dust3d-rc9`.
- **Pastas:** o projeto foi movido de `~/dev` para a pasta de projetos, e a `~/dev` foi apagada.

## Comandos úteis

```bash
# recompilar
cd ~/"Área de trabalho/projects/Games-Projects/dust/build-release" && make -j16

# testes
cd ~/"Área de trabalho/projects/Games-Projects/dust/tools/agent_modeling"
DUST3D_BIN=../../build-release/dust3d QT_QPA_PLATFORM=offscreen ../../.venv/bin/python -m pytest tests

# exportar sem abrir a interface
QT_QPA_PLATFORM=offscreen dust3d modelo.ds3 -o modelo.glb
```

## Pendências

- Abrir um PR upstream só com o commit `414247c9`. Opcional, ainda não decidido.
- A pasta `build/` (debug) ficou com caminhos antigos e pode ser apagada.
- O "Á" no caminho faz o qmake mostrar avisos de `cd`, que não atrapalham o build.
- Instalação de dependências: usar `pkexec`, não `sudo`.

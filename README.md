# Talune Audio

> Crate consumida pelo [talune-app](https://github.com/Velora-Audio/talune-app), fixada por tag.

Código do Talune que fala com o sistema operacional: saída de áudio, servidor de
sessão do engine e cofre de segredos. Sem domínio, contrato nem UI.

## Crates

| Caminho | Papel |
| --- | --- |
| `interface/` | portas de saída e tipos de áudio |
| `session/` | servidor de sessão do engine |
| `windows/sidecar/` | saída WASAPI (shared/exclusive) e named pipe |
| `windows/secret/` | cofre DPAPI |
| `linux/` | saída ALSA (shared/exclusive) |
| `linux/secret/` | cofre Secret Service |
| `apple/` | saída CoreAudio (shared/hog); workspace próprio |

## Fronteiras

- Não depende de `talune-core` nem de `talune-protocol`.
- O servidor de sessão recebe o estado pronto; não produz domínio.
- Cliente do pipe, reconexão e supervisão ficam em `talune-core`.
- Segredos não implementam `Debug`, erros de cofre são opacos e o acesso ao
  armazenamento roda em thread dedicada.

## Build

Na raiz (Windows e Linux):

```sh
cargo fmt --all --check
cargo clippy --all-targets -- -D warnings
cargo test
```

CoreAudio, em macOS:

```sh
cd apple && cargo test
```

## Licença

FSL-1.1-ALv2 (source-available; cada versão vira Apache 2.0 dois anos após publicada). Ver [LICENSE](LICENSE).

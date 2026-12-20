# Avisos de Terceiros (`THIRD_PARTY_NOTICES`)

O **ArgonSys** utiliza exclusivamente dependências de terceiros sob licenças permissivas no seu núcleo privado. Nenhum código copyleft (`GPL`, `AGPL`, `LGPL`, `SSPL`) faz parte do produto.

Todos os direitos autorais e licenças das bibliotecas abaixo pertencem aos seus respectivos autores e mantenedores.

## Dependências Diretas Principais

| Biblioteca | Licença SPDX |
| --- | --- |
| `serde` | `MIT OR Apache-2.0` |
| `serde_json` | `MIT OR Apache-2.0` |
| `sha2` | `MIT OR Apache-2.0` |
| `windows-sys` | `MIT OR Apache-2.0` |

## Demais Dependências Transitivas

As dependências transitivas utilizadas na compilação do produto são licenciadas sob uma ou mais das seguintes licenças permissivas:

- `MIT OR Apache-2.0` (inclui família `windows-targets` / `windows_*`, `syn`, `quote`, `proc-macro2`, `digest`, `crypto-common`, `block-buffer`, `cpufeatures`, `cfg-if`, `itoa`, `libc`, `typenum`, `serde_core`, `serde_derive`)
- `MIT` (`generic-array`, `zmij`)
- `Unlicense OR MIT` (`memchr`)
- `(MIT OR Apache-2.0) AND Unicode-3.0` (`unicode-ident`)
- `MIT/Apache-2.0` (`version_check`)

Os textos integrais das licenças originais estão disponíveis nos respectivos repositórios oficiais e no registro `crates.io`. Quando pacotes binários oficiais forem distribuídos, os avisos completos de terceiros acompanharão a release correspondente.

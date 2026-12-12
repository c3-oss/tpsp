[![CI][ci-shield]][ci-url]
[![Release][release-shield]][release-url]
[![GitHub tag][tag-shield]][tag-url]

# `tpsp`

> o estado das linhas de trem e metrô de São Paulo no terminal

`tpsp` (acrônimo para "Transporte Público de São Paulo") é uma pequena
aplicação de linha de comando que exibe o estado atual das linhas do
[Metro][metro], [CPTM][cptm], [ViaMobilidade][viamobilidade] e
[ViaQuatro][viaquatro].

> **AVISO**: Este projeto não possui relações com o Estado de São Paulo,
> a CPTM, o Metro ou qualquer outro órgão governamental.


[metro]: http://www.metro.sp.gov.br
[cptm]: https://www.cptm.sp.gov.br
[viamobilidade]: https://www.viamobilidade.com.br
[viaquatro]: https://www.viaquatro.com.br

[ci-shield]: https://img.shields.io/github/actions/workflow/status/c3-oss/tpsp/ci.yml?label=ci&logo=github&style=flat-square
[ci-url]: https://github.com/c3-oss/tpsp/actions/workflows/ci.yml
[release-shield]: https://img.shields.io/github/actions/workflow/status/c3-oss/tpsp/release.yml?label=release&logo=github&style=flat-square
[release-url]: https://github.com/c3-oss/tpsp/actions/workflows/release.yml
[tag-shield]: https://img.shields.io/github/tag/c3-oss/tpsp.svg?logo=git&logoColor=FFF&style=flat-square
[tag-url]: https://github.com/c3-oss/tpsp/tags


## Primeira consulta

Baixe o binário na [página de versões](https://github.com/c3-oss/tpsp/releases) e coloque `tpsp` no seu `PATH`.

```sh
tpsp metro
tpsp cptm --json
```

O primeiro comando mostra as linhas do Metrô. O segundo retorna os dados da CPTM em JSON.


## Requisitos

- Go 1.26 ou superior (apenas para compilação)
- [just][just] (apenas para compilação)
- Docker (opcional, para uso via imagem de container)

[just]: https://github.com/casey/just


## Compilação

```sh
just build
```

O binário será gerado em `bin/tpsp`.


## Uso

| Comando | Linhas consultadas |
| --- | --- |
| `tpsp` | Todas as operadoras |
| `tpsp metro` | Metrô |
| `tpsp cptm` | CPTM |
| `tpsp viamobilidade` | ViaMobilidade |
| `tpsp viaquatro` | ViaQuatro |

Use `--json` para processar a resposta em scripts.
Veja [os exemplos e o formato da saída](docs/README.md#exemplos) ou
[execute com Docker](docs/README.md#docker).


## Licença

Na medida do permitido por lei, [Caian Ertl][me] renunciou a __todos os
direitos autorais e direitos conexos a este trabalho__. No espírito de
_liberdade de informação_, você é encorajado a clonar, modificar, distribuir,
compartilhar ou fazer o que quiser com este projeto! [`^C ^V`][kopimi]

[![Licença][cc-shield]][cc-url]

[me]: https://github.com/upsetbit
[cc-shield]: .github/assets/cc-0.svg
[cc-url]: https://creativecommons.org/publicdomain/zero/1.0/
[kopimi]: https://kopimi.com

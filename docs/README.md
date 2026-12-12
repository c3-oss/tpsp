# Guia do tpsp

[Instalação e compilação](../README.md) · [Exemplos](#exemplos) · [Docker](#docker)

## Uso

```text
tpsp [service] [flags]

Services:
    metro          Exibe apenas linhas do Metro
    cptm           Exibe apenas linhas da CPTM
    viamobilidade  Exibe apenas linhas da ViaMobilidade
    viaquatro      Exibe apenas linhas da ViaQuatro

    Se nenhum serviço for especificado, todas as linhas são exibidas.

Flags:
    -j, --json     Exibe a saída em formato JSON
    -v, --version  Exibe a versão do programa
    -h, --help     Exibe a ajuda
    --copyright    Exibe informações de copyright
```

### Exemplos

```sh
# Exibe o estado de todas as linhas
tpsp

# Exibe apenas as linhas do Metro
tpsp metro

# Exibe as linhas da CPTM em formato JSON
tpsp cptm --json
```

Saída de exemplo:

```
Linha              Status
---------------------------------
Azul               Operação Normal
Verde              Operação Normal
Vermelha           Operação Normal
Amarela            Operação Normal
Lilás              Operação Normal
Prata              Operação Normal
```


### Saída em JSON

```json
{
    "code": 200,
    "data": [
        {
            "line": "Azul",
            "status": "Operação Normal"
        },
        {
            "line": "Verde",
            "status": "Operação Normal"
        }
    ],
    "message": "success"
}
```


## Docker

A imagem oficial do projeto é publicada no GitHub Container Registry:

```sh
docker pull ghcr.io/c3-oss/tpsp:latest
```

Também é possível usar uma versão específica:

```sh
docker pull ghcr.io/c3-oss/tpsp:v2.0.4
```

Exemplos:

```sh
# Exibe o estado de todas as linhas
docker run --rm ghcr.io/c3-oss/tpsp:latest

# Exibe apenas as linhas do Metro
docker run --rm ghcr.io/c3-oss/tpsp:latest metro

# Exibe as linhas da CPTM em formato JSON
docker run --rm ghcr.io/c3-oss/tpsp:latest cptm --json
```

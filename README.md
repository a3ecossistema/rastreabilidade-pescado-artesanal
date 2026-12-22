Esquema de campos em JSON para registrar origem de pescado artesanal, derivado das exigências já praticadas na cadeia. Não é norma nem certificação.

# Esquema de campos para rastreabilidade de pescado artesanal

Um arquivo de esquema (JSON Schema) com os campos mínimos que um registro de origem de pescado artesanal precisa carregar para ser conferível por quem compra, fiscaliza ou consome.

## Para que serve

Quem registra a pescaria hoje preenche o que o comprador pede, cada um num formato. Sem um conjunto comum de campos, o registro não é comparável entre portos, embarcações ou compradores, e o pescado sem origem conferível não captura prêmio de preço.

Este esquema descreve **quais campos registrar e em que formato**. Ele não define procedimento de fiscalização, não substitui norma vigente e não certifica origem.

## O que está aqui

- `schema/pescado-rastreabilidade.schema.json` — o esquema, JSON Schema draft 2020-12.
- `examples/registro-exemplo.json` — um registro de exemplo, com valores fictícios marcados como exemplo.

## Campos

| Campo | Obrigatório | O que registra |
|---|---|---|
| `especie` | sim | nome comum e nome científico, quando conhecido |
| `petrecho` | sim | arte de pesca usada (rede, linha, covo, espinhel, tarrafa) |
| `embarcacao` | sim | identificação da embarcação e município de registro |
| `porto` | sim | porto ou ponto de desembarque, com município e UF |
| `data` | sim | data e hora do desembarque, em ISO 8601 com fuso |
| `responsavel` | sim | quem declara o registro e em que função |
| `captura` | não | quantidade por espécie, com unidade explícita |
| `observacoes` | não | qualquer condição que afete a origem |

## O que este esquema não prova

- Não prova aderência ao sistema nacional de rastreabilidade nem ao selo de origem instituído em 2025.
- Não prova que o pescado foi capturado na área declarada.
- Não substitui licença, autorização de pesca ou documento fiscal.

É um esquema descritivo, não uma declaração de conformidade.

## Uso

```bash
python -m json.tool examples/registro-exemplo.json > /dev/null   # sintaxe
# validação contra o esquema exige um validador JSON Schema (por exemplo, `check-jsonschema`)
```

## Licença

Texto, esquema e exemplo sob CC BY 4.0. Veja `LICENSE`.

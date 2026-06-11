# Mural de Avisos — App Inforcenter

O app do assinante lê o arquivo [`avisos.json`](avisos.json) deste repositório.
Para publicar, editar ou remover um aviso, basta editar esse arquivo aqui no
GitHub (botão do lápis ✏️) e salvar (commit). Em alguns minutos todos os
clientes passam a ver.

> 🔜 No futuro o mural será migrado para o Painel Inforcenter
> (painel.inforcenterfibra.com.br), com login para os funcionários.

## Formato de um aviso

```json
{
  "id": "2026-06-manutencao-berilo",
  "tipo": "manutencao",
  "titulo": "Manutenção programada em Berilo",
  "mensagem": "Na quinta (20/06), das 00h às 05h, faremos melhorias na rede. Sua conexão pode oscilar nesse período.",
  "cidades": ["Berilo"],
  "exibirDe": "2026-06-15",
  "exibirAte": "2026-06-20"
}
```

| Campo | Para que serve |
|---|---|
| `id` | Identificador único — **não repita**. Sugestão: `ano-mes-assunto` |
| `tipo` | `info` (azul ℹ️), `manutencao` (amarelo 🔧) ou `urgente` (vermelho ⚠️) |
| `titulo` | Título curto do aviso |
| `mensagem` | Texto completo exibido no app |
| `cidades` | Lista de cidades que verão o aviso. **Lista vazia `[]` = todos veem** |
| `exibirDe` | Data em que o aviso começa a aparecer (`AAAA-MM-DD`) |
| `exibirAte` | Última data de exibição — depois disso some sozinho |

## Regras importantes

1. O arquivo é uma **lista**: avisos separados por vírgula, entre `[` e `]`.
2. Datas sempre no formato `AAAA-MM-DD` (ex.: `2026-06-20`).
3. Aviso vencido não precisa ser apagado — ele some sozinho do app.
   Mas vale limpar os antigos de vez em quando para o arquivo não crescer.
4. Os tipos `manutencao` e `urgente` podem gerar **notificação** no celular
   dos clientes (1x por aviso). Use `urgente` com moderação.
5. Antes de salvar, confira o JSON em https://jsonlint.com se tiver dúvida —
   uma vírgula errada faz o mural inteiro ser ignorado pelo app (que passa a
   usar a última versão válida em cache).

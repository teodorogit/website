# Power BI lendo as métricas do dashboard

O Power BI lê `GET /api/dashboard/metrics` direto da API. Cada clique em **Atualizar** (Página Inicial) chama a API de novo e traz os números do momento. Nada fica em cache no servidor.

O Power BI não consegue entrar pelo Clerk, então essa rota (e só ela) também aceita uma chave fixa no cabeçalho `X-Api-Key`. A chave só lê; não dá acesso a nenhuma outra rota.

## 1. Ligar a chave no backend

Em `backend/.env`:

```
POWERBI_API_KEY=<pelo menos 32 caracteres aleatórios>
POWERBI_CLERK_USER_ID=user_...
```

- Gerar uma chave: `node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"`.
- `POWERBI_CLERK_USER_ID` é a conta cujos dados a chave lê (as vendas são separadas por conta). O id está no painel do Clerk, em Users, ou na coluna `clerk_user_id` da tabela `users`.
- Reiniciar o backend. Ele recusa subir com chave sem conta ou com menos de 32 caracteres. Com as duas variáveis vazias, o acesso por chave fica desligado.

Teste rápido:

```
curl -H "X-Api-Key: <chave>" http://localhost:3001/api/dashboard/metrics
```

## 2. Criar os parâmetros no Power BI Desktop

Página Inicial → Transformar dados → Gerenciar Parâmetros → Novo. Criar dois, ambos do tipo Texto:

| Nome | Valor |
|---|---|
| `ApiUrl` | `http://localhost:3001` (sem barra no final) |
| `ApiKey` | a chave do passo 1 |

## 3. Criar as consultas

Para cada bloco abaixo: Página Inicial → Nova Fonte → Consulta Nula, abrir o Editor Avançado, colar o código e renomear a consulta com o nome indicado. Os nomes precisam ser exatamente esses, porque uma consulta usa a outra.

Na primeira execução o Power BI pede a credencial de `ApiUrl`: escolher **Anônimo** (a chave já vai no cabeçalho).

### `Metricas` (função)

```powerquery
(optional ano as nullable number) as record =>
let
    Consulta = if ano = null then [] else [year = Number.ToText(ano)],
    Resposta = Web.Contents(
        ApiUrl,
        [
            RelativePath = "api/dashboard/metrics",
            Query = Consulta,
            Headers = [#"X-Api-Key" = ApiKey, Accept = "application/json"]
        ]
    )
in
    Json.Document(Resposta)
```

### `Anos`

Uma resposta da API por ano, do ano da primeira venda até o ano atual. Clicar com o botão direito nela e desmarcar **Habilitar carga**: ela só alimenta as outras.

```powerquery
let
    Atual = Metricas(null),
    AnoAtual = Atual[year],
    AnoDaPrimeiraVenda =
        if Atual[firstSaleDate] = null then AnoAtual else Number.FromText(Text.Start(Atual[firstSaleDate], 4)),
    // A API aceita anos a partir de 2000; uma venda com data futura não puxa o início para depois de hoje.
    Inicio = List.Min({List.Max({AnoDaPrimeiraVenda, 2000}), AnoAtual}),
    Lista = List.Numbers(Inicio, AnoAtual - Inicio + 1)
in
    List.Transform(Lista, each Metricas(_))
```

### `LucroMensal`

Lucro mensal × anual: uma linha por mês de cada ano.

```powerquery
let
    Linhas = List.Combine(
        List.Transform(Anos, (m) => List.Transform(m[monthlyProfit], (linha) => linha & [year = m[year]]))
    ),
    Tabela = Table.FromRecords(Linhas),
    ComMes = Table.AddColumn(Tabela, "mes", each #date([year], [month], 1), type date)
in
    Table.TransformColumnTypes(
        ComMes,
        {
            {"year", Int64.Type},
            {"month", Int64.Type},
            {"revenue", Currency.Type},
            {"cost", Currency.Type},
            {"profit", Currency.Type},
            {"revenueWithoutCost", Currency.Type}
        }
    )
```

### `DiasDaSemana`

Dia que mais vende: sete linhas por ano. `melhor` marca o dia eleito pela API.

```powerquery
let
    Nomes = {"Segunda", "Terça", "Quarta", "Quinta", "Sexta", "Sábado", "Domingo"},
    Linhas = List.Combine(
        List.Transform(
            Anos,
            (m) =>
                List.Transform(
                    m[salesByWeekday],
                    (linha) =>
                        linha
                            & [
                                year = m[year],
                                diaDaSemana = Nomes{linha[isoWeekday] - 1},
                                melhor = m[bestWeekday] <> null and m[bestWeekday][isoWeekday] = linha[isoWeekday]
                            ]
                )
        )
    )
in
    Table.TransformColumnTypes(
        Table.FromRecords(Linhas),
        {
            {"year", Int64.Type},
            {"isoWeekday", Int64.Type},
            {"diaDaSemana", type text},
            {"revenue", Currency.Type},
            {"quantity", Int64.Type},
            {"salesCount", Int64.Type},
            {"occurrences", Int64.Type},
            {"averageRevenue", Currency.Type},
            {"melhor", type logical}
        }
    )
```

Para o gráfico ficar de segunda a domingo: selecionar a coluna `diaDaSemana` → Classificar por Coluna → `isoWeekday`.

### `SemanasDoMes`

Semana do mês que mais vende: cinco linhas por ano. Cada "semana" é um bloco de dias do mês.

```powerquery
let
    Linhas = List.Combine(
        List.Transform(
            Anos,
            (m) =>
                List.Transform(
                    m[salesByWeekOfMonth],
                    (linha) =>
                        linha
                            & [
                                year = m[year],
                                semanaDoMes =
                                    Number.ToText(linha[weekOfMonth])
                                        & "ª (dias "
                                        & Number.ToText(linha[startDay])
                                        & "–"
                                        & Number.ToText(linha[endDay])
                                        & ")",
                                melhor =
                                    m[bestWeekOfMonth] <> null
                                        and m[bestWeekOfMonth][weekOfMonth] = linha[weekOfMonth]
                            ]
                )
        )
    )
in
    Table.TransformColumnTypes(
        Table.FromRecords(Linhas),
        {
            {"year", Int64.Type},
            {"weekOfMonth", Int64.Type},
            {"semanaDoMes", type text},
            {"startDay", Int64.Type},
            {"endDay", Int64.Type},
            {"revenue", Currency.Type},
            {"quantity", Int64.Type},
            {"salesCount", Int64.Type},
            {"months", Int64.Type},
            {"averageRevenue", Currency.Type},
            {"melhor", type logical}
        }
    )
```

### `Produtos`

Produto que mais vendeu: até cinco linhas por ano, já na ordem (`posicao` 1 é o mais vendido).

```powerquery
let
    Linhas = List.Combine(
        List.Transform(
            Anos,
            (m) =>
                List.Transform(
                    List.Positions(m[topProducts]),
                    (i) => m[topProducts]{i} & [year = m[year], posicao = i + 1]
                )
        )
    ),
    Colunas = {"year", "posicao", "productId", "productName", "quantity", "revenue"},
    // Sem nenhuma venda a lista vem vazia; a tabela mantém as colunas para os visuais não quebrarem.
    Tabela = Table.FromRecords(Linhas, Colunas, MissingField.UseNull)
in
    Table.TransformColumnTypes(
        Tabela,
        {
            {"year", Int64.Type},
            {"posicao", Int64.Type},
            {"productId", type text},
            {"productName", type text},
            {"quantity", Int64.Type},
            {"revenue", Currency.Type}
        }
    )
```

### `Resumo`

Totais e média de vendas: uma linha por ano, boa para cartões.

```powerquery
let
    Linhas = List.Transform(
        Anos,
        (m) =>
            m[totals]
                & m[averageSales]
                & [
                    year = m[year],
                    firstSaleDate = m[firstSaleDate],
                    produtoMaisVendido =
                        if m[bestSellingProduct] = null then null else m[bestSellingProduct][productName],
                    melhorDiaDaSemana = if m[bestWeekday] = null then null else m[bestWeekday][isoWeekday],
                    melhorSemanaDoMes = if m[bestWeekOfMonth] = null then null else m[bestWeekOfMonth][weekOfMonth]
                ]
    )
in
    Table.TransformColumnTypes(
        Table.FromRecords(Linhas),
        {
            {"year", Int64.Type},
            {"revenue", Currency.Type},
            {"cost", Currency.Type},
            {"profit", Currency.Type},
            {"revenueWithoutCost", Currency.Type},
            {"quantity", Int64.Type},
            {"salesCount", Int64.Type},
            {"sellingDays", Int64.Type},
            {"perSellingDay", Currency.Type},
            {"perSale", Currency.Type},
            {"firstSaleDate", type date},
            {"produtoMaisVendido", type text},
            {"melhorDiaDaSemana", Int64.Type},
            {"melhorSemanaDoMes", Int64.Type}
        }
    )
```

## 4. Montar os visuais

Fechar e Aplicar. Sugestão para as cinco métricas:

| Métrica | Visual | Tabela e campos |
|---|---|---|
| Produto que mais vendeu | Barras | `Produtos`: `productName` por `quantity` |
| Média de vendas | Cartões | `Resumo`: `perSellingDay` (por dia com venda) e `perSale` (por registro de venda) |
| Dia que mais vende | Colunas | `DiasDaSemana`: `diaDaSemana` por `averageRevenue` |
| Semana do mês que mais vende | Colunas | `SemanasDoMes`: `semanaDoMes` por `averageRevenue` |
| Lucro mensal × anual | Colunas + cartão | `LucroMensal`: `mes` por `profit`; cartão com a soma de `profit` |

Um filtro de `year` em cada tabela (ou uma tabela de anos relacionada às cinco) troca o ano de tudo.

O significado exato de cada campo está em `BACKEND_SCOPE.md`, na seção `GET /api/dashboard/metrics`. Dois pontos que evitam leitura errada:

- "Melhor" dia e "melhor" semana do mês são eleitos pela média (`averageRevenue`), não pelo total. Por isso os gráficos sugeridos usam a média.
- `revenueWithoutCost` acima de zero quer dizer que parte das vendas foi registrada com custo 0, e o lucro está superestimado.

## Limites

- **Dados de uma conta só:** a chave lê a conta de `POWERBI_CLERK_USER_ID`. Para outra conta, trocar a variável e reiniciar.
- **A chave fica dentro do arquivo `.pbix`** (no parâmetro `ApiKey`). Quem recebe o arquivo recebe a chave. Para invalidar uma chave, trocar `POWERBI_API_KEY` e reiniciar o backend.
- **Uma chamada por ano a cada atualização**, mais uma para descobrir os anos.
- **Power BI Service (publicado):** só atualiza sozinho se a API estiver acessível pela internet, ou por um gateway de dados quando ela está em `localhost`. Na credencial da fonte, usar Anônimo e marcar "Ignorar teste de conexão".

# Modelos Wondercraft

Modelos de preenchimento usados pela skill. São andaimes, não moldes:
a forma de cada lição muda com o tema e com o aluno.

## Cartão de curso

```markdown
**Curso: <título curto>**
<Promessa em 1-2 frases, falando com o aluno: "você vai...">

Ao final, você vai:
- **<Verbo>** <habilidade 1>
- **<Verbo>** <habilidade 2>
- **<Verbo>** <habilidade 3>
- **<Verbo>** <habilidade 4>

<X> seções · <Y> lições · ~3 min cada · modo <ler/ouvir/assistir/praticar>

### <Seção 1 — problema que ela resolve>
1. <Lição com título-descoberta>
2. ...
```

## Lição completa (leitura contínua)

```markdown
**Lição <n> — <título-descoberta>**

<Pergunta-gancho ligando um fato concreto à dúvida central.>

## <Caso ou história>
<Narrativa curta que encarna o conceito.>

<Cartão-resumo visual: linha do tempo, ciclo ou comparação em tópicos.>

## <Nome do conceito>
<Definição depois do caso + suposição escondida do senso comum.>
<Pergunta reflexiva ao aluno.>

## <Evidência>
<Estudo, dado ou segundo caso, com fonte citada quando houver fonte real.>

## <Releitura aplicada>
<O conceito traduzido para a situação do aluno.>

## Confira você mesmo
1. <Escolha entre duas leituras>
2. <Completar a frase do mecanismo>
3. <Mini-cenário com alternativas>
<Cada uma com explicação do acerto e do erro, depois da tentativa.>

## Continue
<Próximas lições da seção, pelo título.>
```

## Cartão de revisão espaçada

```json
{
  "pergunta": "Quem controla o que entra e sai da célula?",
  "resposta": "A membrana",
  "curso": "Célula — o básico",
  "ultima_revisao": "2026-12-06",
  "proxima_revisao": "2026-12-07",
  "desempenho": "de_novo | dificil | bom | facil"
}
```

## Estado do aluno (progresso.json)

```json
{
  "xp": 40,
  "nivel": 1,
  "sequencia_dias": 1,
  "congelamentos": 0,
  "ultima_data_estudo": "2026-12-06",
  "cursos": [
    {
      "titulo": "Célula — o básico",
      "objetivo": "entender o básico",
      "modo": "ler",
      "licao_atual": 5,
      "concluidas": [1, 2, 3, 4]
    }
  ],
  "revisoes": []
}
```

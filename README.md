# Wondercraft — Arte da Curiosidade

**AI tutor agent skill: learn anything in 3-minute micro-lessons.**
Wondercraft is an open-source `SKILL.md` agent skill (Claude Code, Codex and
compatible agents) that turns any topic, link or notes into a personalized
microlearning course with a Socratic AI tutor, XP, daily streaks, ranks and
FSRS-style spaced repetition review.

Skill em português brasileiro que transforma qualquer tema, link ou anotações
em um curso pessoal de microlições de cerca de 3 minutos — um "Duolingo para
aprender qualquer coisa" dentro do seu agente de IA.

`agent-skill` · `ai-tutor` · `microlearning` · `spaced-repetition` · `fsrs` ·
`learn-anything` · `education` · `claude-code` · `codex` · `skill-md`

## Experiência

- Curso personalizado pelo objetivo, repertório e forma de aprender do aluno
- Microlições com gancho, ideia central, apoio visual e exercício interativo
- Modos **ler**, **ouvir** (roteiro de podcast/áudio quando houver ferramenta), **assistir** (storyboard/vídeo quando houver ferramenta) e **praticar**
- Tutor socrático para dúvidas a qualquer momento
- XP, níveis, sequência diária e congelamento de sequência
- Revisão espaçada global, misturando todos os cursos
- Canvas para explorar ideias em paralelo
- Curso organizado para compartilhar, com exercícios, gabarito e cartões de revisão

## Como usar

**Num agente com suporte a skills** (formato `SKILL.md`): copie a pasta `wondercraft` para a pasta de skills do agente e peça "me ensina X" ou use `/aprender X`.

**Num chatbot comum**: cole o conteúdo do `SKILL.md` no início da conversa e depois peça o tema.

## Comandos

- `/aprender <tema>` — cria um curso novo e começa
- `/licao` — próxima lição
- `/revisar` — revisões vencidas
- `/ler`, `/ouvir`, `/assistir`, `/praticar` — troca o modo
- `/canvas <tema>` — ideias em paralelo
- `/progresso` — XP, sequência, cursos e revisões
- `/compartilhar` — organiza o curso para compartilhar

Áreas de força: agentes de IA, saúde digital, programação e open-source.

Criada para o ecossistema Asclépio, de Marlon Ferreira (marlon-agents).

## Estrutura

```
wondercraft/
├── SKILL.md              # a skill: sistema de aprendizagem completo
├── references/
│   └── modelos.md        # modelos de cartão de curso, lição, revisão e progresso
├── examples/
│   ├── celula.md         # sessão real de teste
│   └── celula-demo.md    # demonstração completa: diagnóstico, lições, XP e revisão
├── README.md
└── LICENSE               # MIT
```

## Ranking

XP vira nível (100 XP por nível) e nível vira patente de curiosidade:
Aprendiz → Explorador → Investigador → Mestre de Perguntas → Sábio Curioso.
Sequência diária, congelamento e revisão espaçada global mantêm o hábito
sem culpa e sem competição.

## Keywords

AI tutor, agent skill, SKILL.md, microlearning, micro-lessons, spaced
repetition, FSRS, flashcards, gamified learning, daily streak, XP, Socratic
tutor, personalized course generator, learn anything, educação, aprendizagem
ativa, revisão espaçada, microlições, tutor de IA.

## Demonstração

Veja a [demonstração completa com o tema célula](examples/celula-demo.md): diagnóstico, curso personalizado, microlições em formatos variados, interação, correção, XP, sequência, revisão espaçada e canvas.

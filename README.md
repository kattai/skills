# Minhas skills

Aqui está a lista das skills que tenho instaladas para usar com Claude Code e Codex. São 673, separadas por assunto, com uma linha em português dizendo o que cada uma faz e um link para quem criou.

Skill é uma pasta com um arquivo `SKILL.md`, e dentro dele vão as instruções para o agente fazer uma tarefa específica, tipo revisar um PR ou montar um workflow no n8n. O agente lê o nome e a descrição de todas e só abre o resto quando o pedido combina com alguma.

## Categorias

| Categoria | Skills | O que tem |
|---|---:|---|
| [n8n e automação](categorias/n8n.md) | 64 | Criar, testar e depurar workflows e agentes no n8n. Inclui as skills internas do time do n8n. |
| [Engenharia de software](categorias/engenharia.md) | 91 | Planejamento, código, testes, revisão, segurança e deploy. |
| [Agentes, produtividade e contexto](categorias/agentes.md) | 51 | Prompts, delegação entre agentes, economia de tokens e criação de skills. |
| [pstack](categorias/pstack.md) | 56 | Pacote da Cursor com um jeito de trabalhar e vários princípios curtos de engenharia. |
| [gstack](categorias/gstack.md) | 55 | Pacote do Garry Tan, com skills que vão da ideia ao deploy. |
| [Design, UI e UX](categorias/design.md) | 58 | Direção visual, UX, frontend, animação e Figma. |
| [3D, jogos e Three.js](categorias/3d.md) | 31 | Blender, Unity e Three.js. |
| [Escrita e marketing](categorias/escrita.md) | 8 | Revisão de texto com cara de IA, estrutura de artigos e psicologia de marketing. |
| [Estudo e aprendizado](categorias/estudo.md) | 8 | Aprender um assunto novo ou pedir uma explicação mais clara. |
| [Incluídas no Claude](categorias/claude.md) | 13 | Skills da Anthropic que já vêm no app do Claude. |
| [Construção civil e BIM](categorias/construcao.md) | 238 | Orçamento, BIM, cronograma, canteiro e documentos de obra. |

Mais de um terço da lista é de construção civil porque instalei o [pacote da DDC](https://github.com/datadrivenconstruction/DDC_Skills_for_AI_Agents_in_Construction) inteiro.

## dopamina

É a única skill com os arquivos neste repositório, em [`skills/dopamina`](skills/dopamina). Ela descreve um estilo de interface com cara de jogo antigo, com pixel, CRT e dither. Cada item tem uma raridade, de Comum a Lendário, e toda ação responde com som, XP ou confete.

```bash
npx skills add kattai/skills --skill dopamina
```

## Instalar as outras

Abra a categoria, veja o repositório na coluna "Origem" e use o mesmo comando com ele. Para instalar a `tdd` do Matt Pocock, por exemplo:

```bash
npx skills add mattpocock/skills --skill tdd
```

O comando precisa do Node.js. Também dá para copiar a pasta da skill para `~/.claude/skills` ou `~/.codex/skills`.

Leia o `SKILL.md` antes de instalar, porque o agente vai seguir o que estiver escrito ali e algumas skills trazem scripts. E não recomendo instalar tudo: as descrições ocupam contexto mesmo quando a skill não é usada.

## Plugins

No Claude Code também uso [caveman](https://github.com/JuliusBrussee/caveman), [ponytail](https://github.com/DietrichGebert/ponytail), [claude-mem](https://github.com/thedotmack/claude-mem), [andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills), [claude-video](https://github.com/bradautomates/claude-video), [vibe-wise](https://github.com/nykooi1/vibe-wise) e [pstack](https://github.com/cursor/plugins). O caveman encurta as respostas e o ponytail puxa o agente para a solução mais simples. Esses dois ficam ligados em toda sessão.

## Créditos

Quase tudo aqui foi feito por outras pessoas, por isso deixei só os links. A licença de cada skill é a do repositório original.

Parte das origens foi identificada só pelo nome da skill, então pode ter erro. Ainda não achei de onde vieram `FlowForge`, `no-ai-slop` e `show-me`. Se você souber, ou se algum crédito estiver errado, [abre uma issue](https://github.com/kattai/skills/issues).

# 🦜 Poliglota

Site para aprender línguas com a mesma experiência das apps mais conhecidas, mas com uma diferença: **é grátis para sempre, sem anúncios, sem vidas, sem planos pagos e sem interrupções. O treino nunca acaba.**

## A promessa

| Nas outras apps | Na Poliglota |
|---|---|
| Anúncios entre lições | Zero anúncios |
| Vidas que acabam e te param | Sem vidas: errar não tem castigo |
| Planos mensais ou anuais | Tudo grátis, sem registo |
| Lições com fim | Treino infinito |

## O que já faz

- **9 línguas**: português, inglês, espanhol, francês, alemão, italiano, japonês, chinês e coreano
- Escolhes a língua que falas (português ou inglês) e a que queres aprender; qualquer combinação funciona
- 4 tipos de exercício: escolher a imagem, ouvir e escolher, "como se diz" e traduzir a frase com banco de palavras
- Áudio de pronúncia (voz do próprio dispositivo)
- XP, barra de ciclo e sequência diária 🔥 com calendário da semana (só motivação, nunca bloqueia nada)
- Modo escuro automático e layout para telemóvel e computador
- Um único ficheiro `index.html`, sem servidor nem dependências
- O progresso fica guardado no browser (`localStorage`)

## Como funciona o treino infinito

- Os exercícios são gerados em lotes de 11. Quando um lote acaba, o site gera outro, por isso nunca há ecrã final.
- Errar não custa nada: o exercício volta 3 posições à frente na fila.
- Cada resposta certa dá 2 XP. A cada 10 certas, há +10 XP e um aviso discreto no topo, sem ecrã a bloquear.
- A sequência 🔥 sobe ao fim de 5 respostas certas num dia.

## Porque pode ser grátis para sempre

É um site estático no GitHub Pages: sem servidor, sem base de dados e sem contas. As vozes vêm do dispositivo (Web Speech API) e o progresso fica no browser. Não há custos por utilizador, por isso não há nada para cobrar.

Limites a conhecer: a qualidade das vozes depende do dispositivo, e o progresso fica guardado só nesse browser.

## Como publicar

1. Cria um repositório no GitHub (por exemplo `poliglota`) e envia estes ficheiros.
2. Vai a *Settings → Pages → Deploy from a branch → main / root*.
3. O site fica em `https://O-TEU-UTILIZADOR.github.io/poliglota/`.

Para testar localmente, basta abrir o `index.html` no browser.

## Estrutura

```
poliglota/
├── index.html   # o site inteiro (HTML + CSS + JS)
├── README.md    # este ficheiro
└── PROMPTS.md   # todos os prompts para reconstruir e evoluir o site
```

## Como o conteúdo está organizado

Todas as línguas partilham os mesmos conceitos, pela mesma ordem. Por isso qualquer língua pode ser a de origem ou a de destino, sem duplicar conteúdo.

| Variável | O que é |
|---|---|
| `LG` | Línguas: bandeira e código de voz |
| `N` | Nome de cada língua (em português e em inglês) |
| `E` | Emojis dos 21 conceitos |
| `W` | Palavras de cada língua, na mesma ordem que `E` |
| `SN` | 6 frases traduzidas para todas as línguas |
| `T` | Textos da interface em português e inglês |

**Adicionar uma língua:** acrescenta uma entrada em `LG`, em `N` (as duas línguas de interface), em `W` e em cada frase de `SN`.
**Adicionar um conceito:** acrescenta um emoji em `E` e uma palavra, na mesma posição, em cada língua de `W`.
**Adicionar uma frase:** acrescenta um objeto em `SN` com a tradução nas 9 línguas.

## Roadmap

- [ ] Mais conceitos e frases (viagens, família, trabalho)
- [ ] Modo offline (PWA)
- [ ] Mais exercícios: escrever o que se ouve, ligar pares
- [ ] Repetição espaçada para palavras erradas
- [ ] Mais línguas de origem na interface

## Aviso

Projeto independente, sem qualquer ligação a outras marcas. Não usa logótipos, personagens ou ilustrações de terceiros.

## Licença

MIT

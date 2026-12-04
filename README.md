# Home Gym — Treino em Casal

Página web única (`treino/treino-casal.html`) com a rotina semanal de treino em casa de um casal. Os objetivos dos dois são ganho de massa muscular, perda de gordura e definição. A página é pensada para o celular: mostra o treino do dia, as cargas de cada um, o temporizador de descanso e uma animação de cada exercício.

> **Aviso:** esta rotina é educativa e não substitui avaliação médica nem o acompanhamento presencial de educador físico, fisioterapeuta e nutricionista.

---

## Sumário

- [Como usar](#como-usar)
- [Funcionalidades](#funcionalidades)
- [A rotina](#a-rotina)
- [Perfis e adaptações](#perfis-e-adaptações)
- [Progressão de 4 semanas](#progressão-de-4-semanas)
- [Animações dos exercícios](#animações-dos-exercícios)
- [Equipamentos considerados](#equipamentos-considerados)
- [Estrutura do código](#estrutura-do-código)
- [Como editar](#como-editar)
- [Dados salvos no aparelho](#dados-salvos-no-aparelho)
- [Privacidade](#privacidade)
- [Histórico](#histórico)

---

## Como usar

O projeto é um único arquivo HTML autocontido: o CSS e o JavaScript estão dentro dele. A única coisa que vem de fora são as fontes do Google Fonts e as animações dos exercícios.

| Onde abrir | Funciona? | Observação |
|---|---|---|
| Hospedado num endereço próprio (GitLab Pages, GitHub Pages ou qualquer hospedagem estática) | Sim, completo | Forma recomendada para usar no celular. |
| Arquivo aberto direto no aparelho (`file://`) | Quase tudo | As animações carregam, mas o comportamento muda de navegador para navegador. |
| Visualizador de artefatos do Claude | Parcial | O Claude bloqueia imagens e vídeos de outros sites. No lugar das animações aparece um aviso. |

### Publicar no GitLab Pages

Crie um `.gitlab-ci.yml` na raiz do projeto:

```yaml
pages:
  stage: deploy
  script:
    - mkdir -p public
    - cp -r treino public/
    - cp treino/treino-casal.html public/index.html
  artifacts:
    paths:
      - public
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

Depois do pipeline, a página fica no endereço de Pages do projeto (em **Deploy → Pages**, nas configurações do GitLab). Se o GitLab estiver atrás do Cloudflare, confira se o domínio de Pages não sofre o mesmo bloqueio de bots.

---

## Funcionalidades

- **Navegação:** os 7 dias da semana (Seg a Dom) mais quatro abas de informação: Guia, Progressão, Alimentação e Segurança. Ao abrir, a página vai para o dia de hoje. Cada aba tem endereço próprio (`#seg`, `#ter`… `#guia`, `#progressao`, `#alimentacao`, `#seguranca`).
- **Semana do ciclo (1 a 4):** o seletor no topo muda a orientação da semana e ajusta as séries automaticamente:
  - semana 1: uma série a menos nos exercícios de 4 séries;
  - semana 4 (deload): no máximo 2 séries.
- **Treino Juntos / Só ele / Só ela:**
  - **Juntos:** o cartão mostra as orientações dos dois, o modo de treinar em dupla (série alternada, lado a lado, bi-set, circuito, revezamento) e, quando ele faz outra variação, a linha "Ele faz: …" com o botão **Ver versão dele**.
  - **Só ele / Só ela:** o cartão mostra só as orientações, a carga e a animação de quem está treinando. No modo "Só ele", o título já traz a variação dele (com "No lugar de: …").
- **Progresso separado por pessoa:** cada um marca o que concluiu. O que é marcado no modo Juntos conta para os dois. Os dias concluídos ganham um ponto na barra de dias.
- **Cargas por semana:** um campo para a carga dele e outro para a dela, por exercício. Dentro do campo aparece a carga da semana anterior como referência.
- **Temporizador e cronômetro:** ficam fixos no rodapé.
  - Descanso com atalhos de 30 s, 45 s, 60 s, 90 s e 2 min, botão +15 s e Parar.
  - Botão "Descansar X s" em cada cartão.
  - Bipe e vibração no fim do descanso.
  - Tela mantida acesa quando o navegador permite.
- **Animação de cada exercício:** roda em loop, sem som, como um GIF (veja [Animações](#animações-dos-exercícios)).
- **Detalhes de cada cartão:**
  - séries, repetições, descanso, cadência e RPE;
  - adaptação para ele e para ela, com caixas **Atenção** nos ajustes de segurança;
  - versão mais fácil e versão mais difícil;
  - 3 pontos-chave de execução e erros comuns.
- **Blocos de cada dia:** aquecimento, cardio e volta à calma, cada um com o seu checkbox.
- **Tema:** automático, claro ou escuro.
- **Aviso de armazenamento:** se o navegador bloquear o armazenamento local (por exemplo, numa janela anônima), a página avisa que as marcações não serão salvas.

---

## A rotina

Cada grupo muscular recebe estímulo forte 2 vezes por semana, com pelo menos 1 dia de intervalo entre os dias pesados do mesmo grupo. Os dias de treino duram de 60 a 75 minutos:
- 10 min de aquecimento, incluindo o bloco de coluna McGill;
- 40 a 45 min de força;
- 12 a 15 min de cardio;
- 6 a 8 min de volta à calma.

| Dia | Foco | Grupos | Intensidade | Duração | Juntos |
|---|---|---|---|---|---|
| Seg | Inferiores A | Quadríceps, glúteos, glúteo médio, adutores (isometria), panturrilha, core | Alta | 65–75 min | Série alternada |
| Ter | Superiores A | Peito, costas, ombros, manguito rotador, core + intervalado na bike | Alta | 65–70 min | Série alternada |
| Qua | Recuperação ativa | Cardio em Zona 2 + mobilidade | Leve | 50–60 min | Revezamento esteira/bike |
| Qui | Inferiores B | Posterior de coxa, glúteos, adutores, core anti-rotação | Alta | 65–75 min | Série alternada |
| Sex | Superiores B | Costas, ombros, braços, core | Alta | 60–70 min | Bi-set em dupla |
| Sáb | Circuito em dupla | Corpo todo + cardio (carga moderada) | Moderada | 60–65 min | Circuito em dupla |
| Dom | Recuperação e check-in | Caminhada, mobilidade, registro semanal | Leve | 45–60 min | Lado a lado |

São 54 cartões de exercício no total.

**Cardio:** a página descreve as zonas em linguagem simples, pelo teste da fala:

| Zona | Como se sente | Teste da fala |
|---|---|---|
| Zona 1 | Muito leve | Dá para conversar e até cantar |
| Zona 2 | Base | Conversa em frases completas |
| Zona 3 | Moderado | Só frases curtas |
| Zona 4 | Forte, usada nos tiros | Só poucas palavras |

As frequências cardíacas foram estimadas para cada um pela fórmula 208 − 0,7 × idade. Os tiros fortes ficam na bike, que tem menos impacto que a esteira portátil.

---

## Perfis e adaptações

| | Ele | Ela |
|---|---|---|
| Dados | 30 anos · 1,65 m · 74 kg | 25 anos · 1,67 m · 75 kg |
| Pontos de atenção | Desgaste no joelho; dor lombar recorrente (4 travamentos); histórico de bursite no ombro direito; hérnia inguinal operada em abril de 2026; tendinopatia leve dos adutores e inicial do posterior de coxa, ambos à esquerda (ressonância de out/2025) | Dor lombar ocasional, ligada ao trabalho de esteticista; dor muscular no quadril |
| Principais ajustes | Agachamento até uma caixa, com base estreita; afundos curtos e para trás; sem sumô e sem swing; remadas sempre apoiadas; nada de carga acima da cabeça na sexta e no sábado; isometrias para os tendões (adução com almofada, ponte isométrica, Copenhagen com o joelho apoiado); bike como cardio principal; respirar sem prender o ar | Glúteo médio 2 vezes por semana (caminhada lateral, ostra, prancha lateral, Copenhagen); dobradiça de quadril com o terra romeno; mais séries de glúteo; carga máxima do kit na elevação pélvica |
| Retorno ao treino | Semanas 1–2 com versões de retorno (sem terra romeno, afundo ou flexora deslizante); volta gradual nas semanas 3–4; regra das 24 h para dor | — |

A aba **Segurança** reúne os sinais para parar o treino e procurar atendimento, incluindo os sinais de urgência ligados à lombar e à hérnia. Também tem a regra de dor de 0 a 10, o plano para quando a lombar travar e orientações para o trabalho em pé dela.

---

## Progressão de 4 semanas

| Semana | Nome | Séries | Esforço | Cardio |
|---|---|---|---|---|
| 1 | Adaptação | 1 a menos nos exercícios de 4 séries | RPE 6–7 | Intervalado com 4 tiros |
| 2 | Acúmulo | Todas | RPE 7–8 | Intervalado com 6 tiros |
| 3 | Intensificação | Todas, com dupla progressão | RPE 8 (até 9 na última série) | Intervalado com 8 tiros |
| 4 | Deload | No máximo 2 | RPE 6 | Só Zona 2 |

- **Dupla progressão:** quando chegar ao topo da faixa de repetições em todas as séries, aumente a carga e volte para o início da faixa.
- **Quando o kit de 20 kg ficar leve,** use nesta ordem:
  1. descida mais lenta;
  2. pausas;
  3. 1½ repetição;
  4. versão com uma perna ou um braço;
  5. mais repetições;
  6. descanso menor;
  7. rest-pause, só para ela e só na última série.
- **Para as articulações e os tendões dele,** progrida nesta ordem: amplitude, depois repetições, depois carga.

A aba **Alimentação** traz estimativas de ponto de partida, não uma dieta: proteína, calorias com déficit moderado, hidratação e sono para cada um. Ela recomenda acompanhamento com nutricionista.

---

## Animações dos exercícios

A animação é mostrada em loop, sem som e sem controles, como um GIF. Ela só carrega quando o cartão aparece na tela e pausa quando sai.

| Fonte | Uso | Formato |
|---|---|---|
| **BeFit** (appbefit.com) | Fonte principal: 37 cartões, mais as variações dele | MP4 curto em `befit.nyc3.cdn.digitaloceanspaces.com`, com miniatura |
| **Gif do Treino** (gifdotreino.com) | Reserva para 11 cartões que a BeFit não tem: bike, caminhada, agachamento isométrico na parede, glúteo em 4 apoios, caminhada lateral com elástico, panturrilha com uma perna, afundo reverso, flexora com toalha, escalador, abertura torácica | GIF |
| Sem animação | Adução isométrica com almofada, respiração 90/90, pull-apart com elástico, mobilidade de tornozelo, postura da criança e o agachamento com desenvolvimento do sábado (para ele há a variação goblet) | — |

- **Como os arquivos foram conferidos:**
  - o endereço de cada animação foi testado simulando uma página hospedada em outro domínio, e nenhum dos dois sites bloqueia isso;
  - os nomes dos arquivos e as miniaturas foram revisados para confirmar o movimento;
  - foi feito um teste completo num celular emulado, com rede real.
- **Arquivos não copiados:** as animações são carregadas dos sites originais, e o crédito aparece no cartão.
- **Direitos:** o Gif do Treino informa "todos os direitos reservados". Antes de tornar a página pública, vale pedir autorização ao site.
- **Recolhimento de joelhos:** a animação da BeFit é feita numa bola suíça; o movimento é o mesmo feito no pilates board.

---

## Equipamentos considerados

- Esteira portátil dobrável (caminhada e corrida leve)
- Bicicleta ergométrica
- Mini pilates / prancha multifuncional (*pilates board*) com bandas elásticas, alças, barra e apoios para flexão
- Kit de halteres ajustáveis de 20 kg no total: monta halteres, barra ou kettlebell
- Tapete

---

## Estrutura do código

Tudo está em `treino/treino-casal.html`, com cerca de 130 KB, sem nenhuma dependência de JavaScript.

| Parte | O que contém |
|---|---|
| `<style>` | Tokens de cor e tipografia em `:root` (fontes Barlow Condensed e Inter), temas claro e escuro (`prefers-color-scheme` e `data-theme`), layout pensado primeiro para o celular |
| `SEMANAS` | Nome e orientação de cada semana do ciclo |
| `MCGILL` | Texto do bloco de coluna usado nos aquecimentos |
| `DIAS` | A rotina: um objeto por dia, com `aq` (aquecimento), `ex` (exercícios), `cardio`, `vc` (volta à calma), `nota`, `intro`/`introSolo` (circuito de sábado) e `rest`/`noLoad` (dias leves, sem campo de carga) |
| `MEDIA` | Animação de cada cartão, por ID (`seg-1`, `qui-3`…) |
| Armazenamento | `loadState` / `saveState` com `try/catch` e aviso se o `localStorage` falhar |
| Renderização | `renderNav`, `renderDay`, `exCard`, `listBlock`, mais as páginas `PAGES.guia`, `PAGES.progressao`, `PAGES.alimentacao` e `PAGES.seguranca` |
| Animações | `mediaFor`, `mediaInner`, `renderMedia` e um `IntersectionObserver` para carregar e pausar sob demanda |
| Temporizador | Descanso e cronômetro baseados em `Date.now()` (precisos mesmo com a aba em segundo plano), bipe com Web Audio, vibração e *wake lock* |

### Campos de um exercício (`DIAS[i].ex[j]`)

| Campo | Significado |
|---|---|
| `n` | Nome do exercício principal |
| `eq` | Equipamento |
| `s`, `r` | Séries e repetições (ou tempo) |
| `d` | Descanso em segundos (`0` = sem temporizador) |
| `c` | Cadência (ex.: `3-1-1` = 3 s descendo, 1 s de pausa, 1 s subindo) |
| `rpe` | Esforço alvo (1–10) |
| `j` | Como fazer em dupla (só aparece no modo Juntos) |
| `ele`, `ela` | Orientação e carga para cada um |
| `eleC`, `elaC` | Caixa **Atenção** com o ajuste de segurança |
| `eleN` | Nome da variação que ele faz, quando é diferente |
| `f`, `p` | Versão mais fácil e versão mais difícil |
| `t`, `e` | Pontos-chave de execução e erros comuns |

### Entrada de `MEDIA`

```js
"qui-3": {
  "b":  ["<mp4>", "Agachamento Sumô com Halteres", "<miniatura>"],   // animação BeFit principal
  "eb": ["<mp4>", "Agachamento Goblet com Halteres", "<miniatura>"], // variação dele (opcional)
  "g":  "<url do GIF>"                                                // reserva do Gif do Treino (opcional)
}
```

---

## Como editar

- **Trocar um exercício:** edite o objeto correspondente em `DIAS` e a entrada de mesmo ID em `MEDIA`. O ID de um cartão é `dia-posição` (por exemplo, o 3º exercício de quinta é `qui-3`).
- **Adicionar ou remover cartões:** os IDs mudam junto com a posição, então as marcações e cargas já salvas passam a apontar para outros exercícios. Nesse caso, mude a versão da chave de armazenamento (`KEY`, hoje `treino-casal-v4`).
- **Trocar uma animação da BeFit:** abra a página do exercício em `https://appbefit.com/pt-br/exercicios/<slug>/` e copie o `contentUrl` e o `thumbnailUrl` do bloco `VideoObject` (JSON-LD) da página.
- **Testar:** abra o arquivo no navegador, em largura de celular (por volta de 390 px), nos temas claro e escuro e nos três modos (Juntos, Só ele, Só ela).

---

## Dados salvos no aparelho

O progresso fica só no navegador de cada aparelho (`localStorage`, chave `treino-casal-v4`). Ele não sincroniza entre celulares e se perde se o armazenamento do site for apagado.

```js
{
  week: 1,                    // semana do ciclo (1–4)
  theme: "auto",              // "auto" | "light" | "dark"
  who: "juntos",              // "juntos" | "ele" | "ela"
  done: { w1: { ele: { "seg-1": true }, ela: { … } } },  // concluídos por semana e pessoa
  load: { w1: { "seg-1:ele": "10", "seg-1:ela": "6" } }  // cargas por semana
}
```

Para manter as cargas dos dois num só lugar, registre-as sempre no mesmo aparelho.

---

## Privacidade

A página e este README contêm informações de saúde do casal (condições, exames e cirurgia), sem nomes. Antes de deixar o repositório ou a página pública, decida se isso pode ficar visível. Uma alternativa é publicar uma versão sem essas menções.

---

## Histórico

| Etapa | Mudança |
|---|---|
| 1 | Primeira versão: rotina de 7 dias, progressão de 4 semanas, temporizador, cargas e marcações salvas no aparelho |
| 2 | Personalização com os perfis do casal (joelho, lombar, ombro, quadril) e sessões de 60–75 min |
| 3 | Ajustes para o retorno dele depois da cirurgia de hérnia e para as tendinopatias de adutor e posterior de coxa |
| 4 | Modo de treino individual (Só ele / Só ela) com progresso separado por pessoa |
| 5 | Demonstrações visuais: primeiro com vídeos, depois GIFs; hoje só animações da BeFit, com o Gif do Treino como reserva |
| 6 | Projeto transferido para `gitlab.luismarcelo.me/projetos/home-gym` |

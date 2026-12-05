# Banco de vozes · Ainda Há Luz

Vozes da biblioteca licenciada da Kairogen escolhidas para o tom do canal: calmo, acolhedor e sem cara de anúncio. Todas falam português do Brasil.

Para usar uma voz, passe o `voice_id` em `generate_audio` com `kind: speech` e `language_code: pt`. As configurações padrão do canal são `stability 0.6` e `similarity_boost 0.8` no modelo `eleven-v4-turbo`, que custa cerca de 4 a 5 créditos por roteiro de 75 a 85 segundos.

## Vozes masculinas

| Papel no canal | Nome | voice_id | Por que entrou | Status |
|---|---|---|---|---|
| Voz principal do canal | Leonardo Alano · Voz da Presença | `38umguUvfhBpKLaVvvlJ` | Usada em todos os vídeos; mantida após o teste comparativo | **Escolhida** |
| Contador de histórias grave | Antônio · Deep, Warm, Calm Storyteller | `oQtRiHTYSl1XeCm4tuUw` | Grave, quente e pausada; feita para narrativa emotiva | Testada no Haja luz; não escolhida |
| Calmo e firme | Filipe · Natural, Calm and Steady | `mQTtm28IjDcoO2sbXmov` | Natural e estável, bom para roteiros mais íntimos | A testar |
| Calmo e articulado | Andrey · Versatile, Pleasant, Articulate | `ceOf6Sb1xKhC0ZVxHIzb` | Dicção clara para trechos com termos estrangeiros | A testar |
| Grave e maduro | Doug · Deep, Warm, Trustworthy | `5KSbcg11yf6suPHGjMBH` | Voz madura para histórias de mestres e anciãos | A testar |
| Baixo e aveludado | Wanderson · Calm & Engaging Narrator | `mjTlh9WZkFQGbv3JBVSP` | Feita para Shorts e Reels, ritmo de conversa | A testar |

## Vozes femininas

| Papel no canal | Nome | voice_id | Por que entrou | Status |
|---|---|---|---|---|
| Narradora suave | Francisca · Smooth, Melodic & Expressive | `GnqzyReddm0LsE9vIeJ5` | Suave e melódica, feita para narração longa | A testar |
| Narradora íntima | Juliana Katrein | `ZExzO7iCJWL0gUN2WYbU` | Quente, sem tom de locutora, como um áudio de amiga | A testar |

Uma voz feminina combina com histórias como Agar, Juliana de Norwich e Shabari.

## Voz própria do canal (clonagem)

Uma voz exclusiva precisa ser clonada no site da Kairogen (https://app.kairogen.ai), porque este cliente não consegue enviar nem gravar amostras.

1. Grave de 1 a 2 minutos de fala limpa, num ambiente silencioso, no tom calmo do canal.
2. Use a sua própria voz, ou a de um locutor que autorize o uso por escrito.
3. Depois de criada, a voz aparece em `get_voices_data` com `source: clone`. Basta passar o id dela para gerar as próximas narrações.

Não clone a voz Leonardo nem outra voz da biblioteca a partir dos áudios gerados: elas pertencem a quem as licenciou para a plataforma.

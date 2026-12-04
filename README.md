# Preços de habitação em Coimbra

Análise do preço por m² no núcleo urbano de Coimbra, com o objetivo de
identificar anúncios sub e sobrevalorizados face ao que seria de esperar para
as suas características. A referência é construída a partir do próprio
mercado: bairro, tipologia, área, idade do edifício e distância aos polos de
atração da cidade.

**Estado:** em curso. Recolha, limpeza e modelo concluídos; o dashboard
interativo (Streamlit) está por fazer.

| | |
|---|---|
| Fonte | Imovirtual |
| Âmbito | 5 freguesias do núcleo urbano de Coimbra, apartamentos e moradias, venda |
| Recolhidos | 1 548 anúncios |
| Depois da limpeza | **1 374** (89%), 23 bairros |
| Coordenadas | 1 357 (98,8%) |
| Modelo | HistGradientBoosting: MAE de **456 €/m²** no teste (baseline: 1 095) e 446 ± 37 em validação cruzada por empreendimento; erro mediano de **7,5%** |

---

## O que o projeto faz

1. **Recolhe** anúncios do Imovirtual, lendo o JSON que o site usa internamente.
2. **Enriquece** cada anúncio com as coordenadas e as características da sua página.
3. **Limpa** os dados: remove o que não é habitação e corrige o que está mal registado.
4. **Modela** o preço por m² e analisa os resíduos para encontrar desvios.

O objetivo final é uma **lista de anúncios que se afastam do padrão** de
preço, acompanhada de uma avaliação de quando essa lista é fiável. O modelo
serve de referência para a construir.

### Porquê estas 5 freguesias

O concelho de Coimbra tem 18 freguesias. Uma recolha exploratória às 8
periurbanas devolveu **32 anúncios no total**, com Souselas e Botão a zero:
fora do núcleo urbano, o mercado de habitação em altura é residual. Um modelo
de preço por m² assente em células de 2 a 8 observações não seria defensável.

---

## Estrutura do repositório

```
data/
├── raw/                    dados brutos, tal como recolhidos
│   ├── html/               páginas de listagem (não versionado, 41 MB)
│   └── detalhes_cache.jsonl
├── interim/                dados extraídos, ainda por limpar
└── processed/              dados limpos, prontos a modelar
src/
├── config.py               âmbito e caminhos
├── scraping/               scrapers das listagens e dos detalhes
├── features/               cálculo das distâncias
└── models/
notebooks/
├── 01_eda.ipynb            análise exploratória e qualidade dos dados
├── 02_limpeza.ipynb        regras de limpeza e respetiva justificação
└── 03_modelo.ipynb         modelo e análise de resíduos
outputs/  figuras/ modelos/
```

## Como correr

```
pip install -r requirements.txt
```

Os módulos correm com `python -m` a partir da raiz:

```
python -m src.scraping.imovirtual_listagens
```

```
python -m src.scraping.imovirtual_detalhes
```

```
python -m src.features.distancias
```

A segunda fase demora cerca de 1 hora (um pedido por anúncio, com pausas).
Pode ser interrompida com Ctrl+C e retomada, porque o progresso fica gravado
numa cache.

Para reprocessar sem tocar na rede:

```
python -m src.scraping.imovirtual_listagens --offline
```

---

## Problemas encontrados e como foram resolvidos

### O scraper apanhava 46% de linhas repetidas

A primeira versão pedia sempre 20 páginas por zona. Quando se pede uma página
que não existe, o Imovirtual devolve outra vez a última página, **com
anúncios**, pelo que uma regra do tipo "parar quando a página vier vazia"
nunca é ativada.

Resultado: 2 420 linhas para 1 302 anúncios reais.

**Solução:** cada página do site traz um bloco de dados em JSON
(`__NEXT_DATA__`) que diz quantas páginas existem e dá um número único a cada
anúncio. Passei a ler esse bloco em vez de interpretar o HTML. Os duplicados
desapareceram e os pedidos ao site caíram de 100 para 38.

### As coordenadas estavam erradas em 39% dos casos

A versão inicial obtinha a localização enviando o texto da morada a um serviço
gratuito. Falhava em 39% dos anúncios e, nos restantes, colocava 147 anúncios
diferentes exatamente no mesmo ponto.

Medi o erro: **379 metros de mediana**, com 39% dos anúncios a mais de 500 m do
sítio real. Numa cidade onde a distância ao centro anda nos 2 km, isso
inutiliza a variável.

**Solução:** a página de cada anúncio traz as coordenadas do próprio site.
Custa um pedido por anúncio, mas a cobertura passou de 61% para **98,8%**.
O site indica também se a coordenada é exata ou foi difundida num raio,
informação que guardei numa coluna para saber a precisão de cada ponto.

### Coordenadas de referência incorretas

As distâncias eram calculadas a quatro pontos da cidade. Ao verificá-los, dois
estavam errados: o hospital a **2,8 km** do sítio real e o Pólo II a 1,1 km.
Ambos os valores errados começavam por `40.196`: pareciam plausíveis, mas
nunca tinham sido confirmados.

Este tipo de erro não gera nenhum aviso: as distâncias continuam a parecer
razoáveis e o modelo treina na mesma.

**Solução:** confirmei cada ponto numa fonte externa e escolhi o conjunto
final medindo quais explicavam mais o preço sem se repetirem entre si. A Baixa
saiu porque fica a 400 m da Universidade: a correlação entre as duas
distâncias era 0,98, ou seja, era a mesma variável duas vezes.

### Terrenos e prédios registados como apartamentos

O campo que identifica o tipo de imóvel é preenchido pelo anunciante, e o site
limita-se a propagá-lo. Na verificação, **1 301 dos 1 302 anúncios** vinham
como apartamento, incluindo "Terreno para construção" e "Prédio com 8,7% de
yield". Por isso, filtrar por esse campo não resolvia o problema.

**Solução:** marcação por padrões no título, validada à mão. A validação foi
indispensável: a primeira versão da regra tinha **13 falsos positivos** em
118, apanhando apartamentos legítimos porque o título dizia "em prédio com
elevador" ou "Lote 29" (o lote dentro do empreendimento, não um terreno).

### O mesmo anúncio com dois identificadores

O scraper removia duplicados pelo número do anúncio, mas o site atribui **dois
números ao mesmo anúncio**: um normal e outro, com 14 dígitos, vindo dos
feeds de parceiros. Eram 47 anúncios contados a dobrar.

**Solução:** deduplicar pelo endereço do anúncio, que é realmente único.

### Datas inválidas

38 anúncios tinham como data de publicação **29 de fevereiro de 1999**, uma
data que não existe, porque 1999 não foi ano bissexto. É o valor que o site
usa quando a data é desconhecida. Sem tratamento, davam 27 anos de tempo em
mercado.

### Fuga de informação: o preço dentro das features

O alvo é `preço ÷ área`. Dar ao modelo o preço **e** a área é dar-lhe a
resposta: um teste com só essas duas colunas deu **R² de 0,96** sem o modelo
aprender nada sobre o mercado.

**Solução:** uma lista explícita das colunas que entram no modelo, em vez de
remover as que não devem entrar. Com uma lista, uma coluna nova fica de fora
por omissão; com remoções, entra sempre que alguém se esquece de a retirar.

### Empreendimentos com dezenas de frações iguais

Há condomínios com 17 apartamentos T2 idênticos, ao mesmo preço. Numa divisão
aleatória entre treino e teste, 13 ficam de um lado e 4 do outro, e o modelo
"acerta" nos 4 porque já viu os 13. O resultado pareceria melhor do que é, sem
qualquer aviso.

**Solução:** dividir treino e teste por grupo de empreendimento
(`GroupShuffleSplit` e `GroupKFold`), não ao acaso.

### A análise de resíduos revelou falhas na limpeza

Ao analisar os anúncios que mais se afastavam da previsão, o que apareceu não
foram oportunidades, mas sim erros que a limpeza não tinha apanhado. Foram
cinco iterações do ciclo limpeza → modelo → resíduos:

| volta | o que apareceu |
|---|---|
| 1 | casas para recuperar que o padrão não apanhava (+51 anúncios) |
| 2 | frações vendidas em conjunto, apresentadas como `T8 (T0+T3+T4)` |
| 3 | área desalinhada da tipologia, que passou a feature nova (**+0,019 de R²**) |
| 4 | "venda conjunta de 2 moradias, uma ocupada", só visível na descrição |
| 5 | tipologias inflacionadas pelo formato `T3+1` |

A cada volta a contaminação ficou mais rara e mais subtil, mas ainda não
desapareceu: os primeiros candidatos da lista atual incluem áreas mal
declaradas e um anúncio de fora do âmbito. A limpeza continua em curso.

### O "viés nas pontas" vinha da forma de agrupar

Agrupando os anúncios do teste por quartis do preço real, o modelo parecia
sobrestimar os mais baratos em cerca de 18% (em mediana) e subestimar os mais
caros. A primeira interpretação foi regressão à média do modelo, e o notebook
corrige esse viés faixa a faixa.

Mais tarde percebi que este agrupamento cria o padrão sozinho: um anúncio cai
no quartil mais barato, em parte, porque pede pouco para o que é, ou seja,
porque já tem um desvio positivo. Duas verificações:

- numa simulação com um modelo perfeito (o preço pedido é o valor previsto com
  ruído de mercado), o mesmo agrupamento mostra +25% no quartil mais barato e
  −19% no mais caro;
- agrupando pelo preço **previsto**, o desvio no quartil mais barato desce de
  18% para cerca de 5% e o padrão nas pontas desaparece.

**Conclusão:** a calibração verifica-se agrupando pelo previsto, e a correção
por faixa de preço real não deve ser usada. O que se mantém é comparar cada
imóvel dentro do seu segmento: casas para recuperar comparam-se com casas para
recuperar, porque valem 61% menos por m².

---

## Abordagens testadas e não usadas

- **Dados do INE por freguesia.** Com apenas 5 freguesias, qualquer indicador
  teria 5 valores distintos para 1 548 anúncios, informação que a coluna
  `bairro` (23 níveis) já contém de forma mais fina.
- **Features extraídas do texto dos anúncios.** Treze indicadores (luxo, obra
  nova, vista, condomínio...) acrescentaram **+0,006 de R²**, dentro do desvio
  da validação cruzada. Isoladamente pareciam fortes, mas diziam o mesmo que a
  idade do edifício, que o modelo já tinha.
- **As características do imóvel** (elevador, garagem, ar condicionado):
  +0,003. São proxies da idade do edifício. Ficam no dataset por serem úteis
  como filtros, não pelo poder preditivo.
- **Transformação logarítmica do alvo.** Depois da limpeza a distribuição ficou
  simétrica (assimetria de 3,7 para −0,04) e o log só piorava.

---

## Limitações

- É preço **pedido**, não preço de venda. O modelo aprende o que os vendedores
  pedem, que não é o que os compradores pagam.
- Não vê o interior, a vista, o ruído nem a exposição solar, fatores reais de
  valorização que só aparecem nas fotografias e no texto.
- Uma recolha única, de agosto de 2026. Não capta a evolução temporal.
- As distâncias são fiáveis ao nível do bairro, não da rua: 706 pontos
  distintos para 1 357 anúncios com coordenadas, porque o site agrupa
  coordenadas próximas.
- A lista de candidatos cobre apenas os 332 anúncios do conjunto de teste.
- A lista de candidatos do notebook ainda aplica a correção por faixa de preço
  real descrita acima.

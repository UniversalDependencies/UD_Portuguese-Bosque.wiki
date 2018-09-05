** DISCUSSAO PROVISORIA, TEXTO EM CONSTRUCAO **

Decidido: indicação de horário será anotada como NOUN (se for considerado um único token - 20hs) ou NUM NON (quando 2 tokens 20 hs; relação de nummod)

### horários

A marcacao de hora náo é consensual em UD, como vem sido discutido nas seguintes issues:
* https://github.com/UniversalDependencies/docs/issues/331
* https://github.com/UniversalDependencies/UD_Portuguese-Bosque/issues/4


São dois problemas envolvidos: 
1. a tokenizacao (23hs vs 23 hs)
* "23hrs" como uma única entidade, ou "23" e "hs" separados. 
2. a POS (que irá depender da tokenização)

Possibilidades aparentes: 

![](https://gm1.ggpht.com/H_Q6lrKL58fENt7ivqnemJRqQHvNVOVznfWPDH1VVjEI-k89NutViqPHmvA3MWjnOOdGHgWsgmlq8B-002PzSGHNxQM7bc90wfTXROgpTWQ07CDsk0yuWjNUFehutRRaj46ON9LTjbn3HHxS43F-IMcNJ9o1Qo3IvtLMNvKwmpYZk3IKwicnmoDHdX1C0Xhwd-hpWKKvWinJ0y3Hobn-TgpNWNEjR-9IZNUiw-hBafmsxb5gYuGlG4KMM-1aAxrgdff5XYEBOB88b6Tcm4s5BuBGaaW7w3EWxYa3kSx8YQz12lYgUiz11gNv2ViXbd0AnNSSgeBVnlcGtj17Zuz-UIRfy1Fwhp4FYft4T5wrYN5xDrHz_mEfvtih9sQ2TH9r3u67EOwmwsQlFkl1Jf9PyvZoA2wGf7FXRh3GETMxjj_Fie_4zf0zTdsTd0tXiaNTuxlAdW-KI54K56ZYAM2SEg7XQ9hf9oEFgkNZVkrUiovGfRQHTwsS5XwIKinGSs7DhbEDuLR6g9QWEiaDeviPSJ19GGQ1puoE5jWKj1HqfMRo2qb9MqTtQPwaFn49vyyCNAvfrxTFLDr8XMADIbEkdkJ05GdYXHjhYHJ2t-0DdzGrm5opjGrtFqhnXn0VA1-CWN52fxjMYozQ91Dv3XPMkRQfTRQqk4BWdgOlkVLT2Qh18b3wecXl0x4FoHJGeA=w944-h864-l75-ft)

EXEMPLO:

> sentence id:CF877-3
> O acidente foi a as *21H50*, perto de a Ponte Cruzeiro de o Sul (zona norte).
> (#<TOKEN 21h50/NUM #6-_-_> #<TOKEN 21h50/NOUN #6-obl-3>)

ALTERNATIVAS em jogo/solucóes de diferentes treebanks

opcao A:
* marcar os números como NUM e as unidades de medida como NOUN (seguindo parametro UD de abreviações - que por acaso não menciona unidade de tempo, ver http://universaldependencies.org/u/pos/SYM.html)

21_NUM
h_NOUN
50_NUM

opcao B:
* marcar tudo como NOUN (como está hoje no Bosque e como os franceses sugerem, de acordo com[essa issue ja mencionada](https://github.com/UniversalDependencies/UD_Portuguese-Bosque/issues/4))

21h50_NOUN 

opcao C:
* marcar tudo como NUM (tambem sugerido em https://github.com/UniversalDependencies/UD_Portuguese-Bosque/issues/4)

21h50_NUM

Vale lembrar que em ingles a marcacao de hora é um pouco diferente: náo existe 3h:30am. Outro ponto é que nao faz sentido anotar de maneira diferente se a hora foi grafada com espaco (21 hs) ou sem espaco (21h)


NOSSA PROPOSTA

Pensamos que há dois tipos de informacao que sao expressos usando tempo/hora.
1. o tempo/hora como um tipo de unidade de medida, uma grandeza, como quilômetros ou quilogramas;
2. o tempo como uma referência temporal, e que linguisticamente opera como adverbio (ontem, amanhà, ä noite). Veja-se, por exemplo, a própria definicao de UD para ADVs:

> Adverbs are words that typically modify verbs for such categories as **time**, place, direction or manner.
> http://universaldependencies.org/u/pos/ADV.html 

Exemplo do tipo unidade de medida:
> text = Souza, ponta-esquerda do time de Americana, abriu o marcador aos 25min.
> sent_id = CF132-5

> text = Paralelamente aos testes de reabastecimento, o McLaren-Peugeot de Mika Hakkinen e o Sauber-Mercedes de Karl Wendlinger foram os mais rápidos em pista, cronometrados na suas voltas mais rápidas em 1m19,32s, enquanto o Lotus-Mugen-Honda de Pedro Lamy foi o mais lento, gastando 1m27,52s, muito aquém do italiano Alessandro Zanardi, piloto-ensaiador da equipa, que gastou apenas 1m22,95s.
> sent_id = CP829-3

> text = O Alverca foi feliz e conseguiu o golo logo aos 4'.
> sent_id = CP316-5

Exemplo do tipo tempo-adverbial: 

> text = Final do Festróia -- IX Festival Internacional de Cinema de Tróia, com a exibição às 16h30 do filme premiado com o Golfinho de Ouro.
> sent_id = CP988-4

> text = O candidato do PMDB chegou a Bauru às 10h de ontem, num jatinho fretado pelo partido.
> sent_id = CF440-1

> text = O galo, Corky, cantava das 3h às 7h diariamente e Ritchings não conseguia dormir.
> sent_id = CF528-4


O tempo enquanto unidade de medida, seria anotado [como as demais unidades de medida](//universaldependencies.org/u/pos/all.html#al-u-pos/SYM):

> Similarly, abbreviations for single words are not symbols but are assigned the part of speech of the full form. For example, Mr. (mister), kg (kilogram), km (kilometer), Dr (Doctor) should be tagged nouns.


50 _ num
cc _ noun


10 _ num
kg _ noun


`4 _ num`

`' _ noun`


25 _num
min _ noun


No caso de tempo adverbial, propomos uma segmentação diferente:

16h30 _ adv

de _ adp

as _ det

3h _ adv

a _ adp

as _ det

7h _ adv

diariamente _ adv

Ou seja, propomos análises diferentes quanto a pos e tokenizacao, conforme o sentido global da expressáo de tempo e independente da grafia.
a)Fez a volta mais rápida em 1h24min
b)Demorou 1h24min para concluir a prova
c)O trem chega as 1h24min

a)
1
h
min
b)

c)

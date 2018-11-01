# `appos`

* usado em casos de núcleos correferentes 

> Na época, o então **ministro** da Fazenda, **Fernando** Henrique Cardoso, fez um pronunciamento em cadeia nacional para anunciar a intenção do governo de destinar o FSE a investimentos sociais.

> O **presidente** da Cooper, **Benedito** Vieira Pereira, 49, afirmou que pretendia distribuir leite C nos postos de venda hoje.

> **Tudo** no homem passeia, o **corpo**, a alma, os olhos e a imaginação.

> **Anna**, my best **friend**, was here last night.

> An unsual **present** was given to him for his birthday, a **book** on ethics.

> Mas existem indústrias que estão sendo procuradas pelos lojistas para postergar as entregas, conta **Eduardo** Costa, **diretor** da Abravest, que reúne a indústria de vestuário.

> A primeira previsão do **IBGE** (**Fundação** Instituto Brasileiro de Geografia e Estatística) indica queda de 0,62% na área plantada nesta safra em relação a anterior.

**Atenção:** No caso acima, _Fundação [Instituto Brasileiro de Geografia e Estatística]_ é apenas aposto de _IBGE_ pois referem-se a mesma entidade. Para casos de mesma estrutura em que as unidades relacionadas não tem o mesmo referente, ver [nmod:parataxis](https://github.com/UniversalDependencies/UD_Portuguese-Bosque/wiki/appos-parataxis-nmod-advcl#nmodparataxis).

A tag `appos` também deve ser usada para ligar unidades que correspondem ao mesmo horário em situações que indicam fuso-horários diferentes visto que, afinal, tem o mesmo correferente espaço-temporal: 

> O lançamento ocorreu ontem na base aérea de Vanderberg, na Califórnia, costa oeste do país, às **8h30** locais (**14h30** em Brasília).


# `nmod`

### `nmod:appos`

* aposto especificativo/denominativo
> Cidade de Lisboa

> _vereadora_ Marielle Franco

> Além disso, a co-produção com o **canal** francês **TCF1** para a realização de mais 30 episódios continua sendo negociada.

> É uma tendência, dizia o **lojista** **Nivaldo** Silva Costenaro, 34, cabeludo baterista de uma banda de blues.


### `nmod:parataxis`

* usado em casos de 2 núcleos não-correferentes
> José Serra (PSDB)

> Washington (CNN)

> Belo Horizonte (MG)

# `parataxis`

* núcleos que não são correferentes
* vínculo semântico entre as unidades relacionadas não explicitado (_vínculo semântico frouxo_)

### `parataxis` x `cconj`
* casos de **reformulação** com estruturas do tipo _isto é, ou seja, quer dizer, aliás_ etc deverão ser anotados como `cconj`
* entretanto, reformulações formuladas **sem conectivo** deverão ser anotadas como `parataxis`

### reported speech: `parataxis:ccomp`

* casos de reported speech

### `parataxis:discourse`

## `advcl`

* oração subordinada adverbial
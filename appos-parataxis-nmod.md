# `appos`

* os dois itens da relação têm núcleos correferentes.  

> Na época, o então **ministro** da Fazenda, **Fernando** Henrique Cardoso, fez um pronunciamento em cadeia nacional para anunciar a intenção do governo de destinar o FSE a investimentos sociais.

> **Tudo** no homem passeia, o **corpo**, a alma, os olhos e a imaginação.

> An unsual **present** was given to him for his birthday, a **book** on ethics.

> Não falei nada, mas visualizei a Sra. Oke, sentada no **salão** amarelo, o mesmo **salão** onde nenhum Oke de Okehurst exceto ela ousava permanecer sozinho [...].

> Em todo o shopping, que está decorado com lanternas, leques e até um portal japonês, há exposições de **iquebana** (**arranjos** florais), bonecas, cerâmicas, armaduras, máscaras, quimonos e espadas.

> Para atender à política desejada pelo governador eleito, Barelli vai comandar uma revisão da antiga **pasta** (**Secretaria** das Relações do Trabalho).

> Diniz começou sua carreira automobilística em 1989, no **Brasileiro** de Fórmula Ford, **campeonato** em que obteve a sexta posição na classificação final.

### Atenção:

Quando há uma sequência de aposto, como no exemplo a seguir, apenas o núcleo do primeiro termo está associado com a head do aposto e os demais se ligam a ele pela tag `conj`. 

> Segundo Milton Julio Zanluqui, da Paraklin Pára-raios, entre os tipos mais comuns (veja exemplos ao lado) estão o sistema de **gaiola** (**Gaiola** de Faraday), **composto** de seis **partes** principais: **captador** do tipo terminal aéreo, _cabo_ de cobre, _suportes_ isoladores, _tubo_ de proteção, _malha_ de aterramento e _conector_ de medição.

Ou seja: _captador_ deve ser marcado como `appos` de _partes_, e _cabo_, _suportes_, _tubo_, _malha_ e _conector_ como `conj` de _captador_.

No caso abaixo, _Fundação [Instituto Brasileiro de Geografia e Estatística]_ é aposto de _IBGE_ pois referem-se a mesma entidade. Para casos de mesma estrutura em que as unidades relacionadas não tem o mesmo referente, ver [`nmod:parataxis`](#nmodparataxis).

> A primeira previsão do **IBGE** (**Fundação** Instituto Brasileiro de Geografia e Estatística) indica queda de 0,62% na área plantada nesta safra em relação a anterior.

A tag `appos` também deve ser usada para ligar unidades que correspondem ao mesmo horário em situações que indicam fuso-horários diferentes visto que, afinal, tem o mesmo correferente espaço-temporal: 

> O lançamento ocorreu ontem na base aérea de Vanderberg, na Califórnia, costa oeste do país, às **8h30** locais (**14h30** em Brasília).


# `nmod`

> O **modelo** Lx 810, da **Epson**, é vendido em Miami por US$ 178.

> Pocock, que publicou os resultados no último **número** da **revista** «British Medical Journal»


No caso abaixo vemos uma sequência de `nmod`: _imprensa_ é `nmod` de _assessor_, _Ministério_ de _imprensa_, _Fazenda_ de _ Ministério_, 

> O **assessor** de **imprensa** do **Ministério** da **Fazenda**


### `nmod:appos`

* aposto especificativo/denominativo
> Cidade de Lisboa

> _vereadora_ Marielle Franco

> Além disso, a co-produção com o **canal** francês **TCF1** para a realização de mais 30 episódios continua sendo negociada.

> É uma tendência, dizia o **lojista** **Nivaldo** Silva Costenaro, 34, cabeludo baterista de uma banda de blues.

Sequências de `nmod:appos` são tratadas [assim como as sequências de `appos` já discutidas](#aten%C3%A7%C3%A3o), relacionadas por meio de `conj`. Exemplificando:

>Os **franceses** «**Le Monde**» e «Le Figaro» e o **alemão** «**Frankfurter Allgemeine**» recusaram o anúncio.

_Le_Monde_ é `nmod:appos` de _franceses_, _Le_Figaro_ está ligado a ele por meio de `conj`. _Frankfurter_Allgemeine_ é `nmod:appos` de _alemão_.

### `nmod:parataxis`

* usado em casos de 2 núcleos não-correferentes
> José Serra (PSDB)

> Washington (CNN)

> Quadrinhistas do Brasil inteiro se reúnem entre sexta-feira e domingo em **Araxá** (**MG**).

> EUA lançam nave à Lua após 21 anos, **Carlos** Eduardo Lins Da Silva (**Washington**)

* Idades expressas como apenas um número entre vírgulas também devem ser anotadas como `nmod:parataxis`:

> O delegado Celso Antonio Borlina, **38**, disse que Rúbio confessou o crime.

No caso abaixo, temos _nmod:parataxis_ entre **21** e **Alexandre Cardoso**; _appos_ entre **Alexandre Cardoso** e **réu** e _appos_ entre **Topeira** e **Alexandre Cardoso** e nmod entre **anos** e **pena**.

> Para o terceiro **réu**, **Alexandre Cardoso**, **21**, o «**Topeira**», o juiz determinou uma **pena** de 20 **anos**.

# `parataxis`

* núcleos que não são correferentes
* vínculo semântico entre as unidades relacionadas não explicitado (_vínculo semântico frouxo_)

> A verdade **ofende** «somos uns **boçais**».

Na frase abaixo, como o verbo é de cópula, os núcleos, que têm uma relação de parataxis, são nominais.

> A rebeldia é um **ato** pessoal; a revolução é uma **manifestação** coletiva.


### frases divididas por travessão

A unidade antecedente ao travessão deve ser anotada como `root`; a relação pode ser de `parataxis` (com o segmento posterior) ou de _ccomp:parataxis_. Os exemplos abaixo ilustram casos de _parataxis_:

No caso abaixo, _JFK_ é a `root`, _Telecine_ é `parataxis` de _JFK_, e _20h30_ é `parataxis` de _Telecine_.

> **JFK** -- A PERGUNTA QUE NÃO QUER CALAR **Telecine**, **20h30**.

_Uruguai_ é a `root` e _Sérgio_ se relaciona a ela por meio de `parataxis`.

> **Uruguai** -- **Sérgio** Abreu (ministro das Relações Exteriores)

Ás vezes, travessões indicam a presença de um discurso relatado, como nas entrevistas. Nesses casos, anotamos como _ccomp:parataxis_. Diferentemente dos exemplos anteriores, no caso do discurso relatado -- pode omitir o verbo de elocução (exs 1 e 2) ou não (ex 3 e 4), nos casos de _reported speech_ o vínculo entre os elementos não é frouxo, pelo contrário. Nestes casos, portanto, em que temos a clara presença de discurso relatado, mas sem o verbo de elocução ou nos casos de discurso direto (sem o pronome _que_), divergimos das diretivas, que prevêem _parataxis_. Escolhemos a classe híbrida _ccomp:parataxis_ porque queremos igualar todos os casos de _reported speech_; e diminuir a diversidade de _parataxis_, que assume vínculo semântico frouxo. Por outro lado, de um ponto de vista formal, a ausência de conjunção é uma característica (ainda que não exclusiva (ex 5) ou suficiente (ex 6)) da _parataxis_. Nas diretivas (6) também não tem conjunção, mas é anotada como ccomp (o que dá força à analise de discurso direto como ccomp (ou, de maneira específica, ccomp:parataxis)

Abaixo, _P_ e _Folha_ são `root` e _Quais_ e _compreendem_ estão em relação de `ccomp:parataxis`.

> 1. **Folha** -- **Quais** são as implicações que o encerramento da revisão traz para a economia?

> 2. **P**. -- As suas filhas **compreendem** o que se passou em Maio 68 ?

> 3.«O Charade vai **concorrer** na faixa do Suzuki Swift e do Twingo, da Renault», **afirma** Caparelli.

> 4. «É uma **coisa** do Primeiro Mundo», **afirmou** o levantador Maurício (**leia** matéria ao lado).

Em (4), acima, **coisa** tem relação de ccomp:parataxis com **afirmou**, e **leia** tem relação de _parataxis_ com **afirmou**.

> 6. He **says** you **like** to swuim. (exemplo de _ccomp_;a ausência de conjunção não é o que distingue a parataxis, mas o vículo frouxo)


### reported speech: `ccomp:parataxis`

> «O Charade vai **concorrer** na faixa do Suzuki Swift e do Twingo, da Renault», **afirma** Caparelli.

> «É uma **coisa** do Primeiro Mundo», **afirmou** o levantador Maurício (leia matéria ao lado).

> Mas **existem** indústrias que estão sendo procuradas pelos lojistas para postergar as entregas», **conta** Eduardo Costa, diretor da Abravest, que reúne a indústria de vestuário.

> Países produtores e consumidores de café **entraram** em um tipo de pré-pacto internacional que não intervenha nos preços do produto, **afirmou** o porta-voz da Organização Internacional do Café (OIC).

### `parataxis` x `cc`: Casos de reformulação

Casos de **reformulação** com estruturas do tipo _isto é, ou seja, quer dizer, aliás_ etc deverão ser anotados como `cc`:

> Quebraram aquelas que estavam «descasadas», **ou seja**, que financiavam no mercado interbancário de um dia (CDI) os empréstimos e carteiras de títulos estaduais e municipais com prazos longos.

_ou_seja_ é `cc` de _financiavam_.

Entretanto, reformulações que se dão **sem conectivo** deverão ser anotadas como `parataxis`, [como nos primeiros exemplos](#parataxis).


### `discourse:parataxis`

* _tag questions_ (e.g.: "_não é?_"; "_não acha?_")
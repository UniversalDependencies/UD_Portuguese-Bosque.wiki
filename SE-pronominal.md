Do ponto de vista do _entendimento do texto_ (por uma pessoa ou por uma máquina) é interessante reconhecer (e agrupar) os seguintes casos de –se, que têm em comum a ausência de um agente responsável pela atividade descrita pelo verbo:  
1. _Precisa-se de linguistas_; _Trata-se de um erro_. (suj. indeterminado)
1. _ Contrata-se linguistas_ (passiva pronominal)
1. _O esporte popularizou-se no Brasil_ (incoativos): pode ser lido como “alguém (que não é relevante mencionar ou que desconhecemos ou que não existe) popularizou o esporte no Brasil.”

## Vantagens do tratamento unificado:
* Agrupamos _suj. indeterminado_ e _passiva pronominal_ como um único fenômeno, de indeterminação, leitura comum dos falantes de português e abordagem  já proposta por nomes como Bagno e Said Ali;
* Já fornecemos um encaminhamento para análises de conteúdo do texto (SRL)

Em consequência, teríamos apenas 3 (ou 4, separando reflexivo de recíproco) possibilidades de classificação para o –SE pronominal:

* **Indeterminado amplo** (em sentido amplo, uma vez que estamos considerando o caso da passiva pronominal como indeterminado)
`Precisa-se de linguistas`
`Contrata-se linguistas`
`O esporte popularizou-se no Brasil`
`A porta se abriu`

* **Reflexivo ou recíproco** – em que o –SE exerce a função de objeto do verbo
`Ele se cortou`
`Elas se encontraram`

* **Parte integrante do verbo** (verbos pronominais o pseudoreflexivos (Bagno:583))  - o –SE não tem papel na frase descolado do verbo que o acompanha; não coincide com o sujeito e não se trata de ação feita pelo sujeito sobre si mesmo. Alguns exemplos: _atrever-se; arrepender-se; comportar-se; despedir-se; orgulhar-se; indignar-se; queixar-se; ufanar-se; admirar-se; sair-se_ (bem ou mal); _batizar-se; chamar-se; formar-se_, que para alguns autores exprimem passividade.

`Eles se dizem oposição`: v.pronominal / o –se é parte integrante do verbo

Todos os casos abaixo são de indeterminado amplo:

1. A crise no MG aprofundou-se no início de dezembro com o declínio nos preços
1. O cálculo baseia-se na comparação dos preços
1. Com este resultado, o FC Porto isolou-se no segundo lugar
1. Aos 25 milhões vêm juntar-se os montantes
1. a solução para as autarquias é «especializarem-se em fundos
1. Os quatro primeiros temas destinam-se a mostrar o papel de Portugal no mundo


Nos casos acima consideramos o _–SE indeterminado amplo_, ainda que muitas vezes o sujeito, ou mesmo o adjunto adverbial, sejam sentidos como “agente”. No entanto, a noção de agentividade é intimamente associada à ideia de intenção (e, portanto, de animacidade). Neste ponto, e por enquanto, manteremos uma posição conservadora, considerando que “declínio” e “resultado” são, ambos, instrumentos (“o declínio de preços fez com que a crise se aprofundasse.” ). Também em favor desta análise (indeterminado amplo) temos a manutenção dos efeitos de sentido quando transformamos as frases em orações passivas (e, portanto, sem sujeito agente):

a)	A crise no MG **aprofundou-se/foi aprofundada** no início de dezembro com o declínio nos preços 

b)	O cálculo **baseia-se/é baseado** na comparação dos preços

c)	Com este resultado, o FC Porto **isolou-se/ficou isolado** no segundo lugar

d)	Aos 25 milhões **vêm juntar-se/foram juntados** os montantes

e)	a solução para as autarquias é «**especializarem-se/serem especializadas** em fundos

f)	Os quatro primeiros temas destinam-se/são destinados a mostrar o papel de Portugal no mundo

## Alinhamento da proposta com as diretivas UD

* A relação entre  –se reflexivo ou recíproco e o verbo será do tipo OBJ. 
 
* Idealmente, a relação entre o –SE indeterminado e o verbo amplo deveria poder ser do tipo NSUBJ (ou nsubj:indet), já que o papel do –SE é justamente o de indicar que não há um responsável pela ação (papel exercido pelo sujeito na imensa maioria das frases na voz ativa). No entanto, as diretivas UD são explícitas ao indicar 
> “The nsubj role is only applied to semantic arguments of a predicate. When there is an empty argument in a grammatical subject position (sometimes called a pleonastic or expletive), it is labeled as expl”

O inconveniente desta análise é que, em português, ela iguala os casos de indeterminação aos casos de verbos pronominais:
> The expletive relation is also used for reflexive pronouns (see the feature Reflex) attached to inherently reflexive verbs, i.e. verbs that cannot occur without the reflexive pronoun and thus the pronoun does not play the role of a normal object (otherwise it would be possible to substitute it with an irreflexive pronoun or other nominal).

Para o alinhamento com UD, propomos a utilização da relação EXPL associada ao preenchimento do campo MISC, com MISC=SUBJ INDEF nos casos de indeterminado amplo (o que já começamos a fazer, como indicado em http://aclweb.org/anthology/W17-6523 )
**ATUALIZAÇÃO**: ao invés do campo MISC, especificamos a relação `expl`, usando `expl:impers`.

## Alinhamento com a anotação do BOSQUE-UD
A conversão das etiquetas já foi feita – Issues 133 a 136 – e está parcialmente explicada em Rademaker et al, 2017.

Mas na análise do Bosque/Palavras, sobretudo quanto ao que seriam verbos pronominais, pode ser melhorada  – o que significa que o campo MISC não está sistematicamente sendo utilizado: _arrepender-se_ em (v. pronominal em "_não se arrependeram_") e _aprofundar-se_ (indet amplo em "_a crise no MG aprofundou-se_") são tratados da mesma forma, quando não deveriam.

## NOVO 
Para rever no Bosque-UD: **ao invés de usar o campo MISC**, utilizar simplesmente `expl:impers` para os casos de _indeterminado amplo_

## Para corrigir: 
Encontrar os –se que estão como `obj` e deixá-los como `expl` ou `expl:indet`







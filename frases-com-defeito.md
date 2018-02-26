> sentence id:CF863-2

> A solução que deram, obter equilíbrio entre figuração e abstração em que a profundidade não é nem clássica (pers -- *PECTIVA*) nem modernista (planificada), mas sugerida por jogos cromáticos semilivres a as vezes livres demais, como você vai ver.

> (#<TOKEN pectiva/NOUN #23-_-_> #<TOKEN pectiva/ADJ #23-amod-21>)


* Solução: "pers -- pectiva" como um token só mas mesma grafia (tipo cachorro-quente)


***

### horários

Pensamos que os horários contém erro de tokenização (como nas frases: CF877-3, CP988-3) e que deveriam estar separados em *21*, *H*, *50*; *21*, *H*, *45*, pois usaríamos as tags de NUM para os números, e segundo a instrução achada em [na guideline de SYM no UD](//universaldependencies.org/u/pos/all.html#al-u-pos/SYM) usaríamos a tag NOUN para *H*. 

Entretanto, isso ainda não está resolvido (ainda estamos procurando mais casos similares no golden do inglês e [nos issues do UD aqui no github](//github.com/UniversalDependencies/docs/issues))

> sentence id:CF877-3
> O acidente foi a as *21H50*, perto de a Ponte Cruzeiro de o Sul (zona norte).
> (#<TOKEN 21h50/NUM #6-_-_> #<TOKEN 21h50/NOUN #6-obl-3>)

> sentence id:CP988-3
> Em o Paço de os Duques de Bragança, a as *21H45*.
> (#<TOKEN 21h45/NUM #12-_-_> #<TOKEN 21h45/NOUN #12-conj-3>)


***

### unidades de medida 

Na frase id:CP996-3 também há um erro de tokenização, pois *500* deveria estar separado de *cc*, para serem marcados respectivamente com NUM e NOUN. *cc* significa cilindradas, uma especificação do GP de motociclismo [(referência nas guidelines do UD)](//universaldependencies.org/u/pos/all.html#al-u-pos/SYM)

> sentence id:CP996-3
> O australiano Michael Doohan (Honda) fez ontem a desfeita a os adeptos italianos, a o vencer o Grande Prémio de Itália de motociclismo em *500CC*, quarta prova de o Mundial de a modalidade, disputada em o circuito de Mugello, onde os espectadores puxavam fervorosamente por Max Biaggi (Honda), que não foi além de o segundo posto.
> (#<TOKEN 500cc/NUM #28-_-_> #<TOKEN 500cc/NOUN #28-obl-19>)

* Decidimos separar "_500_" de "_cc_" ficando, portanto, _500_ como **NUM**, _cc_ como **NOUN** (já que refere-se a "cilindradas"). Nas relações _500_ fica como **nummod** de _cc_, e _cc_ como **nmod** de _motociclismo_. 


***

### números de telefone

O tipo de ocorrência na frase id:CF853-4 só aparece uma vez nas guidelines do UD, [na pagina sobre list]( //universaldependencies.org/u/dep/all.html#al-u-dep/list), na qual o numero de telefone esta marcado como um token único, apesar do hífen. 

> sentence id:CF853-4
> Tel. *(011)* 253-1588.
> (#<TOKEN (011)/PUNCT #2-_-_> #<TOKEN (011)/ADP #2-nmod-1>)

* Por enquanto, decidimos não mexer no caso da frase CF853-4 visto que de acordo com o issue [#77](//github.com/own-pt/bosque-UD/issues/77) esse assunto ainda está em aberto, sem um consenso geral sobre como uniformizar as ocorrências de número de telefone. 




***

### preposição + artigo

Erros de tokenização em que a preposição e o artigo não foram segmentados: 

> sentence id:CF883-4
> *PELO* menos dez pessoas morreram e 80 se feriram em o terceiro dia consecutivo de luta entre facções rivais em Kabul, Afeganistão.
> (#<TOKEN Pelo/ADV #1-_-_> #<TOKEN Pelo/ADP #1-case-2>)

> sentence id:CF876-6
> *PELO* menos três acontecimentos podem ser destacados por o seu papel indutor de transformações:
> (#<TOKEN Pelo/ADV #1-_-_> #<TOKEN Pelo/ADP #1-case-2>)

> sentence id:CP1002-4
> *NO* entanto, garante que os gastos com os autocarros fretados por a CP em Agosto para efectuar o transporte alternativo de os passageiros (principalmente emigrantes) de os comboios internacionais «chegavam para resolver os seus problemas».
> (#<TOKEN No/PROPN #1-_-_> #<TOKEN No/ADP #1-case-2>)

> sentence id:CP993-3
> *NO* que se refere a resultados correntes, as estimativas apontavam para um valor negativo de 2,6 milhões de contos, mas que em a realidade ultrapassou os seis milhões.
> (#<TOKEN No/PROPN #1-_-_> #<TOKEN No/ADP #1-case-2>)


sentence id:CF863-2

A solução que deram, obter equilíbrio entre figuração e abstração em que a profundidade não é nem clássica (pers -- *PECTIVA*) nem modernista (planificada), mas sugerida por jogos cromáticos semilivres a as vezes livres demais, como você vai ver.

(#<TOKEN pectiva/NOUN #23-_-_> #<TOKEN pectiva/ADJ #23-amod-21>)


> "pers -- pectiva" como um token só mas mesma grafia (tipo cachorro-quente)


***

Os horários contém erro de tokenização, (frases: CF877-3, CP988-3) deveriam estar separados em *21*, *H*, *50*; *21*, *H*, *45*, pois usaríamos as tags de NUM para os números e segundo a instrução achada em: http://universaldependencies.org/u/pos/all.html#al-u-pos/SYM  usaríamos a tag NOUN para *H*.

> sentence id:CF877-3
> O acidente foi a as *21H50*, perto de a Ponte Cruzeiro de o Sul (zona norte).
> (#<TOKEN 21h50/NUM #6-_-_> #<TOKEN 21h50/NOUN #6-obl-3>)

> sentence id:CP988-3
> Em o Paço de os Duques de Bragança, a as *21H45*.
> (#<TOKEN 21h45/NUM #12-_-_> #<TOKEN 21h45/NOUN #12-conj-3>)

Na frase id:CP996-3 também há um erro de tokenização, pois *500* deveria estar separado de *cc*, para serem marcados respectivamente com NUM e NOUN. *cc* significa cilindradas, uma especificação do do GP de motociclismo, e acreditamos ser o mesmo caso do *H* relatado acima.

> sentence id:CP996-3
> O australiano Michael Doohan (Honda) fez ontem a desfeita a os adeptos italianos, a o vencer o Grande Prémio de Itália de motociclismo em *500CC*, quarta prova de o Mundial de a modalidade, disputada em o circuito de Mugello, onde os espectadores puxavam fervorosamente por Max Biaggi (Honda), que não foi além de o segundo posto.
> (#<TOKEN 500cc/NUM #28-_-_> #<TOKEN 500cc/NOUN #28-obl-19>)

O tipo de ocorrência na frase id:CF853-4 só aparece uma vez nas guidelines do UD, na pagina sobre list: http://universaldependencies.org/u/dep/all.html#al-u-dep/list na qual o numero de telefone esta marcado como um token único, apesar do hífen. Portanto, deveríamos juntar o DDD ao numero e ignorar os parênteses.

> sentence id:CF853-4
> Tel. *(011)* 253-1588.
> (#<TOKEN (011)/PUNCT #2-_-_> #<TOKEN (011)/ADP #2-nmod-1>)


***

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


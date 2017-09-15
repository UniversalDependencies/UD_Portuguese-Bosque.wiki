### As palavras que tiverem \<n\> no campo referente à análise do PALAVRAS (coluna 5) terão o campo POS alterado para NOUN.

\<n\> é um código do PALAVRAS para "used as noun". 

Há casos em que "used as noun" foi atribuído de maneira equivocada, como nos exemplos abaixo, que a palavra em negrito, que contém a tag  \<n\>, não deverão virar NOUN:

> text = Pior é o Itamar que ficou _**intoxicado**_ com o próprio pastelão!

> source = CETENFolha n=151 cad=Ilustrada sec=nd sem=94b

> sent_id = CF151-32


O caso abaixo contém [Elipse](https://github.com/own-pt/bosque-UD/wiki/Elipse):

> text = Um, o _**convencional**_, é o que o Plano Real contempla e tem como instrumentos essenciais a importação à taxa cambial fixa e baixa e quase sem tarifa aduaneira de mercadorias, tornando impossível pela competição os produtores e comerciantes brasileiros aumentarem seus preços; e a redução da demanda por bens de consumo e de investimento, mediante juros altos e corte do gasto público, impedindo as remarcações de preços pelo excesso de oferta suscitado.

> source = CETENFolha n=159 cad=Dinheiro sec=eco sem=94a

> sent_id = CF159-1

## ### Análise de amostra de 245 casos de \<n\>

"correto" em "politicamente correto" --> CF622-1; CF622-4;  POS MWE= NOUN; compound politicamente_ADV correto_ADJ 

### \<prop\>.*\<n\> --> PROPN

### \<n\>.*NUM-ord --> ADJ, exceto:

sent_id = CF304-1: As quartas = NOUN

sent_id = CF16-1    1º    	ADJ  	<n>|<NUM-ord>|ADJ|M|S|@N<  --> NUM

sent_id = CF744-3 ii      	ADJ  	<n>|<NUM-ord>|ADJ|M|S|@N<PRED  --> NUM

sent_id = CP825-3  "um quarto" --> NUM / deprel FLAT

sent_id = CP753-1 dízimo -->  NOUN

### \<n\>.*@SC\t --> ficarão como ADJ, exceto:

sent_id = CF972-2: 3	irmão	

sent_id = CP839-3: alvo

sent_id = CF942-7: produtora

sent_id = CF29-5: falhas (geológicas)

sent_id = CP743-8 indigente

sent_id = CF269-1 morador

sent_id = CP335-4 bilionário

sent_id = CF121-7 filho

sent_id = CF996-5 miserável

### Particípios - \<n\>.*pcp --> ficarão como NOUN, exceto:

sent_id = CF95-1 abertos: ADJ

sent_id = CP536-1 preocupada ADJ

sent_id = CF94-1 praticados: está como VERB, e assim deve ficar

sent_id = CP115-1 conhecido: ADJ

sent_id = CF131-4 visados: ADJ

sent_id = CF90-5 recomendados: está como VERB, e assim deve ficar

sent_id = CP95-1 apresentada: está como VERB, e assim deve ficar

sent_id = CF685-6 compostas: está como VERB, e assim deve ficar

sent_id = CF29-9 estimado: está como VERB, e assim deve ficar

sent_id = CP187-1 obcecados: ADJ

sent_id = CF151-32 intoxicado: ADJ


### Demais casos de \<n\>: NOUN

 
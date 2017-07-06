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



   

 
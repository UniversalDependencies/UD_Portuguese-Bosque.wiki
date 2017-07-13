1. _Por=cento_ deve ter a posgeral **MWE=NUM**

***

2. Alterar alguns casos de _**obl**_, que deverão ser _**obj**_

Condições para a alteração:

Se o token A

* `é NOUN & é filho de um VERB`
* `tem como filho um ADP com anotação <PIV na coluna 5`

então token A terá relação **obj** (e não obl)

***

3. Buscar os casos de frases que começam com "Sim, ". O "sim" deverá ser [discourse](https://github.com/own-pt/bosque-UD/wiki/Elementos-discursivos/), e apontar para root. 

Exemplo

Pelechian -- Sim, e gosto.

sent_id CF223-1

1. _Por=cento_ deve ter a posgeral **MWE=NUM**

***

2. Alterar alguns casos de _**obl**_, que deverão ser _**obj**_

Condições para a alteração:

Se o token A

* `é NOUN & é filho de um VERB`
* `tem como filho um ADP com anotação <PIV na coluna 5`

então token A terá relação **obj** (e não obl)

***
3. Buscar pelos casos de `<n>.*PCP` e corrigir manualmente: são casos variados, que envolvem N, ADJ e elipse...
Dica: começar no Turku buscando por DET + VERBO

Também para buscar casos errados: no Turku: NOUN&VerbForm

Aqui estão listados id de potenciais frases erradas. Cf o issue : https://github.com/own-pt/bosque-UD/issues/208#issuecomment-349789184

******
4. Buscar os casos de frases que começam com "Sim, " e "Não, ". Essas palavras deverão ser [discourse](https://github.com/own-pt/bosque-UD/wiki/Elementos-discursivos/), e apontar para root. 

> Pelechian -- Sim, e gosto.

*********
5. Buscar por "Mundial" (com maiúscula) no Turku.  Erros nessas frases, porque "Mundial" está como ADJ - com a regra <n>, virará PROPN, mas em vários casos a mudança traz impactos nas dependências.




## Participios

Quando VERB, ADJ ou NOUN? Um caso no corpus que tratamos como VERB/ACL:

> CF344-3> « Foi ótimo, você fez um minuto melhor do que o esperado», disse a Medeiros ao cruzar a linha de chegada.

Mas a fronteira não é fácil de definir... precisamos critérios.

     cat *.conllu | udapy -q util.Eval node='if node.form == "o" and node.next_node.form.endswith("ado"): node.parent.draw()'



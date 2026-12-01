# seletores-css

## Comentários do desafio de css no código e também abaixo

## .detalhes p {
##     font-style: italic;
## }
## /* todos os filhos diretos de .detalhes devem ser transformados em italico desde que sejam a tag de paragrafo */

## .materiais li:last-child {
##     text-decoration: underline;
## }
## /* a ultima criança da classe .materiais que seja um elemento li será sublinhada */

## .atividade:not(.destaque) {
##     border-style: dashed;
## }
## /* na classe atividade, todos elementos receberão bordas pontilhadas, desde que não compartilhem da classe destaque */

## fieldset p:not(:nth-last-child(2)){
##     font-size: 16px;
## }
## /* dentro de fieldset, todos paragrafos exceto o ultimo (reconhecido como penultimo elemento de fieldset, por isso o 2) terão seu tamanho de fonte alterado para 16 pixels */

# Revisão  e entrega

## 1)  .atividade.destaque seleciona de forma direta as tags que possuem "atividades" e "destaque" em seu descritivo de classe, já .atividade .destaque irá selecionar todos os filhos de .atividade que possuem "destaque" em suas classes

## 2) .atividade p irá selecionar todos os elementos "p" dentro das classes atividade, já .atividade > p irá selecionar apenas crianças diretas de .atividade

## 3) "+" define uma regra para um parametro especificado e que afetará apenas o seu irmão subsequente, já o "~" afeta todos os irmãos subsequentes do parametro

## 4) o elemento span, já que input:checked apenas specifica que o elemento mencionado subsequentemente (span) deve ser alterado quando input está marcado

## 5) pois a formatação de aviso é feita por meio de seu id, que é prioritario acima de qualquer outro tipo de especificação

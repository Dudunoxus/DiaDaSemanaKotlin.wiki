Seja bem vindo ao tutorial do Dudu!

//  Hoje faremos um tutorial simples de como utiiozar o ktlin para dar multiplos resultados a partir de um numero.
Primeiramene, colocamos o "fun main(){}" para dar inicio ao programa, dessa forma, vamos pedir ao usuario para escolher um numero de 1 a 7 pois o resultado sera algum dia de nossa semana. Depois, transformamos o numero em inteiro alem de dar a ele uma variavel. Dessa forma;


            fun main(){
            println("digite um numero de 1 a 7");
            var num1=readLine ()!!;
            var dia=num1.toInt();

//  "println" mostra um texto ao usuario, ja o "readLine" grava o que foi escrito anteriormente, e "toInt()" transformara o numero em inteiro. Agora vem a parte interessante, vamos colocar um texto para os 7 resultados possiveis, no caso nos 7 numeros possiveis, dando uma variavel para selecionar o numero colocado, e isso vamos utilizar o "when" dessa forma;

          val resultado = when (dia) { }



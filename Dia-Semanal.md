Seja bem vindo ao tutorial do Dudu!

//  Hoje faremos um tutorial simples de como utiiozar o ktlin para dar multiplos resultados a partir de um numero.
Primeiramene, colocamos o "fun main(){}" para dar inicio ao programa, dessa forma, vamos pedir ao usuario para escolher um numero de 1 a 7 pois o resultado sera algum dia de nossa semana. Depois, transformamos o numero em inteiro alem de dar a ele uma variavel. Dessa forma;


            fun main(){
            println("digite um numero de 1 a 7");
            var num1=readLine ()!!;
            var dia=num1.toInt();

//  "println" mostra um texto ao usuario, ja o "readLine" grava o que foi escrito anteriormente, e "toInt()" transformara o numero em inteiro. Agora vem a parte interessante, vamos colocar um texto para os 7 resultados possiveis, no caso nos 7 numeros possiveis, dando uma variavel para selecionar o numero colocado, e isso vamos utilizar o "when" dessa forma;

          val resultado = when (dia) { }

// logo depois, colocamos os numeros que serao os resultados, um por um e claro colocamos o texto que sera exibido de acordo com o resultado, alem de avisar o usuario caso coloque um numero invalido fora dos 7 resultados, dessa forma;

     1 -> "o primeiro dia da semana é domingo"
     2 -> "o segundo dia da semana é segunda"
     3 -> "o terceiro dia da semana é terça"
     4 -> "o quarto dia da semanada é quarta"
     5 -> "o quinto numero da semana é quinta"
     6 -> "o sexto dia da semana é sexta"
     7 -> "o setimo dia da semana é sabado"
     else -> "Dia invalido. Coloque um numero de 1 a 7."

// por fim, damos os resultados, com apenas o "println" e pegamos o numero adicionado pelo usuario, o exibindo;

    }
    println(resultado)
    }

// E Pronto! nosso progrema esta completo.


       fun main(){
       println("digite um numero de 1 a 7");
       var num1=readLine ()!!;
       var dia=num1.toInt();

       val resultado = when (dia) {
       1 -> "o primeiro dia da semana é domingo"
       2 -> "o segundo dia da semana é segunda"
       3 -> "o terceiro dia da semana é terça"
       4 -> "o quarto dia da semanada é quarta"
       5 -> "o quinto numero da semana é quinta"
       6 -> "o sexto dia da semana é sexta"
       7 -> "o setimo dia da semana é sabado"
       else -> "Dia invalido. Coloque um numero de 1 a 7."
       }
       println(resultado)
       }


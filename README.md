# Desenvolvimento Web na USJT

**Java Web** · Universidade São Judas Tadeu · 2018

Exercícios da disciplina de Desenvolvimento Web. O projeto das Olimpíadas reúne cadastro de países e modalidades, registro de resultados e consulta ao quadro de medalhas.

## O caminho de uma requisição

No projeto [Olimpiadas](Olimpiadas/), o [ServletController](Olimpiadas/src/controller/ServletController.java) recebe o pedido e chama um comando para cada operação. Estes arquivos mostram como os dados chegam à tabela e como o sistema grava um resultado.

| Etapa | Onde olhar |
| --- | --- |
| Consultar resultados | [Medalha.java](Olimpiadas/src/command/Medalha.java) |
| Exibir a tabela | [ListagemQuadroMedalhas.jsp](Olimpiadas/WebContent/WEB-INF/views/ListagemQuadroMedalhas.jsp) |
| Gravar um resultado | [MedalhaGravar.java](Olimpiadas/src/command/MedalhaGravar.java) |

## Outros exercícios

- [desweb_olimpiada](desweb_olimpiada/) separa entidades, serviços e acesso a dados em pacotes Java.
- [src/figuras](src/figuras/) reúne exercícios de orientação a objetos com formas geométricas.

Veja também [o quadro de medalhas organizado por controladores](https://github.com/estevandias/projetousjt#readme).

[Todos os projetos públicos](https://github.com/estevandias/estevandias.github.io#projetos)

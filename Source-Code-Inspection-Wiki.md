
![diagrama de class](https://github.com/felipepereira2697/Source-Code-Inspection/blob/master/ImagensWikiES2/DiagramaDeClassesPrincipal.png)
<h2> 1	Engenharia de Requisitos</h2>

As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.

<h2>1.1	Catálogo dos Atores</h2>
<table>
<tr>
<td>
Ator
</td>
<td>
Descrição
</td>
</tr>
<tr>

<td>Cliente</td><td>Usuário da máquina de vender bilhetes.</td>
</tr>
</table>

<h2>1.2	Diagrama dos Casos de Uso</h2>

![Diagrama caso de uso](https://github.com/felipepereira2697/Source-Code-Inspection/blob/master/ImagensWikiES2/DiagramaDeCasoDeUso.png)

<h2>1.3	Especificação dos Casos de Uso</h2>

<h3>1.3.1	CSU01 – Inserir dinheiro</h3>
<table>
<tr><td>Identificador</td>	<td>CSU01</td></tr>
<tr><td>Nome</td>	<td>Inserir dinheiro</td></tr>
<tr><td>Atores</td>	<td>Cliente</td></tr>
<tr><td>Sumário</td>	<td>Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.</td></tr>
<tr><td>Complexidade</td>	<td>Médio</td></tr>
<tr><td>Regras de Negócio</td>	<td>N/D</td></tr>
<tr><td>Pré-condições	N/D</td></tr>
<tr><td>Pós-condição</td>	<td>O valor inserido é adicionado ao saldo total disponível.</td></tr>
<tr><td>Pontos de Inclusão</td>	<td>N/D</td></tr>
<tr><td>Pontos de Extensão</td>	<td>N/D</td></tr>

<tr><th colspan="2">Fluxo Principal</th></tr>
<tr><td>Ações do Ator</td>	<td>Ações do Sistema</td></tr>
1. O Cliente insere uma nota de papel-moeda.	
	2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.
	3. O Sistema valida a nota de papel-moeda inserida.
	4. O Sistema adiciona o valor ao saldo disponível.
	5. O Sistema informa que a nota de papel-moeda foi aceita.
	6. O sistema informa o saldo atual. Caso de Uso é encerrado.

Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.
Ações do Ator	Ações do Sistema
	1. O Sistema devolve a nota de papel-moeda.
	2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.
3. O Cliente retira a nota de papel-moeda.	
	4. Volta ao passo 6 do Fluxo Principal.

</table>

<h2>1.3.2	CSU02 – Solicitar bilhete</h2>

<table>
<tr>
<td>Identificador</td>	<td>CSU02</td>
</tr>
<tr>
<td>Nome</td>	<td>Solicitar bilhete</td>
</tr>
<tr>
<td>Atores</td>	<td>Cliente</td>
</tr>
<tr>
<td>Sumário</td>	<td>Um único bilhete de transporte é impresso.<td>
</tr>
<tr>
<td>Complexidade</td>	<td>Fácil</td>
</tr>
<tr>
<td>Regras de Negócio</td>	<td>N/D</td>
</tr>
<tr>
<td>Pré-condições</td>	<td>N/D</td>
</tr>
<tr>
<td>Pós-condição</td>	<td>Um bilhete é impresso e seu valor é debitado do saldo disponível.</td>
</tr>
<tr>
<td>Pontos de Inclusão</td>	<td>N/D</td>
</tr>
<tr>
<td>Pontos de Extensão</td>	<td>N/D</td>
</tr>
</table>

<table>
<tr>
<th colspan="2">Fluxo Principal</th>
</tr>
<tr>
<td>Ações do Ator</td>	<td>Ações do Sistema</td>
</tr>
<tr>
<td>1. O Cliente solicita impressão do bilhete de transporte.</td><td></td>
</tr>
<tr>	
<td></td><td>2. O Sistema verifica o saldo e emite o bilhete.</td>
</tr>
<tr>
	<td></td><td>3. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
</tr>
</table>

<table>
<tr>
<th colspan="2">Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.</th>
</tr>
<tr>
<td>Ações do Ator</td>	<td>Ações do Sistema</td>
</tr>
<tr>
<td></td><td>	1. O Sistema informa que o saldo é insuficiente.</td>
</tr>
<tr>
<td></td><td>	2. Volta ao passo 3 do Fluxo Principal.</td>
</tr>
</table>

<h2>1.3.2	CSU03 – Solicitar troco</h2>
<table>
<tr>
<td>Identificador</td>	<td>CSU03</td>
</tr>
<tr>
<td>Nome</td>	<td>Solicitar troco</td>
</tr>
<tr>
<td>Atores</td>	<td>Cliente</td>
</tr>
<tr>
<td>Sumário</td>	<td>O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda.</td>
</tr>
<tr>
<td>Complexidade</td>	<td>Fácil</td>
</tr>
<tr>
<td>Regras de Negócio</td>	<td>N/D</td>
</tr>
<tr>
<td>Pré-condições</td>	<td>N/D</td>
</tr>
<tr>
<td>Pós-condição</td>	<td>O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado.</td>
</tr>
<tr>
<td>Pontos de Inclusão</td>	<td>N/D</td>
</tr>
<tr>
<td>Pontos de Extensão</td>	<td>N/D</td>
</tr>
</table>

<table>
<tr>
<th colspan="2">Fluxo Principal</th>
</tr>
<tr>
<td>Ações do Ator</td>	<td>Ações do Sistema</td>
</tr>
<tr>
<td>1. O Cliente solicita devolução do saldo restante como troco.</td><td></td>	
</tr>
<tr>
	<td></td><td>2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda.</td>
</tr>
<tr>
	<td></td><td>3. O Sistema zera o valor do saldo.</td>
</tr>
<tr>
	<td></td><td>4. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
</tr>
</table>

<h2>1.4	Protótipos</h2>
![Protótipo](https://github.com/felipepereira2697/Source-Code-Inspection/blob/master/ImagensWikiES2/prototipo.png)
<h4>1.4.1	Tela principal</h4>

 


<h2>2	Projeto Orientado a Objetos<h2>

<h4>2.1	Diagrama de Classes Principal</h4>

![Diagrama](https://github.com/Lucca2510/Source-Code-Inspection/blob/master/ImagensWiki/DiagramaDeClassesPrincipal.png)
 

<h4>2.2	Diagrama de Classes de interação</h4>

![Diagrama de interação](https://github.com/lufe123/Source-Code-Inspection/blob/master/ImagensWikiES2/DiagramaInteracao.png)
 
<h4>2.3	Diagrama de Seqüência – Inserir dinheiro</h4>

 ![Diagrama caso de uso](https://github.com/felipepereira2697/Source-Code-Inspection/blob/master/ImagensWikiES2/DiagramaDeSequenciaInserirDinheiro.png)

<h4>2.4	Diagrama de Seqüência – Solicitar bilhete</h4>

![Diagrama caso de uso](https://github.com/felipepereira2697/Source-Code-Inspection/blob/master/ImagensWikiES2/DiagramaDeSequenciaSolicitarBilhete.png)

<h4>2.5	Diagrama de Seqüência – Solicitar troco</h4>

![Diagrama caso de uso](https://github.com/felipepereira2697/Source-Code-Inspection/blob/master/ImagensWikiES2/DiagramaDeSequenciaSolicitarTroco.png)

<p><b>É importante salientar que estes diagramas representam apenas o fluxo principal dos casos de uso.</b></p>


<h2> 3	Inspeção</h2>

<p>Crie um relatório com o resultado da inspeção deste documento. Liste os defeitos e apresente onde foram encontrados. Classifique os defeitos por categoria (veja tabela abaixo) e quanto à severidade (baixa/média/alta).</p>

<p><b>Tabela 1. Defeitos de requisitos [Shull 1998].</b></p>
<table>
<tr>
<td>Tipos de Defeito</td> 	<td>Descrição</td> 
</tr>
<tr>
<td>Omissão</td><td> 	Deve-se à omissão ou negligência de alguma informação necessária ao desenvolvimento do software.</td> 
</tr>
<tr>
<td>Ambiguidade</td> 	<td>Ocorre quando uma determinada informação não é bem definida, permitindo assim uma interpretação subjetiva, que pode levar a múltiplas interpretações. </td>
</tr>
<tr>
<td>Fato incorreto</td> <td>Informações dos artefatos do sistema que são contraditórias com o conhecimento que se tem do domínio da aplicação.</td>
</tr> 
<tr>
<td>Inconsistência</td> <td>Ocorre quando duas ou mais informações são contraditórias entre si. </td>
</tr>
<tr>
<td>Informação estranha</td> <td>Informação desnecessária incluída nos requisitos do software que esta sendo desenvolvido</td> 
</tr>

</table>

<p><b>Tabela 2. Defeitos de código [Jones 2009].</b></p>
<table>
<tr>
<td>Tipos de Defeito</td> 	<td>Descrição</td>``
</tr> 
<tr>
<td>Comissão</td> 	<td>Ocorre quando existe algum segmento de código que foi implementado incorretamente, i.e., cuja 
implementação é diferente do que foi especificado. </td>
</tr>
<tr>
<td>Inicialização</td> <td>Ocorre quando se tenta acessar uma variável que não foi inicializada. </td>
</tr>
<tr>
<td>Computação</td> <td>Similar ao defeito de comissão; ocorre quando um valor é definido erroneamente para uma variável.</td>
</tr> 
<tr>
<td>Desempenho</td> <td>Algumas rotinas executam comandos ou laços (loops) desnecessários. </td>
</tr>
<tr>
<td>Controle </td> <td>Ocorre quando um comando de desvio condicional é usado de forma incorreta. </td>
</tr>
<tr>
<td>Excesso</td> <td>Existem trechos de código irrelevantes e desnecessários. </td>
</tr>
<tr>
<td>Dados</td> 	<td>Ocorre quando uma estrutura de dados é manipulada de forma incorreta (por exemplo, quando se tenta acessar um índice inexistente de um vetor/matriz). </td>
</tr>
</table>

<h2>Referências</h2>

<p>Pötter, H.; Schots, M. , 2011. InspectorX: <i>Um Jogo para o Aprendizado em Inspeção de Software</i>. Anais do FEES11 - Fórum de Educação em Engenharia de Software, São Paulo-SP, Brasil.
Jones, C., 2009. <i>Software Engineering Best Practices, McGraw-Hill Inc., New York, USA.
Shull, F., 1998. Developing Techniques for Using Software Documents: A Series of Empirical Studies</i>, Ph.D. Thesis, University of Maryland, College Park.</p>

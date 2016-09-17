<!DOCTYPE html>
<html lang="pt-br">
<head>
    <link rel="stylesheet" href=""
    <meta charset="UTF-8"/>
	<title>Banco de Cadastro</title>
	<style>
		h1 {
			font-family: Arial;
			font-size: 30pt;
			color: #ff0000;
		}
    </style>
</head>
<body>


     <h1>Banco de Cadastro</h1>
	<h2> Cadastre-se no nosso site e receba as melhores ofertas!! </h2>
	<h3> - Forneça Seus Dados - </h3> 
	<form method = "post" id ="fcontato" action= "cadastro.php">

	<fieldset>
	
<legend>Dados Pessoais</legend>

	<p><label> Nome Completo <input type="nome" name="nome" id = "mnome" size =50 placeholder = "Nome Completo"></label></p>
	<p><label>Telefone <input type="tel" name="fone" ></label></p>
	<p><label>Endereço <input type="end" name="endereco"></label></p>
	<p><label>E-mail <input type="email" name="email" placeholder="user@hotmail.com"></label></p>
	<p><label>Senha <input type= "password" name ="tsenha" id = "senha"></label></p>
	<p><label> Data De Nascimento <input type = "date" name="tnasc" id = "nascim" /></p>

<fieldset><legend>Sexo</legend>

<input type= "radio" name="tmasc" id= "tfem"/> <label for= "tmasc"> Masculino </label>
<input type= "radio" name= "tmasc" id= "tfem" /><label for= "tfem" > Feminino </label></fieldset>

</fieldset>
<br>
<button type="submit">Cadastrar</button>

<h3> - Forneça Os Dados Do Produto - </h3>
<fieldset id= "dados"><legend>Dados Do Produto</legend>


<p><label>Nome Do Produto <input type = "nom" name= "nomepro" ></p>
<p><label>Data Da Compra <input type = "data" name= "data" ></p>
<p><label>Quantidade<input type = "number" name= "quant"  id= "quant2" min = "0" max = "5" value ="0" ></p>
<p><label>Cor Do Produto <input type = "color" name= "cor" id= "colore" ></p>
<p><label>Preço <input type = "pre" name= "preco" ></p>

<fieldset>
 <input type = "radio" name = "credito" id "dinheiro" /> <label for= "credito"> Credito </label>
 <input type = "radio" name = "credito" id "dinheiro" /> <label for = "dinheiro"> Dinheiro </label>


</fieldset>

<p><button type="submit">Comprar</button></p>

<h3> Seja Um De Nossos Cliente </h3>

<p><input type = "checkbox" name="tpedido" id= "tped" checked/>
<label for= "tped"> Gostaria De Se Torna um Cliente, para Adiquiri Descontos Em Todos Os Produto </label>




</form>

</body>



</html>

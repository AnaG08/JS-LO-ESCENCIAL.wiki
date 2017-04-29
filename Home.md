<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <link href="http://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
  <link type="text/css" rel="stylesheet" href="css/materialize.min.css"  media="screen,projection"/>
  <link type="text/css" rel="stylesheet" href="css/customColors.css"  media="screen,projection"/>
  <link type="text/css" rel="stylesheet" href="css/ion.rangeSlider.css"  media="screen,projection"/>
  <link type="text/css" rel="stylesheet" href="css/ion.rangeSlider.skinFlat.css"  media="screen,projection"/>
  <link type="text/css" rel="stylesheet" href="css/index.css"  media="screen,projection"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <link rel="stylesheet" href="css/index.css">
  <title>NOTAS ESTUDIANTES</title>
</head>

<body background="img/universidad.jpg">

  <div class="contenedor">
    <div class="card rowTitulo">
      <h1>NOTAS ESTUDIANTES</h1>
    </div>
    <div class="colFiltros">
      <form action="index.php" method="post" id="formulario">
        <div class="filtrosContenido">
          <div class="tituloFiltros">
            <h5>Realiza una búsqueda personalizada</h5>
          </div>
          <div class="filtroNombre input-field">
            <button class="btn waves-effect waves-light" type="button" onclick="calcularPromedio(jsOBJ)" name="promedio">Promedio de notas
            <i class="material-icons right"></i>
          </button>
          <br>
          <br>
          <br>
          <br>
          <button class="btn waves-effect waves-light" type="button" onclick="calcularNotaMenor(jsOBJ)" name="menor">Nota menor
          <i class="material-icons right"></i>
        </button>
        <br>
        <br>
        <br>
        <br>
        <button class="btn waves-effect waves-light" type="button"name="action" onclick="calcularNotaMayor(jsOBJ)">Nota de Mayor
        <i class="material-icons right"></i>
      </button>

            </div>

      </div>
    </form>
  </div>

      <div class="colContenido">
      <div class="tituloContenido card">
        <h5>Resultados de la búsqueda:</h5>
        <div class="divider"></div>

            <p id="estudiantes_notas"></p>
            <br>
            <p id="notaMayor"></p>
            <br>
            <p id="notaMenor"></p>
            <br>
            <P id=promedio></p>


            <br>
            <br>
            <br>
        <button type="button" name="todos" class="btn-flat waves-effect" onclick="leerJSON(jsOBJ)">Mostrar Todos</button>

      </div>

    </div>
  </div>

  <script type="text/javascript" src="js/jquery-3.0.0.js"></script>
  <script type="text/javascript" src="js/ion.rangeSlider.min.js"></script>
  <script type="text/javascript" src="js/materialize.min.js"></script>
  </body>
  <script type="text/javascript">
  var jsonText = '{"estudiantes_notas":['+
  '{"codigo":"3432-1", "nombre":"Camilo Gomez", "Nota":"4.5", "email":"camilogoomez.@hotmail.com"},'+
  '{"codigo":"3432-28", "nombre":"Ivana Lopez", "Nota":"3.8", "email":"ivanalo.@hotmail.com"},'+
  '{"codigo":"3432-26", "nombre":"Maria Martinez", "Nota":"3.5", "email":"mamartin.@hotmail.com"},'+
  '{"codigo":"3432-38", "nombre":"Pedro Gutierrez", "Nota":"2.8", "email":"pedrosony.@hotmail.com"},'+
  '{"codigo":"2832-17", "nombre":"Elisa Ramirez", "Nota":"3.4", "email":"elisaram.@hotmail.com"},'+
  '{"codigo":"2175-29", "nombre":"Dayana Selva", "Nota":"2.0", "email":"sayanasex.@hotmail.com"},'+
  '{"codigo":"3432-37", "nombre":"Marcela Matias", "Nota":"1.5", "email":"marmata.@hotmail.com"},'+
  '{"codigo":"1975-11", "nombre":"Javier Albarracin", "Nota":"2.5", "email":"javiaalbarren.@hotmail.com"},'+
  '{"codigo":"4532-23", "nombre":"Francisco Mateus", "Nota":"5.0", "email":"farncismat.@hotmail.com"},'+
  '{"codigo":"3432-332", "nombre":"Paola Solano", "Nota":"4.0", "email":"palasolano.@hotmail.com"}'+']}';

//FUNCION MOSTRAR TODOS

  var jsOBJ = JSON.parse(jsonText);
  function leerJSON(json){
    var out ="---------Notas de Estudiantes----------<br>";
    var i;
    for(i=0;i<json.estudiantes_notas.length;i++){
      out+="codigo:"+json.estudiantes_notas[i].codigo+"-"+"nombre:"+json.estudiantes_notas[i].nombre+"-"+
      "Nota:"+json.estudiantes_notas[i].Nota+"-"+"email:"+json.estudiantes_notas[i].email+"br";

    }
    document.getElementById("estudiantes_notas").innerHTML= out;
    }

    //FUNCION NOTA MAYOR

var jsOBJ = JSON.parse(jsonText);

    function calcularNotaMayor(json) {
    var noalt = "-----------Nota Mayor-----------";
    var notaMayor = jsOBJ.estudiantes_notas[0].Nota;
    var pos = 0;

    for (i = 0; i < jsOBJ.estudiantes_notas.length; i++) {

    if (jsOBJ.estudiantes_notas[i].Nota > notaMayor) {
    notaMayor = jsOBJ.estudiantes_notas[i].Nota;
    pos = i;
    }
    }

    document.getElementById("notaMayor").innerHTML = "La nota mayor la tiene el estudiante " +"nombre:"+jsOBJ.estudiantes_notas[pos].nombre+  " con " + notaMayor;

    }

    //FUNCION CALCULAR PROOMEDIO

    var jsOBJ = JSON.parse(jsonText);

    function calcularPromedio(json) {
		var prom = "-----------Nota Promedio-----------";
		var acumulador = 0;
		for (i = 0; i < json.estudiantes_notas.length; i++) {
			acumulador += parseFloat(jsOBJ.estudiantes_notas[i].Nota);
		}

		var promedio = acumulador / json.estudiantes_notas.length;

		document.getElementById("promedio").innerHTML = "La nota promedio es: " + promedio;
	}

//FUNCION CALCULAR NOTA MENOR

var jsOBJ = JSON.parse(jsonText);

    function calcularNotaMenor(json) {
    var nomen = "-----------Nota Menor-----------";
    var notaMenor = jsOBJ.estudiantes_notas[0].Nota;
    var menos = 0;

    for (i = 0; i < jsOBJ.estudiantes_notas.length; i++) {

    if (jsOBJ.estudiantes_notas[i].Nota < notaMenor) {
    notaMenor = jsOBJ.estudiantes_notas[i].Nota;
    menos = i;
    }
    }

    document.getElementById("notaMenor").innerHTML = "La nota menor la tiene el estudiante " +"nombre:"+jsOBJ.estudiantes_notas[menos].nombre+  " con " + notaMenor;

    }


        </script>

</html>

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Calculadora</title>
    <style>
        h3{
            margin:20px auto;
            color:black;
            text-align:center;
            border: 1px solid black;
            width:200px;
            height:30px;
            padding:10px;
            border-radius: 10px 10px 10px 10px;
            box-shadow: 5px 5px 10px #111245;
        }
        body{
            background-color:#FFF2D2;
            color:white;
            font-family: "Trebuchet MS",Arial,"Times New Roman";
            font-size:1.5em;
        }
        table{
            border: 1px solid #320782;
            border-spacing:10px;
            border-radius: 20px 20px 20px 20px;
            box-shadow: 10px 10px 20px #111245;
            margin:60px auto;
            padding:15px;
            width:500px;
            height:300px;
            background-color:#84EFB8;
            text-align:center;
            background:-webkit-gradient(linear, 48% 51%, 50% 2%, from(#29385E), to(#1CD7A3))
        }
        td{
            border: 1px solid black;
            width:50px;
            height:20px;
            padding:10px;
            border-radius: 10px 10px 10px 10px;
            box-shadow: 5px 5px 10px #111245;
        }
        td:hover { 
            background-color: #C4CB73;
        }
        .numero{
            background-color:#A38C27;
            width:50px;
            height:20px;
            border: 1px solid black;
        }
        .operacion{
            background-color:#4F8C27;
            width:50px;
            height:20px;
            border: 1px solid black;            
        }
        .pantalla{
            background-color:#1F69A7;
            color:white;
            box-shadow: inset 5px 5px 10px #111245;
        }
        .borrar{
            background-color:#CC503C;
        }
        .igual{
            background-color:#A5CB44;   
        }
    </style>

    <script>

        var operacion="";
        function envia(digito){
        /*  alert(digito);*/

        operacion=operacion+digito; 
        document.getElementById("pantalla").innerHTML=operacion;
        }

        function resolver(){
        document.getElementById("pantalla").innerHTML= (eval(operacion));
        }

        function borrar(){
        operacion=operacion.slice(0,-1);
        document.getElementById("pantalla").innerHTML= operacion;


        }

    </script>
</head>
<body>
    <h3>Calculadora</h3>
    <!--container start-->
    <div id="container">

    <table>
        <tr>
            <td class="borrar" onclick="borrar()">c</td>
            <td class="pantalla" id="pantalla" colspan="3">pantalla </td>

        </tr>
        <tr>
            <td class="operacion" onclick="envia('(')">(</td>
            <td class="operacion" onclick="envia(')')">)</td>
            <td class="operacion" onclick="envia()"></td>
            <td class="operacion" onclick="envia()"></td>
        </tr>
        <tr>
            <td class="numero" onclick="envia(7)">7</td>
            <td class="numero" onclick="envia(8)">8</td>
            <td class="numero" onclick="envia(9)">9</td>
            <td class="operacion" onclick="envia('+')">+</td>
        </tr>
        <tr>
            <td class="numero" onclick="envia(4)">4</td>
            <td class="numero" onclick="envia(5)">5</td>
            <td class="numero" onclick="envia(6)">6</td>
            <td class="operacion" onclick="envia('-')">-</td>
        </tr> 

        <tr>
            <td class="numero" onclick="envia(1)">1</td>
            <td class="numero" onclick="envia(2)">2</td>
            <td class="numero" onclick="envia(3)">3</td>
            <td class="operacion" onclick="envia('*')">*</td>
        </tr>

         <tr>
            <td class="numero" onclick="envia(0)">0</td>
            <td class="numero" onclick="envia('.')">.</td>
            <td class="igual" onclick="resolver()">=</td>
            <td class="operacion" onclick="envia('/')">/</td>
        </tr>
    </table>  

    </div>
    <!--container end-->
</body>
</html>
```

![](http://grabilla.com/05b1a-fd79af5b-7a45-40d1-beee-660f520a9f2f.png)